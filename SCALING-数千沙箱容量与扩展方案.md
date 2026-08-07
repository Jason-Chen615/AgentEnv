# AgentENV 数千沙箱容量与扩展方案

面向"用一套 AgentENV 管理数千个 sandbox"的场景,回答两个问题:单个 AgentENV 服务扛不扛得住?
要不要拆成多个服务隔离管理?本文所有技术判断均以代码坐实(带 `文件:行号`)。

---

## 1. 结论先行

- **单个 AgentENV 服务在软件层面完全能管住数千个 sandbox**——真正的墙是**物理资源(内存优先)**,
  不是"管理能力"。
- 推荐路线:**先垂直压榨单节点,超出单机内存 / PID 上限后,再上代码自带的多节点控制面**
  (gateway + scheduler)。
- **不要**手动跑一堆互不通信的 AgentENV 实例、在业务侧硬编码"哪个 sandbox 在哪台"——
  那等于重新实现一遍 gateway/scheduler,还享受不到统一入口、心跳健康、名册对账等已有能力。

---

## 2. 单节点瓶颈(按"最先撞墙"排序)

| # | 约束 | 上限 / 默认 | 代码坐实 |
|---|---|---|---|
| 1 | **内存(第一堵墙,无准入控制)** | 创建路径不检查余量 | 创建仅在服务 shutdown 时拒绝;`aggregate_resource_metrics`([src/orchestrator/metrics.rs](src/orchestrator/metrics.rs):116)只**求和上报**,不与任何节点上限比较。超额时**宿主 OOM 杀进程**,不会拒绝创建。 |
| 2 | **ublk 内核设备数** | `ublks_max` 默认常为 64 | dev_id 由内核分配([storage/ublk/src/ctrl.rs](storage/ublk/src/ctrl.rs):128/182),daemon 不设上限(server.rs 用 DashMap 存活跃设备)。每 sandbox ≈ 2 个设备(rootfs + memory),每设备约 4 MiB 锁定内存。 |
| 3 | **systemd 任务数** | unit 未设 `TasksMax` | 每 sandbox = 1 个 Firecracker 进程;[scripts/install.sh](scripts/install.sh):298-327 无 `TasksMax`/`LimitNPROC`,落到 systemd 默认(pid-max 的百分比)。 |
| 4 | **元数据锁竞争** | 单 `RwLock` + O(n) 扫描 | [src/orchestrator/store/in_memory.rs](src/orchestrator/store/in_memory.rs):20-34 单把写锁;`list()`/`metrics_snapshot()` 每次 O(n) 全表扫描([service.rs](src/orchestrator/service.rs):1565)。属**性能退化,非硬上限**。 |
| 5 | **网络 slot** | 硬上限 32767 | `NETWORK_MAX_SLOTS = 32768`([src/cfg/network.rs](src/cfg/network.rs):5);IP 池 `10.11.0.0/16` + `10.12.0.0/16`([config/default.toml](config/default.toml):106)正好覆盖。建 slot 的 netns + veth + iptables 开销会比槽位耗尽**早得多**地成为慢路径。 |

**关键缓解——同模板共享内存页缓存**:同一模板起的多个 sandbox 通过 ublk 内存设备**引用计数共享
页缓存**(见 CLAUDE.md "Multiple sandboxes from the same snapshot template share a single memory
ublk device ... enabling page cache reuse")。因此若你的数千个 sandbox 大多来自**少数几个模板**,
实际内存占用**远低于线性叠加**;反之各自写入大量私有内存,才是硬性 TB 级需求。

> 直觉算术:1000 个默认 sandbox × `mem_size_mib = 1024`([config/default.toml](config/default.toml):110)
> ≈ 1 TB 名义内存。共享页缓存 + 按需回收(内核 DAMON,boot_args 已配)会显著压低实际占用,但**没有
> 准入控制**意味着一旦真的超过物理内存,是 OOM 而不是优雅拒绝。

---

## 3. 单节点调优清单(可直接照抄)

要在单台机器上稳跑数千 sandbox,以下四项**缺一不可**,顺序无关:

### 3.1 压缩单沙箱资源(config.toml)

```toml
[machine]
mem_size_mib = 512      # 按 workload 实测值压,默认 1024 通常偏大
vcpu_count = 1          # 按需

[pool]
high_watermark = 128    # 预热池上调,降低突发批量创建的延迟(默认 64)
```

### 3.2 调大内核 ublk 设备上限(最易忽略、最致命)

`ublks_max` 默认常为 64,几十个 sandbox 就会耗尽 `/dev/ublkbN` 次设备号。**必须显式调大并持久化**:

```bash
# 立即生效(需先卸载再按新参数加载;有设备在用时无法卸载,建议停服后做)
sudo modprobe -r ublk_drv 2>/dev/null || true
sudo modprobe ublk_drv ublks_max=8192

# 持久化:开机自动按该参数加载
echo 'options ublk_drv ublks_max=8192' | sudo tee /etc/modprobe.d/ublk.conf
```

按峰值并发 sandbox 数 × 2(每 sandbox 约 2 设备)留足余量。

### 3.3 解除 systemd 任务数上限

每个 sandbox 是一个独立 Firecracker 进程,数千个 = 数千 PID,容易先撞 systemd 默认 `TasksMax`。
在 `/etc/systemd/system/aenv.service` 的 `[Service]` 段追加:

```ini
TasksMax=infinity
```

改后 `sudo systemctl daemon-reload && sudo systemctl restart aenv`。

### 3.4 保留内存锁定上限

unit 里的 `LimitMEMLOCK=infinity` 是**载荷相关**的:ublk 要注册锁定的 IO buffer,缺了它设备
创建会失败。**不要**为了"收紧"把它删掉。

> 调优后如何验证:批量创建到目标量级,`aenv list` 看数量,`free -h` 看内存水位,
> `sudo journalctl -u aenv -f` 观察有无 `No available slots` / ublk 创建失败 / OOM 迹象。

---

## 4. 要不要拆多个服务?

**不推荐**"跑多个互不通信的 AgentENV + 自己在外面记 sandbox 归属"。因为代码里**已经自带**一套
多节点控制面(`services/` Go 模块),手动拆等于重造轮子且功能更少。

### 4.1 自带控制面做了什么

- **Gateway**(`services/gateway/internal/server.go`:146 `handleProxy`):单一 HTTP 入口反向代理。
  客户端只连一个端口,gateway 靠请求头 `x-agentenv-sandbox-id`(或 host 路由)向 scheduler
  `LookupNode` 查"这个 sandbox 在哪个节点",再透明转发(含 WebSocket / 流式)。
  **你不用自己维护 sandbox → 节点 的映射表。**
- **Scheduler**(`services/scheduler/internal/service.go`:81 `Schedule`):决定新 sandbox 落到哪个
  节点。每个 AgentENV 节点通过 gRPC 心跳上报自己的 **sandbox 名册 + 资源快照**。

这正好实现你要的"不同服务隔离管理不同 sandbox"——每个节点各管自己那批,gateway/scheduler 负责
路由与落点决策,对客户端是一个统一入口。

### 4.2 成熟度限制(必须知道,均有坐实)

控制面在代码与文档中**明确标注为 prototype**(CLAUDE.md、architecture.md)。具体限制:

1. **调度非负载感知**:仅内置 `round_robin` / `random` 两种策略,**都忽略节点负载快照**
   (`strategy.go`:22/40)。容量控制只是一个**硬过滤器** `node_resource_limit`(`filter.go`):把超过
   `max_memory_used_percent` 等阈值的节点**剔除**,而不是"挑最空的节点"。要智能装箱需自写策略
   (`RichNode.Snapshot` 已把负载数据喂进来了,扩展点现成)。
2. **binding 默认内存态、重启即丢**:配 `scheduler.redis_addr` 上 Redis 才持久化;且 Redis HA
   **只保住"已有 sandbox 的路由查询"**,创建 / 调度 / 分配写入仍单点依赖主 scheduler。
   P2P artifact 索引恒为内存态,不在 HA 覆盖内。
3. **不支持 sandbox 跨节点迁移**(`cluster_list.go`:248 有 TODO)。
4. **节点间 gRPC 明文无 TLS**——须部署在可信内网。
5. **控制面完全可选**:节点加入靠隐式发现 + 心跳,由
   `[observability.scheduler_report].enabled`(默认 `false`)、`[cluster].scheduler_endpoint`、
   `AENV_NODE_ID`(须匹配 scheduler 节点名,见 `src/observability/reporter.rs`:131)启用。
   不启用就是纯单节点,和你现在一样。

---

## 5. 推荐路线(决策树)

### 阶段 1 — 先做:单节点垂直压榨

按第 3 节调优。**先量你单个 sandbox 的真实内存占用**,用它反推单机能塞多少:

```
单机可容纳 ≈ (可用物理内存 - 系统预留) / 单 sandbox 实测内存
```

若数千个 sandbox 来自**少数模板**且单个内存不大,一台大内存机(如 1–2 TB)很可能直接够用,
根本不用上多节点。

### 阶段 2 — 超出单机内存 / PID 上限,再上多节点

用自带的 gateway + scheduler 横向扩,`static` 节点发现 + Redis binding。因默认是**盲 round_robin**,
务必二选一防止把某台塞爆 OOM:

- **省事**:给每个节点配 `node_resource_limit` 硬阈值(如 `max_memory_used_percent`)当护栏,
  塞满的节点自动被调度器跳过;
- **更优**:自己实现一个负载感知调度策略(利用已喂入的 `RichNode.Snapshot`)。

### 反模式(不要做)

跑一堆互不通信的 AgentENV,在业务代码里硬编码 sandbox 归属。你会重新实现 gateway/scheduler,
且失去统一入口、心跳健康检查、名册对账、跨节点列举等已有能力。

---

## 6. 精确算容量还差两个输入

要把"单机到底能塞多少、需不需要上多节点"算准,需要你提供:

1. **单个 sandbox 的实测内存占用**(跑起典型 workload 后 `free -h` 前后差,或看进程 RSS);
2. **这数千个 sandbox 来自几个模板**(决定共享页缓存的收益大小)。

给出这两个数,即可把第 5 节的容量公式代入具体机器,得出明确的"单机 N 个 / 需要几台"结论。

---

## 附:关键配置与代码位置速查

- 单沙箱资源:`[machine] mem_size_mib` / `vcpu_count`([config/default.toml](config/default.toml):110)
- 预热池:`[pool] low_watermark` / `high_watermark`([config/default.toml](config/default.toml):174)
- 网络 slot 上限:`NETWORK_MAX_SLOTS`([src/cfg/network.rs](src/cfg/network.rs):5)
- IP 池:`[network.internal]`([config/default.toml](config/default.toml):103)
- 无准入控制:`aggregate_resource_metrics`([src/orchestrator/metrics.rs](src/orchestrator/metrics.rs):116)
- 元数据存储:[src/orchestrator/store/in_memory.rs](src/orchestrator/store/in_memory.rs):20
- 多节点控制面:`services/gateway/`、`services/scheduler/`、`services/README.md`
- 节点入群配置:`src/observability/reporter.rs`、`src/cfg.rs`(observability / cluster / node_identity)


