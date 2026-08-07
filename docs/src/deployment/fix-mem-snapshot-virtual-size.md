# 修复：resume 报「Total sum of memory regions exceeds largest possible file offset」

本文说明一处 **源码改动**：修复在 **纯上游 Firecracker v1.15.1**（未打 AgentENV
`1.15.1-patch-v1` 补丁，常见于 aarch64 / 鲲鹏部署）上、当 `[memory_snapshot].direct_overlaybd = false`
时，`aenv start` 恢复（resume）快照失败的问题。

- 改动文件：[`src/sandbox/firecracker/sandbox.rs`](../../../src/sandbox/firecracker/sandbox.rs)
  的 `snapshot_memory_to_overlaybd`（`else` 分支）。
- 性质：**源码改动**（非配置 / 非运维），需要重新编译 `server` 并替换二进制、重启服务后生效。
- 影响面：仅 `direct_overlaybd = false` 路径；`direct_overlaybd = true`（补丁二进制）路径不受影响。

---

## 症状

template build 成功，但 `aenv start`（resume 路径）报：

```
400 Bad Request - Load snapshot error: Failed to restore from snapshot:
Failed to load guest memory: Error creating guest memory from file:
Failed to restore guest memory: Total sum of memory regions exceeds largest possible file offset
```

错误发生在 `load_snapshot_file` 把内存 ublk 设备当作 file backend 交给 Firecracker 恢复时。

---

## 根因

在 `direct_overlaybd = false` 分支下，交给 Firecracker 的内存镜像 **比 guest RAM 小**。Firecracker
从 `vm_state.bin` 得知 guest RAM = `mem_size_mib`（默认 1024 MiB），却拿到一个小于该尺寸的 backing
file，于是拒绝加载。链路（一个偏小的数值被层层沿用）：

1. `create_snapshot` 向 Firecracker 请求的是 **diff** 快照（`SnapshotType::Diff`）。diff 的 `mem.bin`
   是稀疏文件，其 **表观大小 `st_size` 只到最高一个 present page 的偏移**，而非完整 RAM——guest 没有
   触碰到地址空间顶端时，`st_size < mem_size_mib`。
2. `mem_virtual_size = metadata(&mem.bin).len()` 取到的就是这个偏小的 `st_size`。
3. 打包成 overlaybd 层时，层的 `virtual_size` **同样**取自该文件大小 → 层的虚拟大小偏小。
4. resume 时内存 ublk 设备大小 = 快照 manifest 里记录的 `mem_virtual_size` → 设备偏小。
5. Firecracker 需要一个覆盖完整 guest RAM 的 backing file → 报「内存区域总和超过文件最大偏移」。

### 关键：guest RAM 不是全局配置值

补齐时用的「完整 guest RAM」**不能**取全局配置 `machine.mem_size_mib`（默认 1024）。template build
走 **fresh** 启动，`factory.rs` 会把 `config.mem_size_mib` 覆盖为本次 build 请求的内存
（`build_spec.resources.memory_mib`，实测常为 2048 MiB，`mem.bin` 因此约 2 GiB）；只有未显式指定时
才回退到全局配置。因此权威 RAM 尺寸必须取自 **沙箱自身的启动配置**，而非全局配置：

- **Fresh** 启动：`LaunchMode::Fresh(FirecrackerSandboxConfig).mem_size_mib`（build 覆盖后的真值）。
- **Resume** 启动：上一份快照的 `FirecrackerSnapshotConfig.mem_virtual_size`（字节，本修法落地后即完整 RAM）。

> 若误取全局配置（1024），而实际启动内存是 2048，`mem.bin`（2 GiB）就会 **大于** 误取的
> `expected_size`（1 GiB），触发下文的一致性断言并报
> `mem snapshot (2147483648 bytes) is larger than configured guest RAM (1073741824 bytes)`——
> 这恰好证明断言有效，也证明真值应从沙箱自身的启动配置取。

### 为什么补丁二进制没这个问题

`direct_overlaybd = true`（AgentENV 补丁版 Firecracker）走的是 dirty-memory-ranges 路径，用
`dirty_ranges.memory_size`（**完整** guest RAM）作为内存层的虚拟大小，因此设备尺寸恒等于 guest RAM。

标准回退路径（`direct_overlaybd = false`）原本是按 **Full** 快照（`mem.bin` 表观大小 = 完整 RAM）
设计的，但代码却请求了 **Diff** 快照，二者不匹配，才暴露出这个尺寸偏小问题。

---

## 修复方案

在 `snapshot_memory_to_overlaybd` 的 `else` 分支中，打包 overlaybd 层 **之前** 把稀疏 `mem.bin`
补齐到完整 guest RAM 大小，并以该完整大小作为 `mem_virtual_size` 返回：

1. **权威 RAM 尺寸**：`expected_size = self.launch.guest_ram_bytes()`，取自沙箱 **自身的启动配置**
   （Fresh → 覆盖后的 `mem_size_mib`，Resume → 快照的 `mem_virtual_size`），**不是**全局配置
   `machine.mem_size_mib`。这与 guest 启动时 `set_machine_config` 使用的内存尺寸同源，天然一致。
2. **一致性断言**：`ensure!(actual_size <= expected_size, ...)`。若快照文件比配置的 guest RAM 还大，
   说明快照与机器内存尺寸不一致，直接报错，**不静默截断**。
3. **补齐稀疏文件**：`actual_size < expected_size` 时用 `File::set_len(expected_size)` 把 `mem.bin`
   扩展到完整 RAM。补出的区域是 **hole**（读为 0，与「未写页」语义一致），因此：
   - 不占用额外磁盘（ext4 稀疏扩展）；
   - `create_mappings_from_sparse` 扫描时不会为零区生成 data 段，产物 overlaybd 层大小不膨胀。
4. **返回完整大小**：返回 `expected_size` 作为 `mem_virtual_size`，使 manifest 记录的虚拟大小 =
   完整 guest RAM，resume 时创建的内存 ublk 设备即为完整 RAM。

### 关键代码

先在 `impl LaunchMode` 里加一个按启动模式返回 guest RAM 的辅助方法：

```rust
/// Guest RAM in bytes for the currently launched VM.
///
/// A fresh boot's memory size is `mem_size_mib` (which the template builder
/// overrides with the build spec's requested memory, so this is not the
/// global config value). A resumed VM keeps the memory size recorded in the
/// snapshot it restored from.
fn guest_ram_bytes(&self) -> u64 {
    match self {
        LaunchMode::Fresh(config) => config.mem_size_mib as u64 * 1024 * 1024,
        LaunchMode::Resume(config) => config.mem_virtual_size,
    }
}
```

然后在 `snapshot_memory_to_overlaybd` 的 `else` 分支：

```rust
} else {
    let mem_path = snapshot_dir.join("mem.bin");
    self.fc_instance
        .create_snapshot(vm_state_path, &mem_path)
        .await?;

    // Firecracker 的 diff mem.bin 是稀疏文件，表观大小只到最高 present page，
    // 通常小于完整 guest RAM。resume 时作为 file backend 交给 Firecracker 的
    // 内存镜像必须覆盖 vm_state.bin 声明的完整 guest RAM，否则报
    // "Total sum of memory regions exceeds largest possible file offset"。
    // 打包前把稀疏文件补齐到完整机器内存大小。RAM 尺寸取自沙箱自身的启动
    // 配置（fresh 时 template builder 覆盖过 mem_size_mib，故不能用全局 config）；
    // 补出的区域保持 hole（读为 0），不膨胀 overlaybd 层。
    let expected_size = self.launch.guest_ram_bytes();
    let actual_size = tokio::fs::metadata(&mem_path)
        .await
        .with_context(|| format!("stat mem snapshot: {}", mem_path.display()))?
        .len();
    ensure!(
        actual_size <= expected_size,
        "mem snapshot ({actual_size} bytes) is larger than configured guest RAM \
         ({expected_size} bytes); snapshot and machine memory size are inconsistent"
    );
    if actual_size < expected_size {
        let file = tokio::fs::OpenOptions::new()
            .write(true)
            .open(&mem_path)
            .await
            .with_context(|| {
                format!("open mem snapshot for padding: {}", mem_path.display())
            })?;
        file.set_len(expected_size).await.with_context(|| {
            format!(
                "pad mem snapshot to {expected_size} bytes: {}",
                mem_path.display()
            )
        })?;
    }

    let mem_layer_path = convert_sparse_mem_to_overlaybd(&mem_path, &mem_overlaybd_dir)
        .await
        .context("convert mem snapshot to overlaybd layer")?;
    Ok((mem_layer_path, expected_size))
}
```

> 该分支还需在文件顶部把 anyhow 引入改为 `use anyhow::{bail, ensure, Context, Result};`（新增
> `ensure`）。

### 为何不选「Diff → Full」

另一种改法是把 `create_snapshot` 的 `snapshot_type` 从 `Diff` 改为 `Full`——Full 快照的 `mem.bin`
表观大小即完整 RAM，无需补齐。但当前无父层的单机冒烟两者等价，而 `Diff → Full` 会影响 **未来增量
内存快照链** 的语义（父层叠加依赖 diff）。因此本次采用「补齐 `mem_virtual_size`」方案：局部、不改
快照类型、对增量链无副作用。

---

## 验证

改动后重新编译并替换二进制、重启服务：

```bash
make build-server-release
sudo install -m 0755 target/release/server /usr/local/bin/server
sudo systemctl restart aenv
```

### 关键：换二进制后必须重建模板，否则 resume 仍报同一错误

内存层是在 **build / pull 时一次性封存**的：`aenv pull <image> --name X` 本身就是一次模板 build
（fresh 启动 → 采集内存 → 封成 `managed-layers/*.overlaybd.commit`），之后每次 `aenv start X`
都只是 **resume** 已封存的层，**从不重新采集内存**。而 resume 时内存 ublk 设备的字节大小取自
**内存 overlaybd 层的固有 `virtual_size`（LSMT trailer）**——它在打包 `mem.bin` 时就已写死。

因此：**仅替换 `server` 二进制不会修复已经 build 出来的旧模板**——旧模板那层 undersized 的内存层
会被原样复用，`aenv start` 继续报 `Total sum of memory regions exceeds largest possible file offset`。
若替换二进制后仍报错，按以下两步排查，缺一不可：

1. **确认跑的确实是重编后的二进制**（最常见的“假修复”）：

   ```bash
   ls -l /usr/local/bin/server
   md5sum /usr/local/bin/server target/release/server   # 两者应一致
   systemctl show -p ActiveEnterTimestamp aenv           # 重启时间应晚于替换二进制的时间
   ```

2. **删除并用新二进制重建模板**（旧模板的内存层永久偏小，只能重建）：

   ```bash
   aenv template rm ubuntu               # 删 alias / record / snapshots 目录
   aenv pull ubuntu:22.04 --name ubuntu  # 用新代码重新采集并封存内存层（生成新 snapshot_id）
   aenv start ubuntu                     # 这次 resume 的是补齐后的新层，应进交互 shell
   ```

   > 新 build 生成新的 `snapshot_id`，补齐后的内存层落在新的 `snapshots/{new_id}/` 与
   > `managed-layers/{digest}.overlaybd.commit` 下，别名 `ubuntu` 自动重新指向它，无需手删旧层。
   > 若要彻底清理：旧 `managed-layers/*.overlaybd.commit`（内容寻址、共享，仅在无其它快照引用时可删）、
   > 以及派生缓存 `/var/lib/aenv/snapshot-local-cache/runtime/{old_snapshot_id}/`。

佐证根因（改前，只读操作）：查看失败沙箱的内存镜像配置里记录的 `virtual_size`，若它 **小于本次
build 请求的内存**（例如请求 2048 MiB 时应为 2147483648，却记录了偏小的值）即证实内存设备偏小：

```bash
sudo find /var/lib/aenv/snapshot-local-cache -name image.json -path '*/memory/*' \
  -exec sh -c 'echo "== {} =="; grep -o "\"virtual_size\"[^,]*" "{}"' \;
```

---

## 与其它 aarch64 / openEuler 修复的关系

本修复是「纯上游 Firecracker v1.15.1（缺 `1.15.1-patch-v1` 补丁）」这一根因链上的最后一环，与以下
修复共同构成鲲鹏 / openEuler 单节点可跑通的完整链条：

- `unknown field direct`（drive 400）——见 openEuler 部署文档的 Firecracker `direct` 字段说明。
- `timed out waiting for envd`（tools 镜像 aarch64 busybox 损坏）——见
  [aarch64 Guest Kernel](./aarch64-guest-kernel.md)。
- `missing field mem_file_path`（state-only 快照依赖补丁二进制）——通过设置
  `[memory_snapshot].direct_overlaybd = false` 规避。
- **本文**：`direct_overlaybd = false` 后 resume 内存尺寸不匹配——本源码改动修复。
