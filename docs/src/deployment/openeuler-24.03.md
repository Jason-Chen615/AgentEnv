# openEuler 24.03（源码原生编译，单节点）

本文是一份**可逐步执行**的部署手册，面向在一台 **openEuler 24.03** 服务器上，
以**源码原生编译**方式部署 **单节点** AgentENV。它不使用 Docker，也不部署 gateway/scheduler
分布式控制面。支持 **x86_64** 与 **aarch64（鲲鹏 Kunpeng 等 ARM64）** 两种架构，但 aarch64
需要额外准备若干本地运行时资产（见 [aarch64 / 鲲鹏适配](#aarch64--鲲鹏-kunpeng-适配arm64-必读)）。

> **两个必读前提：**
>
> 1. **发行版补丁**：官方 [Manual Compile (Single Node)](./manual-compile.md) 假设宿主机是
>    Ubuntu 24.04。openEuler 不是 AgentENV 内置识别的发行版，需要先打一个很小的代码补丁
>    （见 [第 4 步](#4-获取源码并打补丁)），否则 server 启动时会直接报
>    `unsupported Linux distribution`。
> 2. **ARM64 移植**：AgentENV 目前**没有官方发布的 ARM64 运行时资产包**。代码支持 aarch64，
>    但托管下载的 guest 内核等资产以 x86_64 为中心。若你的机器是鲲鹏 ARM64，请在动手前先读完
>    [aarch64 / 鲲鹏适配](#aarch64--鲲鹏-kunpeng-适配arm64-必读) 一节——它是本机能否跑起来的关键。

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
uname -m        # x86_64 或 aarch64 皆可
```

- **x86_64**：托管运行时资产齐全，可直接按本文走。
- **aarch64（鲲鹏 Kunpeng 等 ARM64）**：代码支持，但**托管 guest 内核只有 x86_64**，
  且部分资产的 ARM64 包需自行核实。**请务必先读**
  [aarch64 / 鲲鹏适配](#aarch64--鲲鹏-kunpeng-适配arm64-必读)（在第 7 步之前完成其中的资产探测与本地覆盖配置）。

### 0.2 CPU 虚拟化 + KVM

```bash
ls -l /dev/kvm                 # 存在即可
lsmod | grep kvm               # x86_64 应看到 kvm + kvm_intel/kvm_amd；aarch64 通常内建，可能无独立模块
```

- **x86_64**：若 `/dev/kvm` 不存在，在 BIOS/UEFI 中开启 Intel VT-x 或 AMD-V，然后：
  ```bash
  sudo modprobe kvm_intel        # Intel CPU
  # 或
  sudo modprobe kvm_amd          # AMD CPU
  ```
- **aarch64（鲲鹏）**：KVM 通常已内建进内核，`/dev/kvm` 直接存在，`lsmod` 可能看不到独立
  `kvm` 模块，属正常。只要 `ls -l /dev/kvm` 有设备即可。若不存在，检查固件是否开启虚拟化，
  并确认内核带 `CONFIG_KVM=y`（`grep CONFIG_KVM= "/boot/config-$(uname -r)"`）。

若是云主机，需确认实例规格支持**嵌套虚拟化**。

### 0.3 ublk 内核模块（最大风险点）

AgentENV 的块设备依赖 Linux `ublk` 驱动（`ublk_drv`）。**没有它本方案无法继续。**
server 启动时会校验 `/dev/ublk-control` 可读写，缺失即 `bail`。

先探测当前内核对 ublk 的支持情况：

```bash
# 1) 运行内核是否编译了 ublk
grep -i CONFIG_BLK_DEV_UBLK "/boot/config-$(uname -r)"
# 2) 尝试加载模块
sudo modprobe ublk_drv
# 3) 加载成功后应出现控制设备
ls -l /dev/ublk-control
```

根据第 1 步的输出，会落到下面三种情况之一：

#### 情况 A：`CONFIG_BLK_DEV_UBLK=m`（已编译为模块）—— 最省事

`modprobe ublk_drv` 应直接成功，`/dev/ublk-control` 出现即可。若 `modprobe` 报
`Module ublk_drv not found`（模块文件缺失），补装内核模块包后重试：

```bash
sudo dnf install -y "kernel-modules-extra-$(uname -r)" || \
sudo dnf install -y kernel-modules-extra
sudo modprobe ublk_drv
```

#### 情况 B：`CONFIG_BLK_DEV_UBLK=y`（已内建）

无需 `modprobe`，`/dev/ublk-control` 应本就存在，直接进入第 0.2 之后的步骤。

#### 情况 C：`CONFIG_BLK_DEV_UBLK is not set`（未编译）—— 鲲鹏机器的典型情况

内核**根本没有编译 ublk**，`modprobe` 一定失败。openEuler 24.03 的 6.6 内核默认即如此。
有两条修复路径，**任选其一**（本机拿不准时两条都可以试，最终以 `/dev/ublk-control` 出现为准）：

**路径 C-1：为当前内核外挂编译 `ublk_drv` 模块（不换内核，风险最低）**

ublk 驱动在 Linux 6.0+ 主线已存在（openEuler 6.6 内核含其源码），只是发行版没开启编译。
可用当前内核的头文件把它单独编成一个 out-of-tree 模块。

```bash
# 安装与运行内核精确匹配的头文件/构建依赖
sudo dnf install -y "kernel-devel-$(uname -r)" "kernel-headers-$(uname -r)" \
  gcc make elfutils-libelf-devel
# 确认头文件目录存在（Makefile 会用到）
ls -d "/lib/modules/$(uname -r)/build"
```

> 若 `kernel-devel-$(uname -r)` 在源里找不到，说明当前运行内核与仓库内核版本不一致，
> 优先改用**路径 C-2**（换成源里有配套 devel 包的内核），否则无法编译匹配模块。

拿到与内核同版本的 ublk 驱动源码 `ublk_drv.c`（两种来源都行）：

- 首选：openEuler 内核源码树里对应版本的 `drivers/block/ublk_drv.c`（用 `dnf download --source kernel`
  或从 openEuler 代码仓取与 `uname -r` 对应的 tag）。
- 或：Linux 主线对应小版本的 `drivers/block/ublk_drv.c`（须与本机 6.6.x 的 UAPI 匹配，
  头文件 `include/uapi/linux/ublk_cmd.h` 一般已随内核头文件安装）。

用一个最小的外部模块 Makefile 编译并安装：

```bash
mkdir -p ~/ublk-oot && cd ~/ublk-oot
# 把与内核匹配的 ublk_drv.c 放到本目录
cat > Makefile <<'EOF'
obj-m := ublk_drv.o
KDIR  := /lib/modules/$(shell uname -r)/build
all:
	$(MAKE) -C $(KDIR) M=$(PWD) modules
clean:
	$(MAKE) -C $(KDIR) M=$(PWD) clean
EOF
make
# 安装到当前内核的模块目录并刷新依赖
sudo install -m 0644 ublk_drv.ko "/lib/modules/$(uname -r)/extra/ublk_drv.ko"
sudo depmod -a
sudo modprobe ublk_drv
ls -l /dev/ublk-control
```

> 注意：out-of-tree 模块与内核版本强绑定。**每次内核升级后需针对新内核重新编译**
> （否则重启后 `modprobe` 会失败）。若开启了 Secure Boot，未签名模块会被拒绝加载——
> 需为模块签名或在固件中关闭 Secure Boot。

**路径 C-2：换用带 `CONFIG_BLK_DEV_UBLK=m` 的内核（一劳永逸，但改动大）**

升级/更换到一个开启了 ublk 的内核（AgentENV 上游建议 **6.8+**），重启后模块即可直接加载。

```bash
# 探索源里可用的内核版本（不同 mirror/仓库差异较大）
dnf list --available "kernel*" | grep -Ei 'kernel(-core)?\.' | sort -u
# 安装选定内核后，务必先确认它开启了 ublk（示例：装完还没重启时检查其 config）
# 找到新内核版本号 NEWVER 后：
grep -i CONFIG_BLK_DEV_UBLK "/boot/config-<NEWVER>"
# 设为默认并重启
sudo grubby --set-default "/boot/vmlinuz-<NEWVER>"     # 或用 grub2-set-default
sudo reboot
# 重启后：
uname -r
sudo modprobe ublk_drv && ls -l /dev/ublk-control
```

> 换内核在鲲鹏物理机上属于**较高风险**操作（可能影响网卡/RAID/固件驱动的兼容性）。
> 换前请确认新内核在本机能正常引导并识别关键硬件，保留旧内核作为回退启动项。

#### 确认可用后

无论走哪条路径，只要 `/dev/ublk-control` 能出现且可读写即达标。模块的**持久化加载**
会由后续 `server --setup-host` 自动处理（写入 `/etc/modules-load.d/aenv-ublk.conf` +
udev 规则）。注意 `--setup-host` 只做「加载 + 持久化 modprobe」，**不会替你编译或安装内核**；
情况 C 的编译/换核必须在跑 `--setup-host` 之前完成。

---

## aarch64 / 鲲鹏 Kunpeng 适配（ARM64 必读）

> **仅 aarch64 机器需要本节。x86_64 可整节跳过。**

AgentENV 的代码是架构中立的（`detect_arch()` 同时接受 `x86_64` 与 `aarch64`），真正的坑在
**托管运行时资产**：`config/deps_manifest.toml` 里的下载地址大多是为 x86_64 准备的。逐项情况如下：

| 资产 | manifest 现状（aarch64 视角） | 结论 |
| --- | --- | --- |
| **guest 内核** `[kernel]` | URL 无 `{arch}` 占位符，只有单个 x86_64 `vmlinux` | **必然不可用**，必须本地覆盖，自备 aarch64 内核 |
| **Firecracker** `[firecracker]` | URL 含 `{arch}`，会请求 `...-aarch64.tgz` | 是否存在**需探测**；缺则本地覆盖 |
| **overlaybd** `[overlaybd]` | 打补丁后回退到 `ubuntu1.22.04.{arch}.deb`（即 `...aarch64.deb`） | 是否存在**需探测**；缺则本地覆盖 |
| **tools 镜像** `[tools]` | ghcr.io OCI 镜像，靠多架构 manifest | 需含 `linux/arm64`；**需探测** |
| **regctl** `[regclient]` | URL 含 `{arch}`，`aarch64→arm64`，上游有 arm64 版 | 一般可用 |

处理顺序：**先探测（0.A）→ 再对缺失项做本地覆盖（0.B）**。全部落实后，第 7 步的
`--setup-only` 才能顺利拿到资产。

### 0.A 探测托管 ARM64 资产是否存在

在服务器上执行（需要能联网 / 走代理；`regctl` 若还没装，可先跳到第 2 步装好再回来）。
先取几个版本号，避免手抄：

```bash
cd AgentENV   # 已 clone 的源码目录
grep -E '^\s*(version|url|package_url)\s*=' -A0 config/deps_manifest.toml | sed -n '1,80p'
```

关键字段（以当前 manifest 为准，版本号可能已更新，请以实际文件为准）：

- Firecracker：`version = "1.15.1-patch-v1"`，`url = ".../firecracker-{version}-{arch}.tgz"`
- 内核：`version = "vmlinux-6.1.175"`（**无 `{arch}`**）
- overlaybd：`version = "v1.0.18"`，`package_url = ".../overlaybd-1.0.18-20260710.cee2186.{target}.deb"`
- tools：`url = "ghcr.io/zlzgithub-0801/agentenv-tools:{version}"`，`version = 0.1.0`

**探测 1 — Firecracker aarch64 包是否存在**（HEAD 请求看 HTTP 状态）：

```bash
FC_VER="1.15.1-patch-v1"   # 以 manifest 实际 version 为准
FC_URL="https://pub-4ee15c400f554ab7a9eac3f5bc8f53de.r2.dev/firecracker-${FC_VER}-aarch64.tgz"
curl -fsSIL "$FC_URL" -o /dev/null && echo "OK: firecracker aarch64 存在" || echo "MISSING: 需本地覆盖"
```

**探测 2 — overlaybd aarch64 `.deb` 是否存在**（打补丁后回退目标为 `ubuntu1.22.04.aarch64`）：

```bash
OBD_DEB="overlaybd-1.0.18-20260710.cee2186.ubuntu1.22.04.aarch64.deb"   # 以 manifest 实际文件名为准
# package_url 的目录部分 + 上面的文件名，拼出完整 URL 后：
curl -fsSIL "<overlaybd-package_url-目录>/${OBD_DEB}" -o /dev/null \
  && echo "OK: overlaybd aarch64 存在" || echo "MISSING: 需本地覆盖"
```

**探测 3 — tools OCI 镜像是否含 linux/arm64**（需已装 `regctl`，见第 2 步）：

```bash
regctl manifest get --platform linux/arm64 ghcr.io/zlzgithub-0801/agentenv-tools:0.1.0 \
  && echo "OK: tools 含 arm64" || echo "MISSING: 需自建/替换 tools 镜像"
```

**探测 4 — regctl arm64**（一般可用，`--setup-only` 会自动下载 `regctl-linux-arm64`，无需手动）。

**探测 5 — guest 内核**：manifest 无 `{arch}`，**无需探测，直接判定不可用**——必做本地覆盖（见 0.B）。

把 5 项结果记下：凡是 `MISSING` 的，都在 0.B 里配置本地覆盖。

### 0.B 用本地覆盖配置缺失的 aarch64 资产

`--setup-only` 对每个资产都支持「本地路径覆盖」：一旦在 `config.toml` 里给出显式路径，
server 会校验该文件存在并直接使用，**跳过下载**。相关配置键：

| 资产 | 配置键（在 `config.toml`） | 覆盖值 |
| --- | --- | --- |
| guest 内核（**必填**） | `[kernel] image_path` | 自备的 aarch64 内核镜像绝对路径 |
| Firecracker | `[firecracker] binary_path` | 自备的 aarch64 `firecracker` 二进制绝对路径 |
| overlaybd | `[overlaybd] package_url` | 指向可访问的 aarch64 `.deb`（本地 `file://` 或内网 URL） |
| tools 驱动镜像 | `[tools] drive_path` | 自备的 tools ext4 驱动镜像绝对路径 |

> `regctl` 无需覆盖（上游有 arm64 版，自动下载）。

**（内核，必做）** Firecracker on ARM64 需要 **`Image` 格式的 aarch64 guest 内核**
（不是 x86_64 的 `vmlinux`）。获取/编译该内核的完整分步方案见
[aarch64 Guest Kernel 制备](./aarch64-guest-kernel.md)。放到本机后：

```toml
[kernel]
image_path = "/var/lib/aenv/assets/aarch64/guest-Image-6.1"
```

**（Firecracker，缺失时）** 放置 aarch64 `firecracker` 二进制并置可执行：

```toml
[firecracker]
binary_path = "/var/lib/aenv/assets/aarch64/firecracker"
```

**（overlaybd，缺失时）** 指向一个可访问的 aarch64 `.deb`（本地文件用 `file://` 绝对路径）。
`[overlaybd]` 下的 `version` 为必填项，请与 manifest 保持一致：

```toml
[overlaybd]
version = "v1.0.18"   # 与 config/deps_manifest.toml 的 [overlaybd] version 一致
package_url = "file:///var/lib/aenv/assets/aarch64/overlaybd-aarch64.deb"
```

**（tools，缺失时）** 若 ghcr.io 镜像不含 arm64，需自备一个 aarch64 的 tools ext4 驱动镜像。
`drive_path` 必须与 `version` 一起给出（否则驱动无法被导入到版本化依赖目录）：

```toml
[tools]
version = "0.1.0"     # 与 config/deps_manifest.toml 的 [tools] version 一致
drive_path = "/var/lib/aenv/assets/aarch64/tools-aarch64.ext4"
```

> 建议把这些自备资产统一放在 `/var/lib/aenv/assets/aarch64/` 下，属主设为 `aenv`。
> 覆盖项写入的是**第 6.3 步安装的那个** `config.toml`（`/var/lib/aenv/config/config.toml`），
> 需在第 7 步 `--setup-only` **之前**改好。凡未被覆盖的资产，`--setup-only` 仍会照常联网下载。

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
case "$(uname -m)" in
  x86_64)  UMOCI_ARCH=amd64 ;;
  aarch64) UMOCI_ARCH=arm64 ;;
  *) echo "unsupported arch"; exit 1 ;;
esac
sudo curl -fL \
  "https://github.com/opencontainers/umoci/releases/download/${UMOCI_VER}/umoci.${UMOCI_ARCH}" \
  -o /usr/local/bin/umoci
sudo chmod +x /usr/local/bin/umoci
command -v umoci           # 必须能找到
```

> **aarch64 注意**：`umoci` 的 arm64 release 资产在部分版本中可能缺失。若 `umoci.arm64`
> 下载失败，改用发行版包（`dnf install -y umoci`，若源里有）或用 Go 自行编译
> （`go install github.com/opencontainers/umoci/cmd/umoci@latest`）。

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

> **aarch64**：在鲲鹏机器上**原生构建**即产出 aarch64 二进制，无需交叉编译；
> `make ci-deps` 会自动拉取匹配的 `protoc`（arm64）。这一步只编译 AgentENV 自身，
> 与前面 0.B 里自备的运行时资产（内核/firecracker/overlaybd/tools）是两回事。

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

> **aarch64**：这一步之后、第 7 步之前，把 0.B 里得到的本地覆盖键（`[kernel] image_path` 等）
> 写入这份 `/var/lib/aenv/config/config.toml`。

---

## 7. 一次性主机 provisioning（需 root）

先 `--setup-only` 下载运行时资产，再 `--setup-host` 配置 KVM / ublk / 网络。**两步都要透传代理
环境变量**（用 `sudo -E` 或在命令行内联赋值）。

> **aarch64 前提**：执行 `--setup-only` 前，必须已按
> [aarch64 / 鲲鹏适配](#aarch64--鲲鹏-kunpeng-适配arm64-必读) 的 0.B 在 `config.toml` 里
> 配好所有 `MISSING` 资产的本地覆盖（内核为必填项），否则本步会因下载不到 aarch64 资产而失败。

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
AmbientCapabilities=CAP_NET_ADMIN CAP_NET_RAW CAP_SYS_ADMIN
CapabilityBoundingSet=CAP_NET_ADMIN CAP_NET_RAW CAP_SYS_ADMIN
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
> 以 `aenv` 用户 + `CAP_NET_ADMIN`/`CAP_NET_RAW`/`CAP_SYS_ADMIN` 直接前台运行 server）。

> **为什么需要 `CAP_NET_RAW`（legacy iptables 必读）**：openEuler + Docker/K8s 环境通常锁定
> **legacy iptables 后端**（`iptables --version` 显示 `(legacy)`）。legacy 的 libiptc 在初始化
> `filter`/`nat` 表时会先开一个 `AF_INET`/`SOCK_RAW` 裸 socket 读取表信息，内核对裸 socket 的门槛是
> `CAP_NET_RAW`。server 以非 root 的 `aenv` 用户运行，会把 `iptables-restore`/`iptables-save`
> 子进程的能力集精确削到委派的那几位——缺 `CAP_NET_RAW` 就会报
> `unable to initialize table 'filter'`，导致沙箱网络起不来。nft 后端走 netlink 只需
> `CAP_NET_ADMIN`，所以这一位在 nft 主机上是无害的冗余。**因此三项能力缺一不可。**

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
| `modprobe ublk_drv` 报 `Module not found` / `CONFIG_BLK_DEV_UBLK is not set` | 内核未编译 ublk（鲲鹏典型）；按 §0.3 情况 C 走外挂模块（C-1）或换内核（C-2）。 |
| aarch64：`--setup-only` 下载内核/firecracker 失败 | 托管资产无 aarch64 版；按 §0.B 在 `config.toml` 配好 `image_path`/`binary_path` 等本地覆盖。 |
| aarch64：VM 起不来 / guest 内核无法引导 | `[kernel] image_path` 指向的不是 aarch64 `Image` 格式内核；换用匹配 Firecracker 的 aarch64 内核。 |
| aarch64：tools 相关拉取失败 | ghcr.io 镜像无 `linux/arm64`；自备 aarch64 tools 驱动镜像并配 `[tools] drive_path`。 |
| `/dev/kvm` 不可用 / 权限不足 | `aenv` 未加入 `kvm` 组；确认 `--setup-host` 已执行，服务重启后生效。 |
| `iptables-restore ... (legacy): unable to initialize table 'filter'`（init 阶段 WARN、沙箱网络起不来） | legacy iptables 建表需 `CAP_NET_RAW` 开裸 socket，systemd unit 缺该能力。给 `AmbientCapabilities`/`CapabilityBoundingSet` 加上 `CAP_NET_RAW` 后 `daemon-reload` 重启。自检（须 `--uid=aenv`）：`systemd-run --uid=aenv --gid=aenv -p AmbientCapabilities="CAP_NET_ADMIN CAP_NET_RAW" -p NoNewPrivileges=false --wait --pipe iptables-restore --noflush <<<$'*filter\nCOMMIT'` 返回 0。注意加载 netfilter 模块、补 `CAP_SYS_ADMIN` 都无效。 |
| 首次下载卡住 / 超时 | 代理环境变量未透传给运行 `--setup-only` 的 shell 或 systemd 服务（`/etc/default/aenv`）。 |
| 服务起不来但无明显报错 | `sudo journalctl -u aenv -e` 查看 setup 阶段的具体 `bail` 信息。 |

> **再次提醒**：AgentENV 无鉴权，请勿将 8000 端口暴露到公网。
