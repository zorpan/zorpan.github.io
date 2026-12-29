---
title: ZooKeeper 原理与分布式协调
date: 2026-06-19 12:00:00
tags:
  - ZooKeeper
  - ZAB
  - 分布式锁
  - 面试
categories:
  - Java 进阶之路
---

> 本文是「Java 进阶之路」系列的一部分，聚焦实战与面试。

<!-- more -->

## 22.1 ZAB 协议与选举机制

ZooKeeper 是一个面向分布式系统的协调服务，底层通过 **ZAB（ZooKeeper Atomic Broadcast，原子广播）协议** 保证分布式数据的一致性与高可用性。相比通用共识算法 Paxos，ZAB 专为“主从复制（Primary-Backup）”模型优化，核心目标是保证全局写操作的严格顺序执行，以及在 Leader 崩溃后快速恢复到一致状态。

### 22.1.1 集群角色与读写流转

ZooKeeper 集群中的节点划分为三种角色，各自职责明确：

| 角色 | 读请求 | 写请求 | 参与提案投票 | 参与 Leader 选举 | 核心定位 |
|------|--------|--------|--------------|------------------|----------|
| **Leader** | 直接处理 | 直接处理并广播提案 | 是（发起方） | 是 | 集群唯一写入口，负责事务定序与调度 |
| **Follower** | 直接处理 | 转发给 Leader | 是 | 是 | 分担读流量、同步事务日志、作为候选人参与选举 |
| **Observer** | 直接处理 | 转发给 Leader | **否** | **否** | 纯粹水平扩展读吞吐量，不增加写投票延迟与选举开销 |

```text
               ┌─── 读请求（本地直接返回） ───┐
               ▼                              │
          ┌──────────┐     转发写请求    ┌──────────┐
Client ──▶│ Follower │ ───────────────▶ │  Leader  │
          └──────────┘ ◀─ Proposal/ACK ─ └──────────┘
                              │               │
                              │ Commit        │ Inform（不等待 ACK）
                              ▼               ▼
                        ┌──────────┐    ┌──────────┐
                        │ Follower │    │ Observer │ ◀── 读请求（跨机房读扩展）
                        └──────────┘    └──────────┘
```

> **为什么需要 Observer？** 如果不断增加 Follower 来提升读性能，每次写请求需要收集的过半 ACK 数量也会同步上升，导致写延迟显著恶化。Observer 只异步接收 Leader 的 `INFORM` 提交结果而不参与投票，因此在扩展读能力的同时不会拖累写吞吐。

### 22.1.2 ZXID 64 位结构

ZooKeeper 中的每一次写操作（创建、更新、删除、会话创建/关闭）都会由 Leader 分配一个全局唯一且严格递增的 64 位事务 ID，称为 **ZXID（ZooKeeper Transaction ID）**：

```text
64-bit ZXID
┌──────────────────────────────────┬──────────────────────────────────┐
│        高 32 位：epoch            │       低 32 位：counter           │
│   Leader 任期号（逻辑朝代号）      │     当前任期内的事务递增计数器      │
└──────────────────────────────────┴──────────────────────────────────┘
 示例：0x00000002_0000000A  ->  第 2 任 Leader 生成的第 10 条事务
```

- **高 32 位（`epoch`）**：表示当前 Leader 的任期号。每次选举出新 Leader 并完成同步后，`epoch` 递增 1。它天然区分了新旧 Leader，防止网络分区恢复后的旧 Leader 发送过时提案污染集群。
- **低 32 位（`counter`）**：当前任期内的事务自增序列号，从 0 开始递增；当进入新任期（`epoch + 1`）时，低 32 位重新归零。

### 22.1.3 ZAB 协议的两种工作模式

ZAB 协议在运行期会在 **崩溃恢复（Crash Recovery）** 与 **消息广播（Atomic Broadcast）** 两种模式之间切换：

#### 1. 崩溃恢复模式

当集群启动、Leader 宕机或与超过半数 Follower 失联时，整个集群停止对外写服务，进入崩溃恢复模式，包含三个阶段：

1. **选举（Leader Election）**：选出数据最新且获得过半选票的准 Leader（Prospective Leader）。
2. **发现（Discovery）**：准 Leader 收集过半 Follower 的最新任期号，生成比所有历史任期都大的 `newEpoch`，确立本任期合法性。
3. **同步（Synchronization）**：准 Leader 将自己的事务日志同步给各 Follower，直到**超过半数 Follower 与 Leader 状态完全一致**后，正式切换至消息广播模式。根据 Follower 与 Leader 的日志差异，ZAB 会智能选择同步方式：
   - **DIFF（差异同步）**：Follower 仅落后少量事务，Leader 下发增量提案补齐；
   - **TRUNC（截断回滚）**：Follower 存在旧 Leader 提出但未提交的脏事务，强制截断回滚；
   - **SNAP（全量快照）**：Follower 落后过多，直接发送内存数据树全量快照。

崩溃恢复必须严格满足 ZAB 两大一致性铁律：
- **已提交的事务绝不丢失**：只要某条事务已被旧 Leader 收到过半 ACK 并发出 COMMIT（或处于已过半持久化的状态），新选出的 Leader 必然包含该事务，最终一定同步到全体节点。
- **未提交的事务必须丢弃**：仅在旧 Leader 本地写入日志、尚未获得过半 Follower 确认的事务，在旧 Leader 重启作为 Follower 加入新集群时会被 `TRUNC` 丢弃，避免出现幽灵数据。

#### 2. 消息广播模式

进入广播模式后，ZAB 采用**简化的两阶段提交（2PC）**来处理所有写请求（取消了传统 2PC 必须全员 ACK 以及失败回滚的笨重机制）：

```text
Client           Leader              Follower 1          Follower 2
  │  1. Write Req  │                     │                   │
  │ ─────────────▶ │                     │                   │
  │                │ 2. 分配 ZXID 写本地日志│                   │
  │                │ 3. Broadcast Proposal                   │
  │                │ ──────────────────▶ │                   │
  │                │ ──────────────────────────────────────▶ │
  │                │                     │ 4. 写本地日志      │ 4. 写本地日志
  │                │ ◀───── 5. ACK ───── │                   │
  │                │ (Leader+F1 已过半!)  │                   │
  │                │ 6. Broadcast COMMIT │                   │
  │                │ ──────────────────▶ │                   │
  │                │ ──────────────────────────────────────▶ │
  │  7. Write OK   │                     │ 7. 提交内存状态树  │ 7. 提交内存状态树
  │ ◀───────────── │                     │                   │
```

- Leader 为每个 Follower 维护独立的 FIFO 队列，基于 TCP 的有序性天然保证事务按 ZXID 顺序依次投递与提交。
- 只要收集到**超过半数节点（含 Leader 自身）的 ACK**，Leader 即可立即提交并广播 `COMMIT`，无需等待慢节点或宕机节点。

### 22.1.4 FastLeaderElection 选举机制

ZooKeeper 默认采用 `FastLeaderElection` 算法进行选主，每个节点的选票核心包含三元组 **`(epoch, zxid, myid)`**（同时附带选举轮次 `logicalClock`，用于丢弃旧轮次的过期选票）。

#### 核心比较优先级

在 ZooKeeper 源码 `FastLeaderElection.totalOrderPredicate` 中，比较两张选票优劣的严格优先级为：

> **`epoch`（最大优先） > `zxid`（最大优先） > `myid`（最大优先）**

1. **先比较 `epoch`**：逻辑任期号更大的节点处于更新的朝代，直接胜出；
2. **`epoch` 相同时比较 `zxid`**：事务 ID 更大的节点拥有的最新已持久化数据最完整，直接胜出（保证已提交事务不丢失）；
3. **`epoch` 和 `zxid` 均相同时比较 `myid`**：服务器配置编号（`myid`）更大的节点胜出，用于打破平局（常见于集群首次冷启动时所有节点 `epoch=0, zxid=0`）。

#### 完整选举步骤

1. **初始自投**：每个处于 `LOOKING` 状态的节点先将选票投给自己，生成选票 `(epoch, zxid, myid)` 并广播给集群所有其他节点；
2. **接收与 PK**：节点收到其他节点的选票后，先校验选举轮次 `logicalClock`（若对方轮次更高，则更新本地轮次并清空旧选票箱）；在同一轮次下，按 **`(epoch, zxid, myid)`** 顺序与自己当前选票比较；
3. **更新投票**：如果对方选票按 `(epoch, zxid, myid)` 胜出，则将自己的投票修改为胜出方并重新广播；如果自身当前选票胜出，则保持不变；
4. **统计过半**：每次更新或收到选票后统计投票箱，一旦某个候选节点的得票数**超过集群总节点数的一半（`> N / 2`）**，再经过短暂的 `finalizeWait`（默认 200ms）确认没有更优选票到达，该候选节点当选 `Leader`，其余节点切换为 `Follower`。

#### 3 节点启动选举推演示例

假设 3 台服务器依次启动，初始 `epoch=0, zxid=0`，配置编号分别为 `myid=1, 2, 3`（过半阈值 = 2）：

1. **Server 1 启动**：投自己 `(0, 0, 1)`，仅 1 票未过半，保持 `LOOKING`；
2. **Server 2 启动**：投自己 `(0, 0, 2)` 并与 Server 1 互换选票：
   - Server 1 收到 `(0, 0, 2)`，按 `(epoch, zxid, myid)` 比较 `2 > 1`，更新选票为 `(0, 0, 2)` 并广播；
   - Server 2 收到 `(0, 0, 1)`，自身胜出维持 `(0, 0, 2)`；
   - 此时 Server 2 获得 2 票（超过半数 `3/2`），**Server 2 当选 Leader**，Server 1 成为 Follower；
3. **Server 3 启动**：虽然 `myid=3` 最大，但集群已存在稳定 Leader（Server 2 状态为 `LEADING`），Server 3 收到状态通知后直接放弃竞争，转为 Follower 并与 Server 2 同步数据。

---

## 22.2 数据模型与 Watcher 机制

### 22.2.1 ZNode 树形数据模型与 Stat 元数据

ZooKeeper 维护一棵全量驻留在内存中的层次化命名空间树（DataTree），每个节点称为 **ZNode**，既像文件一样可以存储字节数组数据，又像目录一样可以挂载子节点：

```text
/
├── /services
│   ├── /services/order-service
│   │   ├── /services/order-service/10.0.1.11:8080   (临时节点)
│   │   └── /services/order-service/10.0.1.12:8080   (临时节点)
│   └── /services/payment-service
├── /config
│   └── /config/datasource                           (持久节点)
└── /locks
    └── /locks/order-create                          (容器节点)
        ├── /locks/order-create/lock-0000000001      (临时顺序节点)
        └── /locks/order-create/lock-0000000002      (临时顺序节点)
```

> **容量约束**：每个 ZNode 默认最大仅允许存储 **1 MB** 数据（由 `jute.maxbuffer` 参数控制）。ZooKeeper 专为存储协调元数据、配置项和状态标识设计，切忌将其当成常规数据库或大对象存储使用。

每个 ZNode 都附带一份 `Stat` 元数据，核心字段如下：

| Stat 字段 | 含义与作用 |
|-----------|------------|
| `czxid` / `mzxid` / `pzxid` | 分别记录创建节点、修改节点数据、变更子节点列表时的 ZXID |
| `version` | 数据版本号，每次 `setData` 自增 1，可实现类似 CAS 的乐观锁更新 |
| `cversion` / `aversion` | 子节点列表版本号 / ACL 权限版本号 |
| `ephemeralOwner` | 若为临时节点则记录所属会话的 `sessionId`，持久节点为 `0` |
| `dataLength` / `numChildren` | 当前节点数据字节长度 / 直接子节点数量 |

### 22.2.2 ZNode 节点类型全解析

ZooKeeper 基础节点由「持久/临时」与「普通/顺序」正交组合出 4 种类型，并在 **ZooKeeper 3.5+** 新增了容器节点与 TTL 节点：

| 节点类型（`CreateMode`） | 生命周期特征 | 典型用途 |
|--------------------------|--------------|----------|
| `PERSISTENT` | 持久节点，显式删除前永久存在 | 静态配置、父目录 |
| `PERSISTENT_SEQUENTIAL` | 持久顺序节点，服务端自动追加 10 位递增序号 | 分布式全局唯一 ID、持久化队列 |
| `EPHEMERAL` | 临时节点，绑定创建者 Session，会话失效自动删除 | 服务注册实例、存活探测 |
| `EPHEMERAL_SEQUENTIAL` | 临时顺序节点，会话失效自动删除且带全局有序编号 | 分布式锁、Leader 选主 |
| `CONTAINER`（ZK 3.5+） | 容器节点，**当其最后一个子节点被删除后，服务端会定时自动回收该父节点** | 分布式锁父目录、动态分组目录，杜绝空节点泄漏 |
| `PERSISTENT_WITH_TTL` / `PERSISTENT_SEQUENTIAL_WITH_TTL`（ZK 3.5+） | 带过期时间的持久节点（需在服务端配置 `zookeeper.extendedTypesEnabled=true`），超过 TTL 未更新且无子节点时自动清理 | 带生存期的配置或租约元数据 |

> **关键约束**：**临时节点（`EPHEMERAL` / `EPHEMERAL_SEQUENTIAL`）绝不允许拥有子节点**！尝试在临时节点下创建子节点会直接抛出 `KeeperException.NoChildrenForEphemeralsException`。原因是临时节点强绑定于创建者的 Session 生命周期，如果允许其他客户端在其下挂载子节点，会话断开时子节点归属与级联删除语义将产生矛盾。

### 22.2.3 Watcher 机制与持久监听演进

Watcher 是 ZooKeeper 实现发布/订阅模式的核心事件通知机制，具备以下特性：

- **轻量级通知**：服务端仅发送事件类型（如 `NodeDataChanged`、`NodeChildrenChanged`、`NodeDeleted`）和节点路径，**不附带变更后的具体数据**，避免大包推送引发网络风暴；客户端收到事件后需按需主动拉取最新内容。
- **异步串行触发**：客户端本地由专门的 `EventThread` 顺序回调 Watcher，因此切忌在 Watcher 回调中执行耗时阻塞逻辑，否则会阻塞后续事件分发。
- **一次性触发 vs 原生持久监听**：
  - **经典 Watcher（ZK 3.5 及之前）**：通过 `getData`、`exists`、`getChildren` 注册的 Watcher 是**一次性（One-Time Trigger）**的，触发一次后即被服务端移除，必须手动重新注册。在“收到通知 → 重新注册”的微小窗口期内若节点再次变更，客户端不会收到中间事件，因此重注册时务必顺带读取最新全量状态做最终对齐。
  - **原生持久监听（ZooKeeper 3.6.0+）**：ZK 3.6.0 正式引入 `zk.addWatch(path, watcher, mode)` API，支持两种持久模式，彻底告别手工重复注册：
    - `AddWatchMode.PERSISTENT`：持续监听单个节点的创建、删除、数据变更与子节点变更；
    - `AddWatchMode.PERSISTENT_RECURSIVE`：持续**递归监听**目标节点及其整个子树下的所有变更，非常适合配置目录监控与服务治理。

下面演示可直接编译参考的经典重注册写法与 ZK 3.6+ 原生持久监听写法：

```java
import org.apache.zookeeper.AddWatchMode;
import org.apache.zookeeper.KeeperException;
import org.apache.zookeeper.WatchedEvent;
import org.apache.zookeeper.Watcher;
import org.apache.zookeeper.ZooKeeper;
import org.apache.zookeeper.data.Stat;

import java.nio.charset.StandardCharsets;

public class ZkWatcherDemo {

    private final ZooKeeper zk;

    public ZkWatcherDemo(ZooKeeper zk) {
        this.zk = zk;
    }

    /**
     * 1. 经典一次性 Watcher：触发后必须重新注册并拉取最新全量数据
     */
    public void watchConfigOnce(String path) throws KeeperException, InterruptedException {
        Stat stat = new Stat();
        byte[] data = zk.getData(path, new Watcher() {
            @Override
            public void process(WatchedEvent event) {
                if (event.getType() == Watcher.Event.EventType.NodeDataChanged) {
                    try {
                        // 重新拉取最新配置并再次注册 Watcher
                        watchConfigOnce(path);
                    } catch (KeeperException | InterruptedException e) {
                        if (e instanceof InterruptedException) {
                            Thread.currentThread().interrupt();
                        }
                        throw new RuntimeException("重新加载配置失败: " + path, e);
                    }
                }
            }
        }, stat);

        String configValue = new String(data, StandardCharsets.UTF_8);
        reloadConfig(path, configValue, stat.getVersion());
    }

    /**
     * 2. ZooKeeper 3.6.0+ 原生持久递归监听：一次注册，持续生效
     */
    public void watchConfigTreePersistently(String rootPath) throws KeeperException, InterruptedException {
        zk.addWatch(rootPath, event -> {
            Watcher.Event.EventType type = event.getType();
            String changedPath = event.getPath();
            if (type == Watcher.Event.EventType.NodeDataChanged
                    || type == Watcher.Event.EventType.NodeCreated) {
                try {
                    Stat stat = new Stat();
                    byte[] latest = zk.getData(changedPath, false, stat);
                    reloadConfig(changedPath, new String(latest, StandardCharsets.UTF_8), stat.getVersion());
                } catch (KeeperException | InterruptedException e) {
                    if (e instanceof InterruptedException) {
                        Thread.currentThread().interrupt();
                    }
                    // 生产环境记录日志并触发异步重试对账
                }
            }
        }, AddWatchMode.PERSISTENT_RECURSIVE);
    }

    private void reloadConfig(String path, String content, int version) {
        System.out.printf("热更新配置 path=%s, version=%d, content=%s%n", path, version, content);
    }
}
```

---

## 22.3 ZooKeeper 典型应用场景

| 应用场景 | 使用的 ZNode 类型 | 核心机制 | 典型工业案例 |
|----------|-------------------|----------|--------------|
| **配置中心** | 持久节点 | Watcher 监听变更 + 客户端主动拉取热更新 | 轻量级分布式配置下发 |
| **命名服务** | 持久 / 持久顺序节点 | 全局唯一路径映射、顺序后缀生成全局唯一 ID | 分布式资源路径统一寻址 |
| **服务注册与发现** | 持久父目录 + 临时实例节点 | 实例上线建临时节点，宕机超时自动摘除，消费者监听子节点变化 | Dubbo（早期默认注册中心） |
| **集群管理与 Master 选主** | 临时节点 / 临时顺序节点 | 监控在线节点列表；抢占唯一节点或取最小序号节点当选 Master | HDFS NameNode HA、HBase Master、Kafka 早期 Controller |
| **分布式锁** | 容器父节点 + 临时顺序节点 | 最小序号持锁 + 仅监听前驱节点防羊群效应 | Apache Curator `InterProcessMutex` |
| **分布式队列 / 屏障** | 持久顺序节点 / 临时节点 | 按序号 FIFO 出队；子节点数量达阈值释放屏障 | 分布式任务调度同步 |

### 核心场景深入拆解

1. **配置中心**：将公共配置写入持久节点（如 `/config/prod/db`），集群所有应用实例启动时读取初始配置并注册 Watcher（推荐 ZK 3.6+ `AddWatchMode.PERSISTENT`）。配置修改后，所有监听节点几乎同时收到 `NodeDataChanged` 通知并刷新内存配置。需要注意，如果企业存在成千上万个微服务的复杂灰度配置、权限审计与多环境治理需求，生产中通常会采用专用配置中心（如 Nacos Config、Apollo）。
2. **命名服务（Naming Service）**：分布式系统中常需要为资源、节点或任务分配全局唯一标识。利用 ZooKeeper 路径天然全局唯一的特性，可以直接作为统一命名目录；借助 `PERSISTENT_SEQUENTIAL` 节点自带的全局单调递增编号，也能生成轻量级分布式 ID（但受限于磁盘事务日志写入 QPS，不适合每秒数万级的高频发号场景）。
3. **服务注册与发现**：
   - **注册**：服务提供者启动时在 `/services/order-service` 下创建**临时节点**（路径携带 `IP:Port`，节点数据存放权重、分组、协议等元数据）；
   - **发现**：服务消费者启动时调用 `getChildren("/services/order-service", watcher)` 拉取全量实例列表并缓存在本地内存，路由调用直接走本地列表；
   - **故障摘除**：若某台服务提供者进程崩溃或断网，超过 Session 超时时间后 ZooKeeper 自动删除其临时节点，触发 `NodeChildrenChanged` 事件通知消费者刷新本地路由表。
4. **集群管理与 Master 选主**：
   - **存活监控**：所有 Worker 在 `/cluster/nodes` 下创建临时节点，管理端只需监听该父节点即可实时感知集群扩缩容与节点宕机；
   - **高可用选主**：在有状态主备组件（如分布式任务调度中心、HDFS NameNode）中，所有候选节点同时尝试创建临时节点（抢占模式）或创建临时顺序节点并判断自己是否为最小序号。一旦现任 Master 宕机，其临时节点自动删除，备节点立即收到通知接管主节点职责，实现毫秒~秒级自动故障转移（Failover）。

---

## 22.4 ZooKeeper 与分布式协调

### 22.4.1 奇数节点（2N + 1）与过半原则（Quorum）防脑裂

生产环境部署 ZooKeeper 集群时，节点总数通常选择 **3、5、7 等奇数（`2N + 1`）**，这背后是 ZAB **过半原则（Quorum）** 与容错成本的精确权衡：

| 集群总节点数 | 最小过半票数（`> Total / 2`） | 最大容忍宕机数 | 容错性价比分析 |
|--------------|-------------------------------|----------------|----------------|
| 3 节点 | 2 | **1** | 性价比最高，最常见生产起步规模 |
| 4 节点 | 3 | **1** | 多花 1 台机器且写延迟更高，但**容错能力与 3 节点完全相同** |
| 5 节点 | 3 | **2** | 适合核心高可用业务，允许滚动升级 1 台时再意外宕机 1 台 |
| 6 节点 | 4 | **2** | 同理不如 5 节点划算 |
| 7 节点 | 4 | **3** | 跨机房多活高容灾场景（节点过多会拖慢写投票吞吐） |

#### 过半原则如何彻底防脑裂（Split-Brain）？

假设一个 5 节点集群发生机房网络分区，被切割为 **分区 A（3 个节点）** 和 **分区 B（2 个节点）**：
- **若原 Leader 落在分区 B（少数派）**：分区 A 拥有 3 个节点（`>= 3` 过半），成功选出新 Leader（`epoch + 1`）继续提供读写服务；而分区 B 中的旧 Leader 收到客户端写请求后，广播 `Proposal` 最多只能凑齐 2 个 ACK（未过半），**无法提交任何事务**，从而彻底杜绝双主并发写入引发的数据分裂。
- **反观 4 节点偶数集群**：一旦发生对半网络分区（2 vs 2），**两边都无法凑齐 3 票过半**，整个集群彻底失去写能力。而奇数节点（`2N + 1`）只要划分为两派，必然有一派节点数 `>= N + 1` 能够持续对外服务。

### 22.4.2 Session 心跳与临时节点超时自动清理

ZooKeeper 的分布式锁、选主和服务注册全部建立在 **Session（会话）** 机制之上：

1. **会话建立与分桶过期管理**：客户端连接集群后获得全局唯一 `sessionId`，协商出一个位于 `[2 * tickTime, 20 * tickTime]` 之间的 `sessionTimeout`。Leader 内部通过 `SessionTrackerImpl` 采用**时间分桶（Bucket）策略**管理成千上万个会话——按 `tickTime` 划分过期桶，每次客户端有读写或心跳交互就把该会话挪到更晚的桶中，后台线程只需定期检查当前到期桶，即可高效批量过期超时会话，无需全表扫描。
2. **心跳保活**：客户端空闲时每隔 `sessionTimeout / 3` 向服务端发送 `PING` 心跳包维持会话活性。
3. **闪断重连 vs 会话彻底过期**：
   - 若因网络抖动断开连接，客户端触发 `Disconnected` 事件并自动尝试重连集群内其他节点。只要在 `sessionTimeout` 到期前重新连上，原 `sessionId` 恢复有效（`SyncConnected`），临时节点安然无恙；
   - 若超过 `sessionTimeout` 仍未收到心跳，Leader 会发起一条全局 `closeSession` 事务，**原子删除该会话创建的全部临时节点**并广播通知所有监听者；之后原客户端重连时会收到 `Expired` 事件，必须丢弃旧实例、重建 ZooKeeper 连接并重新走注册/加锁流程。

### 22.4.3 分布式锁设计与消除羊群效应

如果采用朴素做法——所有客户端同时竞争创建同一个临时节点 `/locks/order`，失败者全部对该节点注册 Watcher——那么锁释放瞬间，ZooKeeper 会同时向成百上千个等待客户端推送通知，所有客户端一拥而上争抢锁，只有一个成功、其余再次失败并重新注册监听，这就是典型的 **羊群效应（Herd Effect / 惊群效应）**，瞬间产生巨大的网络与 CPU 风暴。

#### 工业级方案：临时顺序节点 + 仅监听前驱节点

```text
/locks/order (Container 容器父节点)
  ├── lock-0000000001  ──▶ [Client A] 序号最小，成功持有锁！
  ├── lock-0000000002  ──▶ [Client B] 仅监听 lock-0000000001 的 NodeDeleted
  ├── lock-0000000003  ──▶ [Client C] 仅监听 lock-0000000002 的 NodeDeleted
  └── lock-0000000004  ──▶ [Client D] 仅监听 lock-0000000003 的 NodeDeleted
```

核心流程如下：
1. 客户端在锁父路径下创建**临时顺序节点**（如 `lock-0000000002`）；
2. 调用 `getChildren` 获取父路径下所有子节点并按序号升序排序；
3. 若自己创建的节点排在第一位，立即获取锁并执行业务；
4. 若不是第一位，则找到**紧排在自己前面的那个节点**（`lock-0000000001`），调用 `exists(prevNode, watcher)` 仅监听其删除事件后阻塞挂起；
5. 当持有锁的客户端执行完毕删除节点（或宕机超时被服务端自动删除）时，**只会精准唤醒排在下一位的单个客户端**，彻底消除羊群效应，且天然具备**公平锁（FIFO）**特性；在客户端本地再维护 `ConcurrentHashMap<Thread, LockData>` 计数器即可支持**可重入**。

### 22.4.4 Apache Curator 生产实战

直接使用 ZooKeeper 原生 API 处理断线重连、Session 过期重建、可重入锁与选主极易写出隐蔽 Bug。生产环境强烈推荐使用 Apache 官方顶级项目 **Curator**（需引入 `curator-recipes` 依赖，版本与 ZooKeeper 服务端匹配）。

#### 1. 分布式可重入锁（`InterProcessMutex`）

```java
import org.apache.curator.RetryPolicy;
import org.apache.curator.framework.CuratorFramework;
import org.apache.curator.framework.CuratorFrameworkFactory;
import org.apache.curator.framework.recipes.locks.InterProcessMutex;
import org.apache.curator.retry.ExponentialBackoffRetry;

import java.util.concurrent.TimeUnit;

public class CuratorDistributedLockDemo {

    private final CuratorFramework client;

    public CuratorDistributedLockDemo(String connectString) {
        // 指数退避重试策略：初始间隔 1 秒，最多重试 3 次
        RetryPolicy retryPolicy = new ExponentialBackoffRetry(1000, 3);
        this.client = CuratorFrameworkFactory.builder()
                .connectString(connectString)
                .sessionTimeoutMs(30_000)
                .connectionTimeoutMs(10_000)
                .retryPolicy(retryPolicy)
                .namespace("order-app")
                .build();
        this.client.start();
    }

    public void executeWithLock(String orderNo, Runnable businessTask) {
        // Curator 底层自动使用 Container 父节点 + 临时顺序节点 + 前驱监听
        InterProcessMutex lock = new InterProcessMutex(client, "/locks/order/" + orderNo);
        boolean acquired = false;
        try {
            // 带超时获取可重入排他锁，防止无限阻塞
            acquired = lock.acquire(5, TimeUnit.SECONDS);
            if (!acquired) {
                throw new IllegalStateException("获取分布式锁超时，orderNo=" + orderNo);
            }
            businessTask.run();
        } catch (Exception e) {
            if (e instanceof InterruptedException) {
                Thread.currentThread().interrupt();
            }
            throw new RuntimeException("分布式锁执行异常", e);
        } finally {
            // 仅在当前线程确实持有锁时释放，避免误释或抛 IllegalMonitorStateException
            if (acquired && lock.isAcquiredInThisProcess()) {
                try {
                    lock.release();
                } catch (Exception e) {
                    // 记录释放失败日志（会话超时后 ZK 也会兜底自动清理临时节点）
                    System.err.println("释放锁失败: " + e.getMessage());
                }
            }
        }
    }

    public void close() {
        client.close();
    }
}
```

#### 2. 高可用主节点选举（`LeaderLatch`）

```java
import org.apache.curator.framework.CuratorFramework;
import org.apache.curator.framework.recipes.leader.LeaderLatch;
import org.apache.curator.framework.recipes.leader.LeaderLatchListener;

import java.io.IOException;

public class CuratorLeaderElectionDemo {

    private final LeaderLatch leaderLatch;

    public CuratorLeaderElectionDemo(CuratorFramework client, String nodeId) {
        // 所有候选节点监听同一个选举路径，nodeId 标识当前实例（如 IP:Port）
        this.leaderLatch = new LeaderLatch(client, "/election/scheduler-master", nodeId);
        this.leaderLatch.addListener(new LeaderLatchListener() {
            @Override
            public void isLeader() {
                System.out.println("当前节点 [" + nodeId + "] 当选 Master，启动调度核心任务");
                startMasterScheduler();
            }

            @Override
            public void notLeader() {
                System.out.println("当前节点 [" + nodeId + "] 失去 Master 身份，立即停止调度防双主");
                stopMasterScheduler();
            }
        });
    }

    public void start() throws Exception {
        leaderLatch.start();
    }

    public boolean isCurrentNodeMaster() {
        return leaderLatch.hasLeadership();
    }

    public void shutdown() throws IOException {
        // 关闭时主动删除自身临时顺序节点，触发其他节点秒级接任
        leaderLatch.close();
    }

    private void startMasterScheduler() {
        // 启动仅允许主节点执行的任务
    }

    private void stopMasterScheduler() {
        // 停止调度并释放本地资源
    }
}
```

> **ZK 分布式锁 vs Redis（Redisson）分布式锁怎么选？**
> - **ZooKeeper 锁**：基于强一致 ZAB 协议与临时节点，不存在 Redis 异步主从切换导致的“锁丢失”问题，也无需维护看门狗续期（由 TCP 心跳自然续期），可靠性极高；但每次加解锁都要走集群磁盘日志共识，并发吞吐量（通常数千 QPS）远低于 Redis。适合**强一致性要求、低频高价值协调场景**（如选主、关键任务调度）。
> - **Redis 锁**：纯内存操作，吞吐量可达数万~十万 QPS，性能极佳；但在极端主从异步故障切换下存在短暂锁失效风险。适合**高并发业务防重与短平快扣减场景**。

---

## 面试精选

### 1. ZooKeeper 的 ZAB 协议是什么？Leader 选举时如何比较优先级？

ZAB（ZooKeeper Atomic Broadcast）是专为 ZooKeeper 主从架构设计的崩溃恢复与原子广播协议，包含两种工作模式：
- **消息广播模式**：所有写请求统一由 Leader 分配全局递增的 64 位 `ZXID`（高 32 位 `epoch` + 低 32 位事务计数），以简化版 2PC 广播给 Follower，收到**超过半数 ACK** 即可提交（`COMMIT`），保证全局事务顺序一致性。
- **崩溃恢复模式**：当 Leader 故障或集群启动时，依次执行**选举 → 发现（确立新 `epoch`）→ 同步（DIFF/TRUNC/SNAP）**，严格保证“**已提交的事务不丢失，未提交的事务被丢弃**”。

在 `FastLeaderElection` 选举中，节点按 **`epoch`（任期号） > `zxid`（事务 ID） > `myid`（节点编号）** 的优先级比较选票，按胜出方更新自己的投票并广播，获得超过半数选票的候选人当选 Leader。

### 2. ZooKeeper 如何实现分布式锁？为什么不会产生羊群效应？

核心实现基于 **容器父节点 + 临时顺序节点 + 前驱节点监听**：
1. 每个加锁请求在父路径下创建临时顺序节点（会话断开自动删除，防死锁）；
2. 拉取所有子节点排序，若自己是最小序号则获取锁成功；
3. 否则**只对排在自己前一位的节点**注册 `NodeDeleted` 监听并阻塞等待；
4. 前驱节点释放锁或宕机超时被清理时，只精准唤醒紧随其后的单个节点，不会同时唤醒所有等待者，从而彻底消除**羊群效应**。生产中直接使用 Apache Curator 的 `InterProcessMutex`。

### 3. ZooKeeper 和 Eureka 的区别？ZooKeeper 保证强一致性读吗？

- **CAP 取向不同**：ZooKeeper 偏向 **CP**（一致性与分区容错性），当网络分区或 Leader 宕机触发选举时（通常数百毫秒到数秒），写服务不可用，少数派分区也会停止服务；Eureka 采用去中心化对等架构，偏向 **AP**（可用性），即使节点间同步滞后或进入自我保护模式，仍优先保障服务列表可读可用。
- **关于读一致性的严谨辨析**：很多资料笼统地说“ZK 是强一致的”，但实际上 ZooKeeper 默认保证的是**顺序一致性（Sequential Consistency）**而非严格的**线性一致性（Linearizability）**。因为写请求只要**过半节点 ACK** 就会向客户端返回成功，此时尚未完成同步的少数 Follower 仍可能对外提供读服务，客户端连到该 Follower 可能会读到略微滞后的旧数据。如果业务要求**严格线性一致读（读取到全局最新已提交数据）**，客户端必须在调用 `getData` 之前显式调用一次 **`sync()`** 命令，强制当前 Follower 与 Leader 同步齐平后再读。

### 4. 为什么 ZooKeeper 集群通常部署奇数个节点（如 3、5 台）？

因为 ZAB 依赖**过半原则（Quorum，`> N/2`）**进行选主和事务提交：
- **容错性价比**：3 节点和 4 节点都只能容忍 1 台机器宕机（过半数分别是 2 和 3），5 节点和 6 节点都只能容忍 2 台宕机。增加到偶数不仅多花一台服务器成本、增加了写投票的同步开销，还**没有提升任何容错能力**。
- **分区可用性**：发生网络两分区时，奇数节点（`2N + 1`）必然有一侧满足过半（`>= N + 1`）可继续提供服务，而偶数节点一旦对半分裂（如 2 vs 2），两侧都无法过半，整个集群彻底不可用。

---

**系列导航**：📖 返回总纲：{% post_link 'Java开发工程师学习进阶大纲' 'Java 进阶学习大纲' %} ｜ ⬅️ 上一篇：{% post_link '第二十一章：分布式系统核心' %} ｜ ➡️ 下一篇：{% post_link '第二十三章：高可用架构' %}
