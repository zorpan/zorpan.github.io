---
title: Redis 深度解析：数据结构、持久化与分布式锁
date: 2026-06-16 14:00:00
tags:
  - Redis
  - 缓存
  - 分布式锁
  - 面试
categories:
  - Java 进阶之路
---

> 本文是「Java 进阶之路」系列的一部分，聚焦实战与面试。

<!-- more -->

## 12.1 数据类型及底层数据结构

### 12.1.1 五种基本数据类型与编码演进

| 类型 | 底层编码（含 Redis 7.0/7.2 演进） | 说明 |
|------|----------------------------------|------|
| **String** | `int` / `embstr`（≤ 44B） / `raw`（> 44B） | 底层基于 SDS；可存字符串、整数或二进制数据 |
| **Hash** | **`listpack`**（Redis 7.0+，之前为 `ziplist`） / `hashtable` | 键值对集合，适合存储对象属性 |
| **List** | `quicklist`（双向链表 + 节点为 **`listpack`**，Redis 7.0+ 替代 `ziplist`） | 有序列表，支持两端高效推入弹出 |
| **Set** | `intset` / **`listpack`**（Redis 7.2+，非整数小集合） / `hashtable` | 无序去重集合，支持交并差集 |
| **ZSet** | **`listpack`**（Redis 7.0+，之前为 `ziplist`） / `skiplist` + `hashtable` | 有序集合，按 double 分数排序 |

> **高频考点：String 的 `embstr` 与 `raw` 为什么以 44 字节为分界？**
> Redis 内存分配器 `jemalloc` 常用最小紧凑分配块为 **64 字节**。`embstr` 编码只需一次内存分配，将 `redisObject`（16 字节）+ `sdshdr8` 头部（3 字节：`len` 1B + `alloc` 1B + `flags` 1B）+ 字符串字节内容 + 末尾结束符 `\0`（1 字节）放在同一块连续 64 字节空间中，剩余可存字符串最大长度恰好为 **`64 - 16 - 3 - 1 = 44` 字节**。超过 44 字节（或对只读的 `embstr` 执行 `APPEND` 等修改）时，自动转为两次独立内存分配的 `raw` 编码。

### 12.1.2 核心底层数据结构

**1. SDS（Simple Dynamic String）**

Redis 3.2+ 为最大化节省内存，按字符串长度将 SDS 细分为 5 种结构体（`sdshdr5` / `sdshdr8` / `sdshdr16` / `sdshdr32` / `sdshdr64`），并通过 `__attribute__((__packed__))` 取消字节对齐填充（以 `sdshdr8` 为例）：

```c
struct __attribute__ ((__packed__)) sdshdr8 {
    uint8_t len;         // 已使用的字节长度（O(1) 获取）
    uint8_t alloc;       // 分配的总字节容量（不含头部与末尾 '\0'）
    unsigned char flags; // 低 3 位标识 SDS 类型（sdshdr5/8/16/32/64），高 5 位未使用
    char buf[];          // 柔性字节数组，末尾自动补 '\0' 兼容部分 C 字符串函数
};
```

- **二进制安全**：通过 `len` 而非 `\0` 判断结束，可存图片/序列化字节等任意二进制数据
- **O(1) 获取长度**：直接读取 `len`，避免 C 字符串 `strlen` O(N) 遍历
- **空间预分配与惰性空间释放**：杜绝缓冲区溢出并大幅减少 `malloc`/`realloc` 次数

**2. `ziplist`、`listpack` 与 `intset`**

- **`ziplist`（压缩列表，Redis 7.0 前使用）**：一整块连续内存，每个节点记录 `prevlen`（前一个节点的字节长度：前节点 `< 254B` 占 1 字节，`>= 254B` 占 5 字节）。**致命缺陷是“连锁更新（Cascade Update）”**：若中间插入或修改一个 ≥254B 的节点，可能引发后续连续多个接近 254B 的节点 `prevlen` 全从 1B 扩为 5B，导致连续多次内存重分配，最坏时间复杂度退化为 O(N²)。
- **`listpack`（紧凑列表，Redis 7.0 全面取代 `ziplist`）**：同样是一整块连续内存，但彻底重构了节点布局——**不再存储前一个节点的长度，而是在当前节点末尾存储自身的总长度（`element-tot-len`）**。既保留了向前/向后双向遍历能力，又因为单个节点长度变化绝不影响相邻节点，**从根源彻底消除了连锁更新问题**（Redis 7.0 中 Hash/ZSet/QuickList 全面切换至 `listpack`，Redis 7.2 连 Set 小集合也引入了 `listpack`）。
- **`intset`（整数集合）**：当 Set 中所有元素均为整数且数量不超过 `set-max-intset-entries`（默认 512）时采用。底层为升序排列的紧凑整数数组，支持 `int16_t` → `int32_t` → `int64_t` **只升不降的动态编码升级**，查找采用二分查找 O(log N)。

**3. `QuickList`（快速列表，List 底层）**

```text
quicklist = 双向链表 + 每个链表节点包裹一个 listpack（Redis 7.0+，旧版本为 ziplist）
兼顾了链表的头尾 O(1) 灵活操作与 listpack 的内存紧凑性（可通过 list-max-listpack-size 控制单节点大小）
```

**4. `Dict`（哈希表与渐进式 Rehash）**

```text
dict
├── ht[0]：当前主哈希表
└── ht[1]：仅在渐进式 rehash 期间使用的目标哈希表

哈希冲突：链地址法（头插法）
触发扩容阈值（负载因子 load_factor = used / size）：
  - 当前无 BGSAVE / BGREWRITEAOF 后台子进程时：load_factor >= 1
  - 正在执行 BGSAVE / BGREWRITEAOF 时：load_factor >= 5（尽量减少写时复制 COW 内存开销）
触发缩容阈值：load_factor < 0.1

渐进式 rehash 机制：
1. 每次客户端对字典执行增、删、改、查时，顺带迁移 ht[0] 中一个非空桶到 ht[1]；
2. 即使没有客户端请求，Redis 后台定时任务 serverCron 也会周期性分片迁移，防止冷字典滞留；
3. rehash 期间读写路由规则：
   - 查 / 删 / 改：先查 ht[0]，未命中再查 ht[1]；
   - 新增（插入）：一律直接写入 ht[1]，确保 ht[0] 元素只减不增，迁移完毕后由 ht[1] 替换 ht[0]。
```

**5. `SkipList`（跳表）**

```text
Level 4:  1 ───────────────────────────→ 9 → NULL
Level 3:  1 ──────→ 5 ──────────────────→ 9 → NULL
Level 2:  1 ──→ 3 → 5 ──→ 7 ────────────→ 9 → NULL
Level 1:  1 ⇄ 2 ⇄ 3 ⇄ 4 ⇄ 5 ⇄ 6 ⇄ 7 ⇄ 8 ⇄ 9 → NULL   ← 最底层双向链表（支持 forward/backward）
```

- 多层有序索引链表，平均查找/插入/删除复杂度为 O(log N)
- ZSet 大集合时由 **`skiplist` + `hashtable`** 组合实现：`hashtable` 保证 `ZSCORE` O(1) 按成员查分数，`skiplist` 保证按分数有序与范围查询
- 新节点层高按幂次定律随机生成（Redis 中晋升概率 `p = 0.25`，最高 32 层）

**ZSet 为什么用跳表而不用红黑树？（单线程 Redis 真实设计考量）**
1. **实现简洁，代码易维护**：无需红黑树复杂的左右旋转和颜色修复逻辑。
2. **范围查询极度高效**：定位起点后，沿**最底层双向链表**顺着指针直接遍历即可（`ZRANGE` / `ZRANGEBYSCORE`），无需像红黑树那样做中序遍历回溯。
3. **内存开销更低且可调**：在 `p = 0.25` 下，跳表每个节点平均仅需 `1 / (1 - 0.25) ≈ 1.33` 个前向指针，比红黑树每个节点固定维护 2 个子指针（及父指针/颜色位）更省内存，且可通过调整 `p` 灵活权衡空间与时间。
4. **原生支持高效按排名（Rank）定位**：跳表在每层前向指针上记录了跨度 `span`，使得 `ZRANK` / 按下标区间查询也能在 O(log N) 完成。

---

## 12.2 持久化机制

### 12.2.1 RDB（Redis Database）

```text
将某一时刻的内存全量数据生成二进制紧凑快照文件（dump.rdb）

触发方式：
- SAVE：由主线程同步执行，完全阻塞所有客户端请求（生产禁用）
- BGSAVE：fork 子进程异步持久化，利用操作系统 COW（写时复制）机制
- 自动触发：配置文件如 save 3600 1（3600 秒内至少有 1 次修改）

优势：文件紧凑体积小，宕机全量恢复极快，适合冷备与主从全量同步
劣势：无法做到秒级持久化，宕机可能丢失上次快照之后的增量写入
```

**COW（Copy-On-Write，写时复制）机制：**
1. `BGSAVE` 调用 `fork()` 创建子进程，父子进程初始共享同一批物理内存页（页表只读）
2. 当父进程处理新写命令修改某内存页时，触发缺页异常，OS 仅复制被修改的那一页供父进程写入
3. 子进程始终只读 `fork()` 瞬间的静态内存视图，互不干扰

### 12.2.2 AOF（Append Only File）与 Redis 7.0 Multi-Part AOF

```text
以文本日志形式顺序追加记录每一条写命令，重启时重放命令还原数据

刷盘策略（appendfsync）：
- always：每条写命令后立即 fsync（最安全，但磁盘 I/O 开销极大）
- everysec：先写 OS Page Cache，由后台线程每秒 fsync 一次（推荐，最多丢 1 秒数据）
- no：完全交由操作系统决定刷盘时机（性能最好，宕机丢失风险不可控）

传统 AOF 重写（BGREWRITEAOF）：
- fork 子进程根据当前内存状态生成精简后的新 AOF 文件（合并冗余命令）
- 重写期间主进程新写入的命令同时写入 AOF 缓冲区与 AOF 重写缓冲区，完成后合并替换旧文件
```

**Redis 7.0 重大演进：Multi-Part AOF（多部分 AOF）**
- 旧版单 AOF 文件在重写期间需要维护庞大的内存重写缓冲区并发送给子进程，内存占用与磁盘双写开销较大。
- **Redis 7.0 引入 Multi-Part AOF**，将原本单一的 AOF 文件拆分为三类：
  1. **`base` 文件**：基础全量持久化文件（可以是 RDB 二进制格式或 AOF 文本格式）；
  2. **`incr` 文件**：增量命令日志文件，AOF 重写期间主进程的新写命令直接打开一个新的 `incr` 文件顺序追加，不再需要庞大的内存重写缓冲区；
  3. **`manifest` 清单文件**：记录并追踪当前有效及历史 `base`/`incr` 文件的状态与加载顺序，崩溃恢复和版本切换更加原子可靠。

### 12.2.3 混合持久化（Redis 4.0+，`aof-use-rdb-preamble yes`）

```text
AOF 重写时，前半部分直接写入 RDB 二进制快照（恢复极快），后半部分追加增量 AOF 命令（丢失极少）
兼顾了 RDB 的加载速度与 AOF 的数据安全性（Redis 5.0+ 默认开启）
```

| 方式 | 数据安全性 | 恢复速度 | 文件体积 |
|------|-----------|---------|---------|
| RDB | 可能丢几分钟数据 | 极快 | 小 |
| 纯 AOF（`everysec`） | 最多丢 1 秒 | 较慢 | 较大 |
| 混合持久化 / Multi-Part AOF | 最多丢 1 秒 | 快 | 适中 |

---

## 12.3 过期删除与内存淘汰策略

> **区分两个概念**：**过期 Key 删除策略**处理的是“TTL 已到期的 Key 何时清理”，而**内存淘汰策略**处理的是“已用内存达到 `maxmemory` 上限时如何主动驱逐数据”。两者协同保障 Redis 内存可控。

### 12.3.1 过期 Key 删除策略（惰性删除 + 定期删除）

1. **惰性删除（Lazy Expiration）**：读取/写入某个 Key 时先检查是否已过期，若过期则立刻删除并返回空。优点是对 CPU 极友好；缺点是如果大量过期 Key 再也不被访问，会持续滞留内存。
2. **定期删除（Active Expiration）**：Redis 定时任务 `serverCron`（默认每秒 10 次）每次随机抽取部分设置了过期时间的 Key 校验并删除已过期者（若本轮过期比例超过 25% 会循环再抽，但严格受执行时间上限约束，防止阻塞主线程）。
3. **内存淘汰兜底**：当惰性删除 + 定期删除仍无法阻止内存触达 `maxmemory` 时，正式触发内存淘汰策略。

### 12.3.2 八种内存淘汰策略

| 策略 | 淘汰范围 | 算法 | 说明 |
|------|---------|------|------|
| `noeviction`（默认） | — | — | 不淘汰，内存满后拒绝所有写命令并返回 OOM 错误 |
| `allkeys-lru` | 所有 Key | 近似 LRU | 淘汰最近最少使用的 Key（通用缓存推荐） |
| `allkeys-lfu` | 所有 Key | 近似 LFU | 淘汰访问频率最低的 Key（Redis 4.0+，热点保留推荐） |
| `allkeys-random` | 所有 Key | 随机 | 随机淘汰任意 Key |
| `volatile-lru` | 仅设了过期时间的 Key | 近似 LRU | 在带 TTL 的 Key 中淘汰最近最少使用的 |
| `volatile-lfu` | 仅设了过期时间的 Key | 近似 LFU | 在带 TTL 的 Key 中淘汰访问频率最低的 |
| `volatile-random` | 仅设了过期时间的 Key | 随机 | 在带 TTL 的 Key 中随机淘汰 |
| `volatile-ttl` | 仅设了过期时间的 Key | TTL | 在带 TTL 的 Key 中淘汰最快过期的 |

### 12.3.3 近似 LRU vs 近似 LFU

- **LRU（Least Recently Used）**：按最近访问时间淘汰。缺陷是偶发批量扫描冷数据可能把真正热点冲出缓存。
- **LFU（Least Frequently Used）**：结合访问频率计数与时间衰减因子（`lfu-decay-time`），更精准保留高频热点。
- **采样近似实现**：为避免维护全局双向链表带来的巨大内存开销，Redis 采用随机采样（默认 `maxmemory-samples 5`）并维护小型淘汰候选池的近似实现，采样数调到 10 时已非常接近精确 LRU。

---

## 12.4 Redis 单线程模型与多线程演进

### 12.4.1 为什么单线程命令执行还这么快？

```text
1. 纯内存读写：无磁盘随机 I/O 瓶颈，纳秒级内存访问
2. I/O 多路复用：基于 Linux epoll（macOS kqueue）事件驱动，单线程高效监听数万并发连接
3. 无锁与零切换：核心命令执行单线程，彻底避免多线程上下文切换与锁竞争开销
4. 极致优化的数据结构：SDS、listpack、跳表、紧凑哈希表等
```

### 12.4.2 多线程演进真相

- **持久化始终是多进程**：无论是 RDB 的 `BGSAVE` 还是 AOF 重写的 **`BGREWRITEAOF`**，**始终通过 `fork()` 子进程完成**，并非后台线程！
- **Redis 4.0（后台异步线程 BIO）**：引入后台线程专门卸载容易阻塞主线程的耗时操作——如 **Lazy Free（`UNLINK`、`FLUSHDB ASYNC`、`FLUSHALL ASYNC` 异步释放大 Key 内存）**、异步关闭文件（`close_file`）和异步 `aof_fsync`。
- **Redis 6.0+（多线程网络 I/O）**：针对高吞吐场景下 Socket 读写与协议解析成为瓶颈的问题，引入**多线程 I/O** 并行处理网络数据读写与解析，**但命令的实际执行依然严格保持单线程**（无需担心并发线程安全）。注意该特性**默认关闭**，需在 `redis.conf` 中显式配置开启：
  ```text
  io-threads 4              # 建议小于 CPU 核数且一般不超过 8
  io-threads-do-reads yes   # 同时开启读 I/O 多线程（默认仅写多线程）
  ```

---

## 12.5 主从复制、哨兵机制、Cluster 集群

### 12.5.1 主从复制

```text
全量复制（首次同步或断线过久）：
1. Slave 发送 PSYNC ? -1
2. Master 返回 +FULLRESYNC <replid> <offset>，执行 BGSAVE 生成 RDB 并发送给 Slave
3. Slave 清空旧数据并加载 RDB
4. Master 将 RDB 生成及传输期间缓冲在 replication buffer 中的写命令同步给 Slave

增量复制（短暂断线重连）：
1. Slave 携带主库复制 ID 与自身偏移量发送：PSYNC <replid> <offset>
2. Master 校验 replid 一致，且 offset 仍位于环形缓冲 repl_backlog_buffer 中
3. 校验通过返回 +CONTINUE，仅将缺失的增量命令发送给 Slave；否则回退为全量复制
```

### 12.5.2 哨兵（Sentinel）与选主规则

```text
Sentinel 集群（生产建议奇数个且至少 3 个节点）：
├── 监控（Monitoring）：周期性 PING 检测主从节点存活状态
├── 通知（Notification）：故障事件通知运维与客户端
└── 自动故障转移（Failover）：主节点下线后自动推举新主节点并重配其余从库

下线判定：
- 主观下线（SDOWN）：单个 Sentinel 超过 down-after-milliseconds 未收到有效响应
- 客观下线（ODOWN）：达到 quorum 数量的 Sentinel 均判定主节点下线，随后通过 Raft 选举 Leader 执行故障转移
```

**Sentinel 故障转移选主规则（按优先级逐层筛选剩余从节点）：**
1. **健康度过滤**：剔除已下线、以及与旧主节点断线时长超过 `down-after-milliseconds * 10` 的从节点；
2. **优先级（`replica-priority` / `slave-priority`）**：数值**最小**者胜出（配置为 `0` 表示永不参与选举）；
3. **复制偏移量（`offset`）**：优先级相同时，选择 **`offset` 最大**（同步数据最完整最新）的从节点；
4. **运行 ID（`runid`）**：偏移量也相同时，选择 **`runid` 字典序最小**的从节点。

### 12.5.3 Cluster 集群

```text
Redis Cluster（官方去中心化分片高可用方案）：
- 哈希槽分片：固定划分 16384 个槽位（Slot），每个主节点负责一部分槽
- 槽位定位：CRC16(key) % 16384（若含 Hash Tag {...} 则只对花括号内子串计算哈希）
- 节点通信：去中心化 Gossip 协议互换节点与槽位拓扑状态
```

**Cluster 高频核心机制：**
1. **`MOVED` vs `ASK` 重定向**：
   - **`MOVED`**：目标槽位已确定归属另一节点，客户端收到后**更新本地槽位路由缓存**并重定向到新节点；
   - **`ASK`**：槽位正处于**在线迁移进行中**，请求的 Key 已被迁走时源节点返回 `ASK`，客户端仅对**当前这一次请求**先向目标节点发送 `ASKING` 再发业务命令，**不更新本地路由缓存**。
2. **Hash Tag `{...}`**：当 Key 中包含 `{...}`（如 `order:{1001}:base` 与 `order:{1001}:items`），Redis 只对第一个 `{` 与其后第一个 `}` 之间的非空子串计算 `CRC16`，强制将关联 Key 路由到**同一个 Slot**，从而支持多 Key 的 `MGET`、事务和 Lua 脚本（注意防止过度集中导致单分片热点倾斜）。
3. **为什么固定设计为 16384（`2^14`）个槽而不是 65536？**
   - **心跳包带宽**：Gossip 心跳头需携带节点负责的槽位位图 `myslots`，16384 位仅占 **2KB**，而 65536 位需占 **8KB**，高频心跳下 8KB 带宽浪费严重；
   - **集群规模**：Redis Cluster 推荐最大节点数不超过 1000 个，16384 个槽足以精细均匀分配；
   - **位图压缩效率**：节点较少时，16384 位图压缩率更高。

---

## 12.6 分布式锁

### 12.6.1 基于 `SET NX EX` + Lua 原子释放

加锁必须用单条 `SET` 原子命令同时设置唯一标识（如 `UUID + threadId`，防止误删他人锁）与过期时间：

```bash
# 原子加锁（NX：仅不存在时设置；EX 30：30 秒自动过期防死锁）
SET lock:order:1001 "req-uuid-thread-1" NX EX 30
```

释放锁必须先校验 value 是否归属自己再删除，由于是“查 + 删”两步，必须封装在 **Lua 脚本**中保证原子性：

```lua
-- KEYS[1] 为锁的 key，ARGV[1] 为当前客户端持有的唯一 value
if redis.call("get", KEYS[1]) == ARGV[1] then
    return redis.call("del", KEYS[1])
else
    return 0
end
```

### 12.6.2 Redisson 分布式锁与看门狗（推荐）

> **致命坑点警示**：
> 1. **切勿传显式 `leaseTime`**：调用 `lock.lock(30, TimeUnit.SECONDS)` 会**直接禁用看门狗自动续期**！业务超时锁就会提前失效；**只有无参 `lock.lock()`（或 `tryLock(waitTime, -1, unit)`）才会启动看门狗**！
> 2. **加锁放 `try` 之外**：防止加锁失败或抛异常后进入 `finally` 误调 `unlock()`。
> 3. **安全解锁校验**：在 `finally` 中必须校验 `lock.isLocked() && lock.isHeldByCurrentThread()`，避免极端 GC/网络卡顿导致锁已超时失效后调用 `unlock()` 抛出 `IllegalMonitorStateException`。

```java
RLock lock = redisson.getLock("lock:order:1001");
// 必须使用无参 lock() 才会开启 Watchdog 看门狗（默认 30s，每 10s 自动续期至 30s）
// 注意：加锁操作放在 try 块之前！
lock.lock();
try {
    // 执行核心业务逻辑（支持同线程可重入，底层用 Hash 结构记录 threadId -> 重入次数）
    processOrder();
} finally {
    // 仅当锁仍处于锁定状态且归当前线程持有时才释放
    if (lock.isLocked() && lock.isHeldByCurrentThread()) {
        lock.unlock();
    }
}
```

### 12.6.3 RedLock 争议与生产选型

```text
RedLock 思想：向 N 个完全独立（无主从关系）的 Redis 实例（通常 5 个）依次加锁，
在多数节点（N/2 + 1）加锁成功且总耗时小于锁有效期时才算成功，试图解决主从异步复制宕机丢锁问题。

核心争议（Martin Kleppmann vs antirez）：
- 系统时钟跳跃/NTP 校时、长时间 GC STW 或网络延迟仍可能破坏 RedLock 互斥安全性；
- 运维 5 套独立 Redis 成本高、性能折损明显。

生产选型建议：
- 绝大多数互联网业务（可接受极低概率主从切换丢锁，配合业务幂等兜底）：
  直接采用 **Redisson + Redis 哨兵/Cluster 高可用集群** 即可；
- 金融资金等要求强一致、绝对不可重入双写的场景：
  应选用基于 Raft/ZAB 强一致共识的 **ZooKeeper / etcd** 或 **数据库唯一约束/乐观锁**，而非依赖 RedLock。
```

---

## 12.7 缓存穿透、击穿、雪崩

### 12.7.1 缓存穿透

```text
现象：查询大量数据库中根本不存在的数据，缓存与 DB 都查不到，每次请求直接穿透打爆数据库

解决方案：
1. 缓存空对象：DB 未查到也在缓存写入空占位值并设较短随机 TTL（防恶意随机 Key 撑爆内存）
2. 布隆过滤器（Bloom Filter）：前置拦截一定不存在的 Key
   - 特点：判定“不存在”一定不存在；判定“存在”有极小误判率；常规版本不支持删除（可用 Counting/Cuckoo Filter 或定期重建）
3. 入口参数合法性校验（如非法的负数 ID、非法格式直接拦截）
```

### 12.7.2 缓存击穿

```text
现象：某一个超高并发热点 Key 过期的瞬间，海量并发请求同时击穿缓存打向数据库

解决方案：
1. 互斥锁（Mutex）：仅允许一个线程拿分布式锁回源查库并回填缓存，其余线程短暂等待后重试读缓存
2. 逻辑过期 / 热点永不过期：不设物理 TTL，在 value 中记录逻辑过期时间戳；发现逻辑过期后先返回旧数据，异步单线程触发后台重建
```

### 12.7.3 缓存雪崩

```text
现象：大批 Key 在同一时刻集中失效，或整个 Redis 集群宕机，瞬时海量流量全部压垮数据库

解决方案：
1. 过期时间打散：在基础 TTL 上叠加随机抖动值（如 30min + random(0~5min)）
2. 多级缓存：L1 本地进程缓存（Caffeine）+ L2 分布式缓存（Redis）
3. 服务限流、熔断与降级（Sentinel / Resilience4j），守住数据库底线
4. Redis 高可用部署（哨兵 / Cluster + 持久化快速恢复）
```

| 问题 | 本质特征 | 核心解法 |
|------|---------|---------|
| **穿透** | 查根本不存在的数据 | 参数校验 + 布隆过滤器 + 缓存空值 |
| **击穿** | 单个热点 Key 瞬时过期 | 互斥锁回源 + 逻辑过期异步重建 |
| **雪崩** | 大量 Key 同时失效或集群宕机 | TTL 加随机值 + 多级缓存 + 熔断降级 + 高可用 |

---

## 12.8 延迟队列与 Stream

> **概念澄清**：Redis 5.0 引入的 **Stream 是高性能持久化消息队列，但它本身并不原生支持延迟投递**！实现延迟队列应使用 **ZSet + Lua 原子弹出** 或 **Redisson `RDelayedQueue`**。

### 12.8.1 延迟队列实现

**方案 1：ZSet + Lua 原子弹出（避免多消费者重复消费）**

将任务到期时间戳作为 `score` 存入 ZSet。注意：**绝不能在客户端分两步先 `ZRANGEBYSCORE` 再 `ZREM`**（多消费者并发轮询会读到同一批到期任务导致重复消费），必须用 Lua 脚本合并为原子弹出操作：

```bash
# 生产端：投递 30 分钟后过期的订单关单任务（score 为到期毫秒时间戳）
ZADD delay:order:close 1735689600000 "order:10086"
```

```lua
-- 消费端原子弹出到期任务（KEYS[1]=队列名, ARGV[1]=当前时间戳, ARGV[2]=单批最大拉取数）
local items = redis.call("ZRANGEBYSCORE", KEYS[1], 0, ARGV[1], "LIMIT", 0, ARGV[2])
if #items > 0 then
    redis.call("ZREM", KEYS[1], unpack(items))
end
return items
```

**方案 2：Redisson `RDelayedQueue`（生产开箱即用）**

Redisson 在底层封装了 `ZSet`（存放未到期任务）+ `List`（存放已到期就绪队列）+ `Pub/Sub`（按最近到期时间精准唤醒搬运，避免高频无效空轮询）：

```java
RBlockingQueue<String> destQueue = redisson.getBlockingQueue("order:close:ready");
RDelayedQueue<String> delayedQueue = redisson.getDelayedQueue(destQueue);

// 投递延迟 30 分钟的任务
delayedQueue.offer("order:10086", 30, TimeUnit.MINUTES);

// 消费者从目标阻塞队列中拉取已到期任务
String orderId = destQueue.take();
```

### 12.8.2 Stream 消息队列（Redis 5.0+）

Stream 是 Redis 原生的持久化日志型消息队列，支持消息 ID 自增、持久化、多消费者组（Consumer Group）、ACK 确认及死信 Pending 列表恢复（适合中小规模轻量级 MQ 场景，复杂高吞吐仍用 Kafka/RocketMQ）：

```bash
# 1. 生产消息（* 表示由 Redis 自动生成递增时间戳-序号 ID）
XADD mystream * orderId 10086 amount 99.5

# 2. 独立消费：阻塞读取从此刻之后的新消息（注意必须用 $，写 0 会一直从头读历史消息！）
XREAD COUNT 10 BLOCK 5000 STREAMS mystream $

# 3. 创建消费者组（加上 MKSTREAM：若 mystream 尚不存在则自动创建空 Stream，避免报错）
XGROUP CREATE mystream mygroup 0 MKSTREAM

# 4. 消费者组拉取未分配的新消息（> 表示仅读取尚未投递给组内任何消费者的消息）
XREADGROUP GROUP mygroup consumer1 COUNT 1 BLOCK 5000 STREAMS mystream >

# 5. 业务处理完成后显式确认 ACK（从 Pending List 中移除；崩溃未 ACK 的消息可通过 XPENDING / XAUTOCLAIM 认领重放）
XACK mystream mygroup 1735689600000-0
```

---

## 12.9 Lua 脚本与事务

### 12.9.1 Redis 事务与 `WATCH` 乐观锁

Redis 事务通过 `MULTI` / `EXEC` 将多条命令打包入队按顺序一次性执行（执行期间不被其他客户端命令穿插），但**严格区分两类错误处理**：
1. **入队期语法错误**（如命令名拼错、参数个数不对，入队时即返回报错）：执行 `EXEC` 时，**整个事务队列中的所有命令全部取消，一条都不执行**；
2. **执行期运行时错误**（如对 String 值执行 `LPUSH` 或对非数字执行 `INCR`）：**不支持回滚**，仅出错的那条命令返回报错，事务中其余合法命令依然全部正常执行。

**配合 `WATCH` 实现 CAS 乐观锁：**

```bash
# 1. 监视目标 Key（必须在 MULTI 之前调用）
WATCH stock:item:1001

# 2. 开启事务并入队命令
MULTI
DECR stock:item:1001
INCR sales:item:1001

# 3. 提交执行：若 WATCH 之后至 EXEC 之前 stock:item:1001 被其他客户端修改，
#    EXEC 直接返回 nil 放弃整个事务，由业务层捕获重试
EXEC

# 辅助命令：
# DISCARD  — 放弃当前未提交事务，清空命令队列并自动取消所有 WATCH
# UNWATCH  — 手动取消对所有 Key 的监视
```

### 12.9.2 Lua 脚本与 Redis 7.0 Functions

Lua 脚本在 Redis 单线程中作为一个整体无打断执行（满足执行隔离性），还能把多次网络往返合并为一次，非常适合实现分布式锁释放、原子扣减库存、滑动窗口限流等复合逻辑。

> **重要提醒：Lua 脚本同样不支持失败回滚！** 如果脚本执行到一半抛出运行时错误，报错之前已经成功执行的 Redis 写命令**不会回滚**，因此编写 Lua 脚本时应将前置条件校验全部放在写命令之前。

```bash
# 1. 直接执行（每次发送完整脚本文本，仅适合调试）
EVAL "redis.call('set', KEYS[1], ARGV[1]); return redis.call('expire', KEYS[1], ARGV[2])" 1 mykey myvalue 30

# 2. 生产推荐：SCRIPT LOAD 缓存脚本获取 SHA1，后续使用 EVALSHA 复用，大幅节省网络带宽
SCRIPT LOAD "return redis.call('set', KEYS[1], ARGV[1], 'EX', ARGV[2])"
# 返回例如 "e3b0c44298fc1c149afbf4c8996fb92427ae41e4"
EVALSHA e3b0c44298fc1c149afbf4c8996fb92427ae41e4 1 mykey myvalue 30
```

**Redis 7.0 Functions（服务端脚本一等公民）：**
- 传统 `EVAL`/`EVALSHA` 脚本仅临时缓存在内存中，不持久化、不随主从复制（靠脚本源码或效果复制），集群重启后需客户端重新加载。
- **Redis 7.0 新增 Functions**，以库（Library）为单位通过 `FUNCTION LOAD` 注册脚本函数，**自动持久化到 RDB/AOF 并随主从复制同步**，客户端直接通过 `FCALL <func_name> <numkeys> ...` 像调用原生命令一样调用。

---

## 面试精选

### 1. Redis 有哪些数据类型？底层数据结构是什么？

五种核心类型：String（`int`/`embstr` ≤ 44B / `raw`，基于 Redis 3.2+ 分级 SDS）、Hash（Redis 7.0+ **`listpack`** / `hashtable`）、List（`quicklist`，由双向链表 + `listpack` 节点构成）、Set（`intset` / Redis 7.2+ `listpack` / `hashtable`）、ZSet（Redis 7.0+ **`listpack`** / `skiplist` + `hashtable`）。Redis 7.0 全面用 `listpack` 取代 `ziplist`，彻底消除了 `ziplist` 的连锁更新（Cascade Update）隐患。

### 2. Redis 为什么用跳表不用红黑树实现 ZSet？

Redis 核心命令执行是单线程的，选跳表并非为了多线程锁粒度，真实原因是：1）实现简洁、代码易维护，无需复杂旋转变色；2）范围查询极其高效，定位起点后直接沿**最底层双向链表**顺序遍历即可；3）内存更省且可调，在 `p = 0.25` 下平均每个节点仅约 `1.33` 个前向指针；4）节点前向指针维护 `span` 跨度，O(log N) 即可高效支持 `ZRANK` 按排名定位。

### 3. RDB 和 AOF 的区别？怎么选？

RDB 是全量二进制快照，文件小、恢复极快，但可能丢最后一次快照后的数据；AOF 按写命令追加日志，`everysec` 策略最多丢 1 秒数据，但纯 AOF 体积大恢复慢。生产推荐开启**混合持久化**（Redis 4.0+，重写时前半段 RDB + 后半段增量 AOF），Redis 7.0+ 还引入了 **Multi-Part AOF**（`base`/`incr`/`manifest`）进一步降低重写内存与 I/O 开销。

### 4. Redis 的持久化流程是怎样的？

RDB：`BGSAVE` 通过 `fork()` 子进程，依托 OS 的 COW（写时复制）异步生成快照；AOF：写命令先入 AOF 缓冲，按策略（`always`/`everysec`/`no`）刷盘，AOF 重写同样通过 `fork()` 子进程完成（Redis 7.0 Multi-Part AOF 在重写期间直接将新命令写入新的 `incr` 文件，配合 `manifest` 清单原子切换）。

### 5. 缓存穿透、击穿、雪崩的区别和解决方案？

穿透：查不存在的数据打爆 DB，靠参数校验 + 布隆过滤器 + 缓存空值；击穿：单个热点 Key 过期瞬间击垮 DB，靠互斥锁回源或逻辑过期异步重建；雪崩：大量 Key 同时失效或集群宕机，靠 TTL 叠加随机抖动 + 多级缓存（Caffeine + Redis）+ 熔断降级 + 集群高可用。

### 6. Redis 分布式锁怎么实现？使用 Redisson 有哪些注意事项？

基础版用 `SET key uniqueValue NX EX 30` 原子加锁，Lua 脚本校验 value 再删除保证原子释放。生产推荐 **Redisson**：务必调用**无参 `lock.lock()`**（传 `leaseTime` 会禁用看门狗自动续期！）并放在 `try` 块之外，`finally` 中先判断 `lock.isLocked() && lock.isHeldByCurrentThread()` 再 `unlock()`。主从架构在主节点宕机未同步时有极低概率丢锁，强一致场景可改用 ZK/etcd 或数据库乐观锁。

### 7. Redis 单线程为什么还这么快？多线程演进了什么？

快的原因：纯内存操作、epoll I/O 多路复用、无锁无上下文切换、高效紧凑数据结构。多线程演进：持久化（RDB/AOF 重写）始终是 `fork` 子进程；Redis 4.0 引入后台线程负责 `UNLINK`/Lazy Free 异步释放大 Key 与异步 `fsync`；Redis 6.0 引入多线程网络 I/O（**默认关闭**，需配 `io-threads` 开启），但命令执行本身始终保持单线程。

### 8. Redis Cluster 的原理？为什么是 16384 个槽？

Cluster 去中心化划分 16384 个哈希槽，通过 `CRC16(key) % 16384`（支持 `{...}` Hash Tag 强制同槽）路由，节点间以 Gossip 协议交换拓扑。请求落错节点返回 `MOVED`（更新本地缓存），槽位迁移中返回 `ASK`（单次发 `ASKING` 重定向不更新缓存）。选 16384 而非 65536 是为了把 Gossip 心跳槽位图控制在 2KB（而非 8KB）、适配千节点以内集群规模并提升位图压缩率。

### 9. Redis 事务和 Lua 脚本能回滚吗？和 Memcached 有什么区别？

Redis 事务在**入队期语法错误**时会整体取消执行，但**执行期运行时错误不支持回滚**（可用 `WATCH` 实现 CAS 乐观锁）；**Lua 脚本同样不支持中途报错回滚**（仅保证执行隔离性与原子性，生产应用 `EVALSHA` 或 Redis 7.0 Functions）。与 Memcached 相比，Redis 支持丰富数据结构、RDB/AOF 持久化、原生集群/哨兵、Pub/Sub、Stream 及 Lua 脚本，而 Memcached 仅支持纯内存 KV 与多线程模型。

---

**系列导航**：📖 返回总纲：{% post_link 'Java开发工程师学习进阶大纲' 'Java 进阶学习大纲' %} ｜ ⬅️ 上一篇：{% post_link '第十一章：MySQL数据库' %} ｜ ➡️ 下一篇：{% post_link '第十三章：SpringFramework' %}
