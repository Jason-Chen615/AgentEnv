# aarch64 Guest Kernel 制备（鲲鹏 Kunpeng / ARM64）

本文是一份**可逐步执行**的实现方案，专门解决在 **aarch64（鲲鹏 Kunpeng 920 等 ARM64）**
主机上部署 AgentENV 时缺失的最后一块拼图：**Firecracker microVM 的 guest 内核**。

适用前提（其余资产你已备齐）：

| 资产 | 状态 |
| --- | --- |
| Host：openEuler 24.03 SP3 / aarch64 | ✅ |
| Firecracker `firecracker-v1.15.1-aarch64` | ✅ |
| KVM `/dev/kvm` | ✅ |
| ublk `/dev/ublk-control` | ✅ |
| overlaybd aarch64 `.deb` | ✅ |
| tools 镜像含 `linux/arm64` | ✅ |
| **guest kernel** | ❌ manifest 只提供 x86_64 `vmlinux`，需自备 |

> 若你还没打通前面的发行版补丁、ublk、资产覆盖等步骤，请先读
> [openEuler 24.03（源码原生编译，单节点）](./openeuler-24.03.md)，本文只补「guest 内核」这一环。

---

## 1. 为什么不能直接下载官方的 `vmlinux`

AgentENV 把配置项 `[kernel] image_path` 指向的文件**原样**交给 Firecracker 的
`/boot-source` 接口（见 `src/sandbox/firecracker/instance.rs` 的 `set_boot_source`，
经 `src/sandbox/firecracker/config.rs` 的 `resolved_kernel_image_path()` 解析路径）。
内核格式对不对，完全由 **Firecracker** 校验：

- **x86_64**：Firecracker 接受未压缩的 ELF `vmlinux`。这就是 `config/deps_manifest.toml`
  里 `[kernel] version = "vmlinux-6.1.175"` 的由来——它是 x86_64 专用文件，`url` 里
  **没有 `{arch}` 占位符**，所以 aarch64 上根本下不到对应版本。
- **aarch64**：Firecracker **只接受未压缩的 PE/`Image` 格式**内核，即 ARM64 内核构建产物
  `arch/arm64/boot/Image`。**不接受 `vmlinux`，也不接受 `Image.gz` 等压缩形式。**

结论：aarch64 必须自备一个 **`Image` 格式**的 guest 内核，并通过 `[kernel] image_path`
本地覆盖指过去。

---

## 2. 一个隐藏要求：guest 内核建议开启 DAMON reclaim

`config/default.toml` 的默认 `boot_args` 里带了一整串 `damon_reclaim.*` 参数：

```
... init=/init damon_reclaim.enabled=Y damon_reclaim.min_age=60000000
damon_reclaim.quota_ms=100 damon_reclaim.quota_sz=1073741824 ...
```

这些是 Linux 内核 **`CONFIG_DAMON_RECLAIM`** 提供的 boot 参数，用于 microVM 内的主动内存回收。

- 若 guest 内核**没有**编译 DAMON reclaim：VM 仍能启动，但这些参数被内核忽略，
  内存回收行为与上游不一致（serial log 里可能出现 `Unknown kernel command line parameters`）。
- 因此**正式部署推荐自编一个带 DAMON 的内核**（下面方式 B）。快速验证可先用现成 CI 内核（方式 A）。

---

## 3. 三种制备方式（推荐度：A 快速验证 → B 正式部署 → C 兜底）

统一约定：最终产物放在 `/var/lib/aenv/assets/aarch64/` 下，属主 `aenv`。
```bash
sudo mkdir -p /var/lib/aenv/assets/aarch64
```

---

### 方式 A：使用 Firecracker 官方 CI 的 aarch64 guest 内核（最省事，先打通）

Firecracker 团队在其公开 S3 桶发布了各版本、各架构的 CI guest 内核（aarch64 桶里的
文件即 `Image` 格式）。guest 内核版本与 host 的 6.6 无关，选 5.10 / 6.1 LTS 都能跑。

**A.1 找到真实可用的文件路径**（spec 目录版本会变，先列出来再下）：

```bash
# 列出 aarch64 下的 guest 内核对象
curl -fsSL "https://s3.amazonaws.com/spec.ccfc.min/?list-type=2&prefix=firecracker-ci/" \
  | tr '<' '\n' | grep -i aarch64 | grep -iE 'vmlinux|Image' | sort -u
```

从输出里挑一个较新的 6.1 系条目（形如 `firecracker-ci/v1.11/aarch64/vmlinux-6.1.102`）。

**A.2 下载并确认格式**：

```bash
KEY="firecracker-ci/v1.11/aarch64/vmlinux-6.1.102"   # 用 A.1 的真实 key 替换
sudo curl -fSL "https://s3.amazonaws.com/spec.ccfc.min/${KEY}" \
  -o /var/lib/aenv/assets/aarch64/guest-Image-6.1
# 关键校验：aarch64 必须是 "ARM64 boot executable Image"
file /var/lib/aenv/assets/aarch64/guest-Image-6.1
```

`file` 若显示 `Linux kernel ARM64 boot executable Image`（或 `PE32+ ... (EFI application)`）
即正确；若显示 `ELF ... executable`（vmlinux）则不可用于 aarch64 Firecracker。

> ⚠️ CI 内核**不保证**开启了 `CONFIG_DAMON_RECLAIM`。它适合先把 aarch64 全链路跑通；
> 若 serial log 抱怨 `damon_reclaim` 未知参数，或你要正式上线，改走**方式 B**。

---

### 方式 B：在鲲鹏机器上原生编译带 DAMON 的 aarch64 `Image`（正式部署推荐）

在 aarch64 主机上原生编译，**无需交叉编译**。以 Firecracker 官方 microVM 配置为基底，
再补上 AgentENV 需要的 DAMON reclaim。

**B.1 安装编译依赖**：

```bash
sudo dnf install -y gcc make flex bison bc openssl-devel \
  elfutils-libelf-devel ncurses-devel perl tar xz
```

**B.2 取内核源码**（选一个稳定 LTS，示例 6.1.x）：

```bash
cd /var/lib/aenv/assets/aarch64
KVER=6.1.100
curl -fSL "https://cdn.kernel.org/pub/linux/kernel/v6.x/linux-${KVER}.tar.xz" | tar xJ
cd "linux-${KVER}"
```

**B.3 用 Firecracker 官方 aarch64 microVM 配置做基底**：

```bash
# 官方 guest 配置（分支/版本号以 firecracker 仓库实际为准；取与 KVER 大版本最接近的一份）
curl -fSL \
  "https://raw.githubusercontent.com/firecracker-microvm/firecracker/main/resources/guest_configs/microvm-kernel-ci-aarch64-6.1.config" \
  -o .config
```

> 若上述文件 404：到 `firecracker-microvm/firecracker` 仓库的 `resources/guest_configs/`
> 目录下找 `microvm-kernel-ci-aarch64-*.config`，挑与你 `KVER` 大版本最接近的一份。

**B.4 追加 AgentENV 需要的 DAMON reclaim，并规整配置**：

```bash
scripts/config --enable CONFIG_DAMON \
               --enable CONFIG_DAMON_PADDR \
               --enable CONFIG_DAMON_RECLAIM
make olddefconfig
# 确认三项都在
grep -E 'CONFIG_DAMON(_PADDR|_RECLAIM)?=y' .config
```

**B.5 编译并安装 `Image`**：

```bash
make -j"$(nproc)" Image
file arch/arm64/boot/Image      # 应为 ARM64 boot executable Image
sudo install -m 0644 arch/arm64/boot/Image \
  /var/lib/aenv/assets/aarch64/guest-Image-6.1
```

> 只需 `make Image`（不必 `make modules`）：microVM 的 rootfs 由 AgentENV 的 tools/overlaybd
> 提供，guest 内核走「尽量内建、少用模块」的 microVM 配置即可。

---

### 方式 C：从宿主发行版内核提取（兜底，不推荐长期用）

openEuler 的 `/boot/Image` 是**宿主内核**，体积大、含大量硬件驱动，microVM 里多数用不上，
且通常没开 DAMON reclaim。仅在方式 A/B 都不便时临时用：

```bash
sudo cp "/boot/Image-$(uname -r)" /var/lib/aenv/assets/aarch64/guest-Image-host 2>/dev/null || \
sudo cp /boot/Image /var/lib/aenv/assets/aarch64/guest-Image-host
file /var/lib/aenv/assets/aarch64/guest-Image-host
```

若 `/boot` 下只有压缩的 `Image.gz`/`vmlinuz`，需先解压出原始 `Image` 再用
（Firecracker 不吃压缩内核）。不建议作为正式方案。

---

## 4. 配置 AgentENV 指向该内核

把最终 `Image` 文件的**绝对路径**写进你在部署第 6.3 步安装的那个 config
（`/var/lib/aenv/config/config.toml`），并修正属主：

```toml
# /var/lib/aenv/config/config.toml
[kernel]
image_path = "/var/lib/aenv/assets/aarch64/guest-Image-6.1"
```

```bash
sudo chown -R aenv:aenv /var/lib/aenv/assets
sudo chown root:aenv /var/lib/aenv/config/config.toml
```

要点：

- 该覆盖必须在跑 `server --setup-only`（部署第 7 步）**之前**写好——一旦 `image_path`
  存在且文件可读，`--setup-only` 会**跳过内核下载**，不再去请求那个不存在的 aarch64 URL。
- `resolved_kernel_image_path()` 直接使用此路径，不做格式转换；格式对不对由 Firecracker
  在启动 VM 时校验。

---

## 5. 验证

**5.1 文件格式**（最先做，避免白跑一遍部署）：

```bash
file /var/lib/aenv/assets/aarch64/guest-Image-6.1
# 期望：Linux kernel ARM64 boot executable Image（或 PE32+ EFI application）
```

**5.2 端到端冒烟**（按主部署文档第 9 步）：

```bash
curl http://127.0.0.1:8000/health
aenv auth                              # URL http://127.0.0.1:8000，key 填任意非空值
aenv pull ubuntu:22.04 --name ubuntu
aenv start ubuntu                      # 能进入交互式 shell 即成功
```

**5.3 看 guest 内核 serial log**（确认 DAMON 参数未被抱怨）：

```bash
# serial 日志位于 {serial_output_base_dir}/{SandboxId}/firecracker-*.log
sudo find /var/lib/aenv -name 'firecracker-*.log' -exec tail -n 50 {} +
# 若出现 "Unknown kernel command line parameters ... damon_reclaim"，
# 说明该内核没开 DAMON reclaim → 用方式 B 重编。
```

---

## 6. 排障

| 现象 | 原因 / 处理 |
| --- | --- |
| Firecracker 启动即失败、日志报无效/无法识别的内核 | 内核不是 aarch64 `Image` 格式（多半误用了 `vmlinux` 或压缩内核）；用 `file` 校验，改用 `Image`。 |
| `file` 显示 `ELF ... executable` | 这是 x86_64 风格的 `vmlinux`，aarch64 不可用；重新获取 `arch/arm64/boot/Image`。 |
| serial log 报 `Unknown kernel command line parameters ... damon_reclaim` | 内核未开 `CONFIG_DAMON_RECLAIM`；按方式 B 追加三项 DAMON 配置重编。 |
| `--setup-only` 仍尝试下载内核并失败 | `[kernel] image_path` 没写、路径错、或文件对 `aenv` 用户不可读；修正路径与属主后重跑。 |
| VM 起来但无法挂载 rootfs / 无块设备 | 与本文无关（guest 内核 microVM 配置一般已够）；回到主文档检查 ublk / overlaybd。 |
| 方式 A 的 S3 key 404 | spec 目录版本变了；用 A.1 的 `list-type=2` 列表命令取真实 key。 |

> **提示**：建议先用**方式 A** 打通 aarch64 全链路，确认 `aenv start` 能进 shell，
> 再用**方式 B** 换成带 DAMON 的自编内核固化到正式环境。
