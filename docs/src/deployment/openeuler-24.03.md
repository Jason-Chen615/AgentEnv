# openEuler 24.03（源码原生编译，单节点）

本文是一份**可逐步执行**的部署手册，面向在一台 **openEuler 24.03（x86_64）** 服务器上，
以**源码原生编译**方式部署 **单节点** AgentENV。它不使用 Docker，也不部署 gateway/scheduler
分布式控制面。

> 官方 [Manual Compile (Single Node)](./manual-compile.md) 假设的宿主机是 Ubuntu 24.04。
> openEuler 不是 AgentENV 内置识别的发行版，需要先打一个很小的代码补丁（见
> [第 4 步](#4-获取源码并打补丁)），否则 server 启动时会直接报
> `unsupported Linux distribution`。

---

## AgentENV 是什么

AgentENV 是一个用 Rust 编写的工作区（workspace），用于在**隔离的、可快照的 Firecracker
microVM 沙箱**中运行 AI agent，对外暴露 **E2B 兼容的 HTTP API**，可创建 / 暂停 / 恢复 /
fork / 复用沙箱。核心子系统：

- **server**（`src/bin/server.rs`）：单节点主进程，包含 API 层（Axum）、Orchestrator
  （沙箱生命周期状态机）、Sandbox（Firecracker VM、网络命名空间、envd 通信）、
  Snapshot/Template 构建、Observability。
- **overlaybd**（`storage/overlaybd`）：LSMT 分层镜像格式，把镜像层变成块设备。
- **ublk + uvm-ublk-daemon**（`storage/ublk*`）：基于 Linux `ublk` 驱动的用户态块设备，
  在 VM 内暴露为 `/dev/ublkbN`。
- **envd**：guest 内的 init/agent 守护进程，随 tools 驱动镜像下发到沙箱中。
- 运行时资产（Firecracker 二进制、内核 vmlinux、tools 镜像、overlaybd、regctl）在首次启动时
  **自动下载**。
- 硬性宿主要求：Linux + `/dev/kvm` + `ublk_drv` 内核模块 + `CAP_NET_ADMIN`/`CAP_SYS_ADMIN`。
- 分布式控制面（`services/` Go 模块，gateway + scheduler）为可选原型，本单节点部署不涉及。

> **安全提示**：AgentENV **没有内置鉴权**。切勿把 API 端口（默认 8000）暴露到公网，
> 只监听回环或受信内网，并用防火墙/安全组限制访问。

---

## 0. 前置校验（先决条件）

任何一步失败，要么先修复，要么更换机器。**建议全部通过后再继续。**

### 0.1 架构

```bash
uname -m        # 必须是 x86_64
```

### 0.2 CPU 虚拟化 + KVM

```bash
ls -l /dev/kvm                 # 存在即可
lsmod | grep kvm               # 应看到 kvm 与 kvm_intel / kvm_amd
```

若 `/dev/kvm` 不存在：在 BIOS/UEFI 中开启 Intel VT-x 或 AMD-V，然后：

```bash
sudo modprobe kvm_intel        # Intel CPU
# 或
sudo modprobe kvm_amd          # AMD CPU
```

若是云主机，需确认实例规格支持**嵌套虚拟化**。

### 0.3 ublk 内核模块（最大风险点）

AgentENV 的块设备依赖 Linux `ublk` 驱动。**没有它本方案无法继续。**

```bash
sudo modprobe ublk_drv
ls -l /dev/ublk-control        # 加载成功后应出现该设备
```

- 若报 `modprobe: FATAL: Module ublk_drv not found`：
  openEuler 24.03 默认内核为 6.6 系，`ublk_drv` 可能未随内核发布。依次尝试：
  1. 安装内核附加模块包（不同镜像源名称可能不同）：
     ```bash
     sudo dnf install -y "kernel-modules-extra-$(uname -r)" || \
     sudo dnf install -y kernel-modules-extra
     sudo modprobe ublk_drv
     ```
  2. 若仍不可用，升级到带 `CONFIG_BLK_DEV_UBLK=m` 的内核（AgentENV 上游建议 **6.8+**），
     重启后再 `modprobe ublk_drv`。
  3. 验证内核是否编译了 ublk：
     ```bash
     grep -i CONFIG_BLK_DEV_UBLK "/boot/config-$(uname -r)"
     ```
- 确认可用后，模块的持久化加载会由后续 `server --setup-host` 自动处理
  （写入 `/etc/modules-load.d/aenv-ublk.conf`）。

---

## 1. 配置镜像 / 代理

本节假设服务器**能访问公网，但需要走内网镜像或代理**。三类下载需要各自处理：

### 1.1 dnf 软件源

使用 openEuler 官方源或你的内网 mirror 即可，确认能 `dnf makecache` 成功。若某些包在主源找不到，
可能需要启用 `EPOL` / `everything` 源（见第 2 步的 `dpkg`）。

### 1.2 Rust 工具链镜像

```bash
export RUSTUP_DIST_SERVER="https://mirrors.tuna.tsinghua.edu.cn/rustup"
export RUSTUP_UPDATE_ROOT="https://mirrors.tuna.tsinghua.edu.cn/rustup/rustup"
```

crates.io 镜像（写入 `~/.cargo/config.toml`）：

```toml
[source.crates-io]
replace-with = "mirror"

[source.mirror]
registry = "sparse+https://mirrors.tuna.tsinghua.edu.cn/crates.io-index/"
```

### 1.3 运行时资产下载代理

首次启动 / `--setup-only` 会从多个站点下载资产：Firecracker 与内核来自 **Cloudflare R2**，
overlaybd 与 regctl 来自 **GitHub**，tools 镜像来自 **ghcr.io**（`regctl`/`umoci` 拉取 ghcr.io
也依赖代理）。为需要联网的命令导出代理变量：

```bash
export https_proxy="http://<proxy-host>:<port>"
export http_proxy="http://<proxy-host>:<port>"
export no_proxy="127.0.0.1,localhost,::1"
```

> 这些变量必须在**运行 `--setup-only` 的那个 shell** 里存在；后面配置 systemd 服务时，
> 同样要写进 `/etc/default/aenv`（见第 8 步）。

---

## 2. 安装系统依赖（dnf）

### 2.1 构建工具链

```bash
sudo dnf install -y \
  gcc gcc-c++ make cmake git \
  clang llvm-devel \
  pkgconf-pkg-config openssl-devel perl
```

- `gcc`/`gcc-c++`/`cmake`：构建 rocksdb、jemalloc 等 C/C++ 依赖。
- `clang` + `llvm-devel`：提供 `libclang`，bindgen（`libublk-rs-sys`）构建期必需。
- `openssl-devel`、`perl`：OpenSSL 相关 crate 构建所需。

### 2.2 运行时命令与库

对应 `config/deps_manifest.toml` 中 `centos`/`rhel` 的映射（openEuler 已被补丁归为该族）：

```bash
sudo dnf install -y \
  curl jq zstd sudo ca-certificates \
  iproute iptables e2fsprogs libaio
```

- `e2fsprogs` 提供 `debugfs`、`mkfs.ext4`、`resize2fs`。
- `iproute` 提供 `ip`；`iptables` 提供 `iptables-save`/`iptables-restore`。

### 2.3 两个 openEuler 源里可能缺失、需特殊处理的依赖

**（a）`dpkg-deb`** — 用于解压 overlaybd 的 `.deb` 包（AgentENV 在 RPM 系发行版上复用
Ubuntu 的 overlaybd 资产）。

```bash
sudo dnf install -y dpkg || {
  # 主源没有则尝试启用 EPOL / everything 源后再装
  sudo dnf install -y dpkg --enablerepo=EPOL 2>/dev/null || \
  echo "请手动获取提供 dpkg-deb 的包"
}
command -v dpkg-deb        # 必须能找到
```

**（b）`umoci`** — 用于解包 tools OCI 镜像，dnf 通常**没有**该包，需手动安装二进制：

```bash
UMOCI_VER="v0.4.7"   # 取 opencontainers/umoci 的稳定 release
sudo curl -fL \
  "https://github.com/opencontainers/umoci/releases/download/${UMOCI_VER}/umoci.amd64" \
  -o /usr/local/bin/umoci
sudo chmod +x /usr/local/bin/umoci
command -v umoci           # 必须能找到
```

> **重要**：`umoci` 与 `dpkg-deb` 必须在运行 `--setup-only`（第 7 步）**之前**就绪，
> 否则 `server` 的依赖校验会因为在 dnf 中找不到这些命令对应的包而报错退出。

---

## 3. 安装 Rust 工具链

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y
source "$HOME/.cargo/env"
rustup show
```

仓库根目录的 `rust-toolchain.toml` 固定使用 stable 通道并带 `clippy`/`rustfmt` 组件，
`rustup` 会在首次构建时自动安装匹配版本。

---

## 4. 获取源码并打补丁

```bash
git clone https://github.com/kvcache-ai/AgentENV.git
cd AgentENV
```

openEuler 需要三处小改动让代码识别它（分类为 CentOS/RPM 家族）。**若你使用的 AgentENV 版本
已包含 openEuler 支持，可跳过本步。** 打之前先确认是否已支持：

```bash
grep -n openeuler src/setup/packages.rs src/setup/overlaybd.rs
```

若无输出，则手动应用以下三处编辑：

**（A1）`src/setup/packages.rs`** — 在 `distro_from_id()` 中新增 openEuler：

```rust
        "rhel" | "redhat" | "redhatenterpriseserver" => Some(Distro::Rhel),
        // openEuler is RPM-based and has no rhel/centos ID_LIKE; classify it as
        // the CentOS family so it uses dnf + libaio/iproute package mappings.
        "openeuler" => Some(Distro::Centos),
        "arch" | "manjaro" => Some(Distro::Arch),
```

**（A2）`src/setup/overlaybd.rs`** — 在 `detect_overlaybd_release_target()` 中把 `ID` 统一小写
（openEuler 的 `ID` 是混合大小写 `openEuler`）：

```rust
        if let Some(value) = line.strip_prefix("ID=") {
            os_id = Some(value.trim_matches('"').to_ascii_lowercase());
```

**（A3）`src/setup/overlaybd.rs`** — 在 `configured_overlaybd_release()` 的 RPM 家族回退分支
加入 `openeuler`，使其复用 Ubuntu 22.04 的 overlaybd 资产：

```rust
        "tencentos" | "centos" | "centos-stream" | "rhel" | "redhat"
        | "redhatenterpriseserver" | "openeuler" => {
            format!("ubuntu1.{}.{}", FALLBACK_UBUNTU_VERSION, target.arch)
        }
```

---

## 5. 构建（release）

```bash
# 拉取固定版本的 protoc（tonic-prost-build 在构建期需要它）
make ci-deps

# 构建整个工作区，产出 target/release/{server,aenv,uvm-ublk-daemon}
make release
```

> 资源紧张时可分步构建：
> `make build-server-release && make build-aenv-release && make build-ublk PROFILE=release`。

构建产物：

- `target/release/server` — 主服务进程
- `target/release/aenv` — 命令行客户端
- `target/release/uvm-ublk-daemon` — ublk 设备守护进程

---

## 6. 安装二进制、创建用户与配置

布局与 `scripts/install.sh` 保持一致。

### 6.1 创建非 root 系统账户

```bash
sudo groupadd --system aenv
sudo useradd --system --gid aenv --no-create-home \
  --home-dir /var/lib/aenv --shell /usr/sbin/nologin aenv
```

### 6.2 安装二进制

```bash
sudo install -m 0755 target/release/server /usr/local/bin/server
sudo install -m 0755 target/release/aenv   /usr/local/bin/aenv
sudo mkdir -p /var/lib/aenv/ublk
sudo install -m 0755 target/release/uvm-ublk-daemon \
  /var/lib/aenv/ublk/uvm-ublk-daemon
```

（后两条等价于 `make install-aenv` 与 `make install-ublk`。）

### 6.3 安装配置

```bash
sudo mkdir -p /var/lib/aenv/config
sudo install -o root -g aenv -m 0640 config/default.toml \
  /var/lib/aenv/config/config.toml
```

单节点无需改动配置内容。关键默认值：`home_path=/var/lib/aenv`、`[ublk] enabled=true
device_type=overlaybd`、`[snapshot] repository_backend=posix_fs`、
`[image.resolver] default_image=ubuntu:24.04`。监听地址由环境变量 `API_ADDR` 控制
（默认 `0.0.0.0:8000`，建议改为 `127.0.0.1:8000` 或内网地址）。

---

## 7. 一次性主机 provisioning（需 root）

先 `--setup-only` 下载运行时资产，再 `--setup-host` 配置 KVM / ublk / 网络。**两步都要透传代理
环境变量**（用 `sudo -E` 或在命令行内联赋值）：

```bash
# 7.1 下载运行时资产（firecracker / 内核 / tools / overlaybd / regctl）
sudo -E env \
  AENV_CONFIG_PATH=/var/lib/aenv/config/config.toml \
  AENV_HOME_PATH=/var/lib/aenv \
  /usr/local/bin/server --setup-only

# 7.2 配置宿主机 KVM / ublk / 网络（root 专用）
sudo AENV_CONFIG_PATH=/var/lib/aenv/config/config.toml \
  AENV_HOME_PATH=/var/lib/aenv \
  /usr/local/bin/server --setup-host \
  --runtime-user aenv --runtime-group aenv
```

`--setup-host` 会自动完成：

- 把 `aenv` 加入 `aenv` 与 `kvm` 组；
- 加载并持久化 `ublk_drv`（写 `/etc/modules-load.d/aenv-ublk.conf`）；
- 安装 udev 规则 `/etc/udev/rules.d/99-agentenv-ublk.rules`（放开 `/dev/ublk*` 权限给 `aenv` 组）；
- 安装 `/etc/overlaybd/overlaybd.json` 系统默认配置；
- 写入 `/etc/sysctl.d/99-aenv.conf`（`ip_forward` + ARP/conntrack/pid_max/inotify 阈值）；
- 打开宿主机 IPv4 转发。

修正数据目录属主：

```bash
sudo chown -R aenv:aenv /var/lib/aenv
sudo chown root:aenv /var/lib/aenv/config/config.toml
sudo chmod 0640 /var/lib/aenv/config/config.toml
```

---

## 8. 配置 systemd 服务

### 8.1 环境文件 `/etc/default/aenv`

```bash
sudo tee /etc/default/aenv > /dev/null <<'EOF'
API_ADDR="127.0.0.1:8000"
AENV_CONFIG_PATH="/var/lib/aenv/config/config.toml"
AENV_HOME_PATH="/var/lib/aenv"
AENV_RUNTIME_PATH="/run/aenv"
# 如需运行时按需拉取镜像，保留代理变量：
https_proxy="http://<proxy-host>:<port>"
http_proxy="http://<proxy-host>:<port>"
no_proxy="127.0.0.1,localhost,::1"
EOF
```

### 8.2 服务单元 `/etc/systemd/system/aenv.service`

```bash
sudo tee /etc/systemd/system/aenv.service > /dev/null <<'EOF'
[Unit]
Description=AgentENV Server
After=network.target

[Service]
User=aenv
Group=aenv
SupplementaryGroups=kvm
EnvironmentFile=/etc/default/aenv
ExecStart=/usr/local/bin/server
RuntimeDirectory=aenv
RuntimeDirectoryMode=0750
AmbientCapabilities=CAP_NET_ADMIN CAP_SYS_ADMIN
CapabilityBoundingSet=CAP_NET_ADMIN CAP_SYS_ADMIN
NoNewPrivileges=true
UMask=0027
LimitNOFILE=1048576
LimitMEMLOCK=infinity
Restart=on-failure
RestartSec=5
# KillMode=process 让 server 在退出前能暂停并持久化运行中的沙箱；
# 默认的 control-group 模式会立刻 SIGKILL 所有 Firecracker 子进程，丢失内存态。
KillMode=process
TimeoutStopSec=30

[Install]
WantedBy=multi-user.target
EOF
```

### 8.3 启用并启动

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now aenv
```

> **备选（无 systemd 或调试用）**：可用 `scripts/run-with-capabilities.sh`（内部用 `setpriv`
> 以 `aenv` 用户 + `CAP_NET_ADMIN`/`CAP_SYS_ADMIN` 直接前台运行 server）。

---

## 9. 验证

### 9.1 健康检查与日志

```bash
curl http://127.0.0.1:8000/health
sudo journalctl -u aenv -f     # 关注 "environment setup complete" 与 API 监听日志
```

### 9.2 CLI 冒烟测试

```bash
# 认证（本地无鉴权，key 填任意非空值）
aenv auth      # URL 填 http://127.0.0.1:8000，API key 填 dummy

# 拉取镜像并启动一个沙箱
aenv pull ubuntu:22.04 --name ubuntu
aenv start ubuntu
```

能进入沙箱交互式 shell 即部署成功。

---

## 10. 排障

| 现象 | 原因 / 处理 |
| --- | --- |
| `unsupported Linux distribution` | 第 4 步补丁未打或未生效；确认运行的是打了补丁重新编译的 `server`。 |
| `unsupported overlaybd release target` | A2/A3 未生效（`os_id` 未小写化或未加入 `openeuler` 回退分支）。 |
| 依赖校验报缺 `umoci` / `dpkg-deb` | 第 2.3 步未在 `--setup-only` 之前装好这两个命令。 |
| `/dev/ublk-control` 打不开 | `ublk_drv` 未加载，或 udev 规则未生效；重跑 `--setup-host`，必要时重登会话/重启 udev。 |
| `/dev/kvm` 不可用 / 权限不足 | `aenv` 未加入 `kvm` 组；确认 `--setup-host` 已执行，服务重启后生效。 |
| 首次下载卡住 / 超时 | 代理环境变量未透传给运行 `--setup-only` 的 shell 或 systemd 服务（`/etc/default/aenv`）。 |
| 服务起不来但无明显报错 | `sudo journalctl -u aenv -e` 查看 setup 阶段的具体 `bail` 信息。 |

> **再次提醒**：AgentENV 无鉴权，请勿将 8000 端口暴露到公网。
