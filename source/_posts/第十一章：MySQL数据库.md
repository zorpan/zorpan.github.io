---
title: MySQL 数据库深度解析：索引、事务与锁机制
date: 2026-06-16 10:00:00
tags:
  - MySQL
  - 索引
  - 事务
  - 面试
categories:
  - Java 进阶之路
---

> 本文是「Java 进阶之路」系列的一部分，聚焦实战与面试。

<!-- more -->

## 11.1 SQL 语法进阶与执行顺序

### 11.1.1 SQL 逻辑执行顺序

```sql
SELECT DISTINCT column1, AGG_FUNC(column2)
FROM table1
    LEFT JOIN table2 ON table1.id = table2.id
    JOIN table3 ON table2.id = table3.id
WHERE condition
GROUP BY column1
HAVING group_condition
ORDER BY column1 ASC
LIMIT n OFFSET m;
```

**逻辑执行顺序：**

```text
FROM ─→ ON（筛选连接条件）─→ JOIN（按连接类型补充外部行，如 LEFT JOIN 补 NULL）
  ─→ WHERE ─→ GROUP BY ─→ 聚合函数 ─→ HAVING ─→ SELECT ─→ DISTINCT ─→ ORDER BY ─→ LIMIT
```

> **注意**：上述为 SQL 标准定义的**逻辑求值顺序**（用来判断如 `ON` 与 `WHERE` 在 `LEFT JOIN` 中的过滤差异、为何 `WHERE` 不能引用 `SELECT` 别名）；实际物理执行时，MySQL 查询优化器会基于代价模型进行谓词下推、连接顺序重排等等价改写。

### 11.1.2 常用进阶语法

```sql
-- 窗口函数（MySQL 8.0+）
SELECT
    name,
    score,
    RANK() OVER (ORDER BY score DESC) AS ranking,
    ROW_NUMBER() OVER (PARTITION BY class_id ORDER BY score DESC) AS class_rank,
    LAG(score, 1) OVER (ORDER BY id) AS prev_score
FROM student;

-- CTE 公共表表达式（MySQL 8.0+）
WITH dept_salary AS (
    SELECT dept_id, AVG(salary) AS avg_salary
    FROM employee GROUP BY dept_id
)
SELECT e.name, e.salary, d.avg_salary
FROM employee e JOIN dept_salary d ON e.dept_id = d.dept_id
WHERE e.salary > d.avg_salary;

-- 子查询优化：EXISTS vs IN
-- MySQL 5.6+/8.0 优化器对 IN 子查询引入了 Semi-Join（半连接）优化
-- （如 Materialization 物化、FirstMatch、LooseScan、Duplicate Weedout 等策略），
-- 会自动基于代价改写为半连接并选小表作驱动表，不再像早期版本那样机械全表扫；
-- 实际优劣以 EXPLAIN 为准（注意 NOT IN 遇 NULL 有空结果陷阱，建议用 NOT EXISTS）。
SELECT * FROM orders o
WHERE EXISTS (SELECT 1 FROM customers c WHERE c.id = o.customer_id AND c.vip = 1);
```

---

## 11.2 索引原理

### 11.2.1 B+ 树结构与容量推导

```text
                       [ 10  |  20  |  30 ]              ← 非叶子节点（只存 key + 页指针）
                      ╱     ╱      ╲       ╲
                     ╱     ╱        ╲       ╲
           [1,3,5,7] ⇄ [10,12,15,18] ⇄ [20,25,28] ⇄ [30,35,40]  ← 叶子节点（存 key + 完整行或主键）
           ◄──────────────────── 双向链表连接 ────────────────────►
```

**3 层 B+ 树为何能支撑约 2000 万行数据？**
- InnoDB 默认数据页（Page）大小为 **`16KB`（16384 字节）**；
- **非叶子节点**：假设主键为 `BIGINT`（8 字节）+ InnoDB 页指针（6 字节）= 14 字节，单页约可存放 `16384 / 14 ≈ 1170` 个分支指针；
- **叶子节点**：假设每行完整记录约 `1KB`，单页可存放约 `16` 行数据；
- **总容量推导**：根节点（第 1 层）指向 `1170` 个中间索引页（第 2 层），中间层指向 `1170 × 1170` 个叶子数据页（第 3 层），总行数 ≈ `1170 × 1170 × 16 ≈ 2190 万行`（约 2000 万行），任意主键查找最多仅需 **2~3 次磁盘 I/O**（根节点常驻 Buffer Pool 时通常仅 1~2 次）。

**为什么用 B+ 树而不是红黑树、B 树、Hash？**

| 数据结构 | 特点与对比 |
|---------|-----------|
| 二叉树 / 红黑树 | 节点最多 2 个分支，千万级数据树高达 20+ 层，磁盘 I/O 次数过多 |
| B 树 | 非叶子节点同时存储数据行，单页能容纳的 key 数量骤减，树更高、I/O 更多 |
| Hash | 等值查询 O(1)，但不支持范围查询（`>`/`<`/`BETWEEN`）、排序与最左前缀匹配 |
| B+ 树 | 非叶子节点只存 key + 指针，扇出极大、树极矮（3~4 层）；所有查询稳定落到叶子层；叶子节点由**双向链表**连接，极度适合范围查询与排序 |

### 11.2.2 聚簇索引 vs 非聚簇索引

```text
聚簇索引（Clustered Index）：
- 叶子节点直接存储完整行数据，一张 InnoDB 表有且仅有一个聚簇索引
- 选取规则：
  1. 优先使用显式定义的主键（PRIMARY KEY）；
  2. 若无主键，选择第一个“所有列均定义为 NOT NULL 的唯一索引（UNIQUE NOT NULL）”；
  3. 若两者都没有，InnoDB 自动生成隐藏的 6 字节自增列 DB_ROW_ID 作为聚簇索引。

非聚簇索引（二级索引 / Secondary Index）：
- 叶子节点只存储索引列值 + 对应的主键值（不存完整行）
- 通过二级索引查询非索引列时需要“回表”：先查二级索引拿到主键，再回聚簇索引查完整行。
```

### 11.2.3 联合索引与最左前缀原则

```sql
-- 联合索引 (a, b, c)：先按 a 排序，a 相同按 b 排序，b 相同按 c 排序

-- 1. 完整命中索引
WHERE a = 1
WHERE a = 1 AND b = 2
WHERE a = 1 AND b = 2 AND c = 3
WHERE a = 1 ORDER BY b              -- 利用 a 等值后 b 天然有序，避免 filesort

-- 2. 部分命中索引
WHERE a = 1 AND c = 3               -- 仅 a 命中索引定位（跳过 b，c 无法用于树查找，但可走 ICP 过滤）
WHERE a = 1 AND b > 2 AND c = 3     -- a 和 b 命中索引范围查找；范围条件后的列 c 无法用于索引定位，
                                    -- 但 MySQL 5.6+ 中 c = 3 仍可在索引层通过索引下推（ICP）过滤减少回表

-- 3. 无法命中索引（违背最左前缀，跳过了首列 a）
WHERE b = 2
WHERE b = 2 AND c = 3
```

### 11.2.4 Hash 索引与自适应哈希索引（AHI）

- **显式 Hash 索引**：MySQL 中仅 `Memory` 等少数存储引擎支持用户手动创建 Hash 索引；等值查询时间复杂度接近 O(1)，但不支持范围查询、排序、最左前缀匹配，哈希冲突严重时性能会退化。
- **InnoDB 自适应哈希索引（AHI，Adaptive Hash Index）**：InnoDB 不支持手动创建 Hash 索引，但当监控到 Buffer Pool 中某些二级索引页被高频等值访问时，会在内存中自动为这些热点页建立哈希索引，将 B+ 树 O(log N) 查找加速为 O(1)（可通过 `innodb_adaptive_hash_index` 开关控制）。

### 11.2.5 全文索引（FULLTEXT 与中文 ngram）

- 基于**倒排索引（Inverted Index）**实现，专门解决大文本关键词模糊检索（替代无法走 B+ 树索引的 `LIKE '%keyword%'`）。
- MySQL 5.6+ 起 InnoDB 支持全文索引，但默认按空格分词不适配中文；**MySQL 5.7.6+ 内置了 `ngram` 全文解析器**支持中文按字长切片（默认 `ngram_token_size = 2`）：

```sql
-- 建表或追加中文全文索引
ALTER TABLE article ADD FULLTEXT INDEX ft_content (content) WITH PARSER ngram;

-- 自然语言模式 / 布尔模式检索
SELECT id, title FROM article
WHERE MATCH(content) AGAINST('分布式事务' IN BOOLEAN MODE);
```

> 生产选型提示：数据量在百万以内、简单关键词检索可用 MySQL `FULLTEXT + ngram`；高并发、复杂分词、权重打分或海量文档检索仍首选 **Elasticsearch**。

---

## 11.3 索引优化策略

### 11.3.1 覆盖索引

```sql
-- 覆盖索引：查询所需的所有列都包含在二级索引中，无需回表
-- 假设存在联合索引 (name, age)
SELECT name, age FROM user WHERE name = 'Tom';  -- 覆盖索引，EXPLAIN 的 Extra 显示 Using index
SELECT * FROM user WHERE name = 'Tom';          -- 需通过主键回表查其余列
```

### 11.3.2 索引下推（ICP，MySQL 5.6+）

```sql
-- 联合索引 (name, age)
SELECT * FROM user WHERE name LIKE '张%' AND age = 25;

-- 无 ICP：存储引擎先按 name LIKE '张%' 查出所有匹配主键并逐一回表，再由 Server 层过滤 age = 25
-- 有 ICP：存储引擎在遍历二级索引时直接利用索引中的 age 列过滤，只对满足条件的记录回表（Extra: Using index condition）
```

### 11.3.3 索引失效的常见场景

```sql
-- 1. 对索引列做函数或表达式运算
WHERE YEAR(create_time) = 2024                                    -- 失效
WHERE create_time >= '2024-01-01' AND create_time < '2025-01-01'  -- 命中（注意补齐上界保证语义等价！）

-- 2. 隐式类型转换（字符串列传数字会触发 CAST 转换）
WHERE phone = 13800138000          -- phone 为 VARCHAR，传入整型触发隐式转换导致索引失效
WHERE phone = '13800138000'        -- 命中

-- 3. LIKE 以通配符 % 开头
WHERE name LIKE '%Tom'             -- 失效
WHERE name LIKE 'Tom%'             -- 命中

-- 4. OR 连接未建索引的列
WHERE name = 'Tom' OR age = 25     -- 若 age 无索引，整个查询退化为全表扫描
-- 解决：给 age 建索引，或改写为 UNION ALL

-- 5. != / <> / NOT IN / IS NOT NULL
-- 是否走索引取决于优化器估算的回表成本（区分度极高时仍可能走索引，过滤度低则走全表扫描）
```

---

## 11.4 EXPLAIN 执行计划分析

```sql
EXPLAIN SELECT * FROM user WHERE name = 'Tom';
```

**核心输出字段详解：**

| 字段 | 说明 | 调优关注重点 |
|------|------|-------------|
| `id` | SELECT 查询序列号 | `id` 相同从上往下执行；`id` 不同则值越大越先执行 |
| `select_type` | 查询类型 | `SIMPLE`（简单查询）、`PRIMARY`（最外层）、`SUBQUERY`、`DERIVED`（派生表）、`UNION` |
| `type` | 访问类型（性能由好到坏） | `system > const > eq_ref > ref > range > index > ALL`（线上核心 SQL 至少达到 `range`/`ref`） |
| `possible_keys` | 优化器认为可能用到的候选索引 | 备选索引集合，不代表最终选用 |
| `key` | 实际选用的索引 | `NULL` 表示未走索引 |
| **`key_len`** | **实际使用到的索引字节长度（极关键！）** | **用于精确判断联合索引具体用到了前几列**（如 `utf8mb4` 下 `VARCHAR(10)` 占 `10×4 + 2(变长长度) + 1(可NULL)` = 43 字节，`INT NOT NULL` 占 4 字节） |
| `ref` | 与索引列等值比较的列或常量 | 如 `const`、`db.table.col` |
| `rows` | 优化器基于统计信息预估扫描行数 | 越小越好 |
| `filtered` | 经表条件过滤后剩余行数的百分比预估 | 与 `rows` 乘积决定下一张关联表的驱动行数 |
| `Extra` | 额外执行信息 | 好信号：`Using index`（覆盖索引）、`Using index condition`（ICP）；坏信号：`Using filesort`（文件排序）、`Using temporary`（临时表） |

**`type` 常见取值详解：**
- `system`：表仅有一行数据（系统表，是 `const` 的特例）
- `const`：通过主键或唯一索引等值匹配，最多返回 1 行（常量级别）
- `eq_ref`：关联查询中被驱动表通过主键或唯一非空索引等值匹配，每次最多命中 1 行
- `ref`：非唯一索引等值查询（或联合索引最左前缀等值）
- `range`：索引范围扫描（`BETWEEN`、`>`、`<`、`IN`）
- `index`：全索引树扫描（遍历整棵二级索引树，虽不用回表但仍较慢）
- `ALL`：全表扫描（遍历聚簇索引所有叶子页，最差）

> **面试考点：怎么系统化优化慢 SQL？**
> 1）`EXPLAIN`（及 MySQL 8.0 `EXPLAIN ANALYZE` 查真实耗时）看 `type`、`key`、`key_len`、`rows`、`Extra`；2）消除 `type=ALL` 和不必要的 `Using filesort`/`Using temporary`；3）设计联合索引、覆盖索引避免回表；4）杜绝 `SELECT *`、索引列函数运算与隐式转换；5）大分页改写为延迟关联或游标分页；6）单表超千万考虑归档或分库分表。

---

## 11.5 事务与隔离级别

### 11.5.1 ACID

| 特性 | 说明 | InnoDB 核心实现 |
|------|------|----------------|
| 原子性（Atomicity） | 事务内操作要么全成功，要么全回滚 | **Undo Log** |
| 一致性（Consistency） | 事务前后数据满足业务与完整性约束 | 由 A、I、D 与业务约束共同保障 |
| 隔离性（Isolation） | 并发事务彼此隔离、互不干扰 | **锁机制 + MVCC** |
| 持久性（Durability） | 事务一旦提交，修改永久持久化不丢失 | **Redo Log（WAL）** |

### 11.5.2 四种隔离级别

| 隔离级别 | 脏读 | 不可重复读 | 幻读 | InnoDB 实现方式 |
|---------|------|-----------|------|----------------|
| READ UNCOMMITTED | ✅ | ✅ | ✅ | 不加读锁，直接读最新未提交数据 |
| READ COMMITTED (RC) | ❌ | ✅ | ✅ | MVCC（每次快照读 `SELECT` 创建新 ReadView） |
| **REPEATABLE READ (RR，默认)** | ❌ | ❌ | ✅* | **MVCC（事务第一次快照读 `SELECT` 时创建 ReadView）** + Next-Key Lock |
| SERIALIZABLE | ❌ | ❌ | ❌ | 所有普通 `SELECT` 隐式转共享锁，串行化执行 |

- **脏读**：读到其他事务尚未提交的数据
- **不可重复读**：同一事务内两次读取同一行内容不同（被其他已提交事务 `UPDATE`）
- **幻读**：同一事务内两次按相同条件查询结果集行数不同（被其他已提交事务 `INSERT`/`DELETE`）

> **深度考点：MySQL RR 隔离级别彻底解决幻读了吗？**
> RR 下，**纯快照读**靠复用同一 ReadView 避免看到新插入行，**纯当前读**（`SELECT ... FOR UPDATE` / `UPDATE` / `DELETE`）靠 Next-Key Lock 锁住间隙阻止其他事务插入。
> 但**“快照读 + 当前读混用”仍会出现幻读**：
> 1. 事务 A 先执行快照读 `SELECT * FROM t WHERE id > 5;`（此时生成 ReadView，查出 1 条）；
> 2. 事务 B 插入 `id = 8` 的新行并提交；
> 3. 事务 A 执行当前读 `UPDATE t SET name = 'x' WHERE id = 8;`（当前读看到最新提交行并修改成功，将该行的 `DB_TRX_ID` 改写为事务 A 自己的事务 ID！）；
> 4. 事务 A 再次执行快照读 `SELECT * FROM t WHERE id > 5;`，因为 `id = 8` 的 `DB_TRX_ID == creator_trx_id` 可见，结果变成 2 条——**发生幻读**！
> **规避方式**：要求严防幻读的业务事务，开头直接使用当前读（`SELECT ... FOR UPDATE`）提前加锁，不要混用快照读与当前读。

### 11.5.3 MVCC（多版本并发控制）

```text
InnoDB 每行记录包含三个隐藏列：
- DB_TRX_ID（6 字节）：最近一次插入或修改该行的事务 ID
- DB_ROLL_PTR（7 字节）：回滚指针，指向 Undo Log 中该行的上一个历史版本（形成版本链）
- DB_ROW_ID（6 字节）：隐藏自增行 ID（仅在表无主键且无 UNIQUE NOT NULL 索引时自动生成）

ReadView（一致性读视图）核心字段：
- m_ids：创建 ReadView 时刻系统中所有活跃（未提交）的事务 ID 集合
- min_trx_id：m_ids 中的最小事务 ID
- max_trx_id：系统下一个即将分配的事务 ID（并非 m_ids 最大值）
- creator_trx_id：创建该 ReadView 的当前事务 ID

版本链可见性判断规则（沿版本链从新到旧逐一检查）：
1. trx_id == creator_trx_id          → 可见（本事务自己修改的）
2. trx_id < min_trx_id               → 可见（在 ReadView 创建前已提交）
3. trx_id >= max_trx_id              → 不可见（在 ReadView 创建后才开启）
4. min_trx_id <= trx_id < max_trx_id ：
   - 在 m_ids 中   → 不可见（ReadView 创建时仍未提交）
   - 不在 m_ids 中 → 可见（ReadView 创建时已提交）

RC 级别：每次快照读 SELECT 都生成新的 ReadView
RR 级别：只在事务第一次快照读 SELECT 时生成 ReadView 并复用至事务结束
        （若使用 START TRANSACTION WITH CONSISTENT SNAPSHOT 则立即生成）
```

---

## 11.6 InnoDB 存储引擎架构

### 11.6.1 Buffer Pool 与改进 LRU 算法

```text
Buffer Pool（默认 128MB，独立 DB 服务器建议设为物理内存的 60%~80%）
├── 数据页（Data Page）：缓存表行数据
├── 索引页（Index Page）：缓存 B+ 树索引页
├── 自适应哈希索引（AHI）：为热点页自动构建哈希加速
├── Change Buffer：缓存非唯一二级索引的变更，减少随机磁盘 I/O
└── 锁信息 / Undo 页缓存等
```

**改进的 LRU 链表（young / old 分代防污染）：**
- 传统 LRU 在遇到全表扫描或线性预读时，会把大量只读一次的冷数据页涌入头部，将真正高频访问的热点页挤出内存；
- InnoDB 将 LRU 链表划分为 **young 区（热数据，默认占 5/8 ≈ 63%）** 与 **old 区（冷数据，默认占 3/8 ≈ 37%，由 `innodb_old_blocks_pct` 控制）**；
- 新从磁盘加载的页先插入 **old 区头部**，只有当该页在 old 区停留时间超过 **`innodb_old_blocks_time`**（默认 `1000ms`）后再次被访问，才会晋升到 young 区头部，彻底防止全表扫描污染热点缓存池。

**刷脏页触发时机：** Redo Log 即将写满、Buffer Pool 空间不足需淘汰脏页、后台 Master/Page Cleaner 线程空闲定期刷新、MySQL 正常关闭。

### 11.6.2 Doublewrite Buffer（双写缓冲）

- **解决什么问题？** 解决**部分写失效（Partial Page Write）**。InnoDB 一个数据页为 `16KB`，而 OS/磁盘底层写块常为 `4KB`；如果脏页刷盘只写了 8KB 机器突然掉电，磁盘上该数据页本身已发生撕裂损坏，此时仅记录页内偏移增量的 Redo Log 无法直接修复损坏的原始页。
- **工作机制**：脏页刷盘前，先顺序写入磁盘上的 Doublewrite Buffer（独立连续空间，MySQL 8.0.20+ 拆为独立文件 `#ib_16384_0.dblwr` 等），写成功后再写入实际表空间 `.ibd` 文件。崩溃恢复时若校验到某数据页损坏，先从 Doublewrite 拷贝完好副本还原，再重放 Redo Log。

### 11.6.3 Redo Log（重做日志）

```text
保证事务持久性，采用 WAL（Write-Ahead Logging）思想：
1. 事务修改 Buffer Pool 内存页的同时，将物理页修改记录写入 Redo Log Buffer
2. 事务提交时按策略将 Redo Log 顺序刷盘（顺序 I/O 远快于随机数据页刷盘）
3. 内存脏页由后台线程异步刷回磁盘；即使宕机，重启后也可通过 Redo Log 前滚恢复
```

- **文件演进**：
  - **MySQL 8.0.30 之前**：数据目录下固定数量的循环文件 `ib_logfile0`、`ib_logfile1`（由 `innodb_log_file_size` 与 `innodb_log_files_in_group` 配置，修改需重启）；
  - **MySQL 8.0.30+**：改为数据目录子目录 **`#innodb_redo/` 下的 32 个文件 `#ib_redo0` ~ `#ib_redo31`**，统一由动态参数 **`innodb_redo_log_capacity`**（默认 `100MB`）管理总容量，支持在线动态调整无需重启！

### 11.6.4 Undo Log（回滚日志）

```text
保证事务原子性与实现 MVCC：
1. 写入/修改/删除数据前，记录相反的逻辑操作日志到 Undo Log
2. 事务回滚（ROLLBACK）时利用 Undo Log 逆向还原数据
3. 为 MVCC 提供历史版本链（DB_ROLL_PTR 指向旧版本），由 Purge 线程在不再被任何 ReadView 引用后异步清理
```

### 11.6.5 Binlog、两阶段提交（2PC）与“双 1”参数

InnoDB 引擎层的 **Redo Log**（物理循环日志，崩溃恢复）与 MySQL Server 层的 **Binlog**（逻辑归档日志，用于主从复制与时间点恢复）必须保持严格一致，否则会出现主库恢复结果与从库不一致的严重故障。InnoDB 通过**内部 XA 两阶段提交（2PC）**保证两者原子一致：

```text
1. Prepare 阶段：InnoDB 将修改写入 Redo Log，标记状态为 PREPARE 并刷盘
2. 写 Binlog 阶段：Server 层将事务事件写入 Binlog 并刷盘
3. Commit 阶段：InnoDB 在 Redo Log 中写入 COMMIT 标记（无需强刷盘，因为 Binlog 已完整落盘）

崩溃恢复判定规则：
- 若 Redo Log 已 COMMIT → 直接提交；
- 若 Redo Log 处于 PREPARE 状态 → 用事务 XID 核对 Binlog 是否完整存在：
  - Binlog 完整存在 → 自动提交该事务（保证主从一致）；
  - Binlog 缺失或不完整 → 回滚该事务。
```

**生产高可靠“双 1”参数配置：**
- **`innodb_flush_log_at_trx_commit = 1`**：每次事务提交都强制将 Redo Log Buffer 写入并 `fsync` 刷盘（`0` 为每秒后台刷盘，`2` 为写 OS Page Cache 每秒刷盘，均有丢 1 秒数据风险）；
- **`sync_binlog = 1`**：每次事务提交都将 Binlog 同步 `fsync` 刷盘（`0` 由 OS 决定，`N` 为每累积 N 个事务组提交刷盘一次）。

---

## 11.7 锁机制

### 11.7.1 锁的分类

| 分类维度 | 类型 | 说明 |
|---------|------|------|
| 粒度 | 全局锁、表锁（含 MDL 元数据锁）、行级锁 | 粒度越小并发越高，管理开销越大 |
| 模式 | 共享锁（S）、排他锁（X） | S 与 S 兼容，X 与 S/X 均互斥 |
| 意向锁 | 意向共享锁（IS）、意向排他锁（IX） | 表级锁，由 InnoDB 自动维护，用于快速判断表内是否存在行锁 |

### 11.7.2 行锁类型与 Next-Key Lock 退化规则（RR 隔离级别）

```sql
-- 1. Record Lock（记录锁）：仅锁定索引上的单行记录本身
SELECT * FROM user WHERE id = 1 FOR UPDATE;

-- 2. Gap Lock（间隙锁）：锁定两条索引记录之间的开区间间隙（不含记录本身），防止插入导致幻读
-- 例：表中有 id = [1, 5, 10]，则间隙区间为 (-∞,1), (1,5), (5,10), (10,+∞)

-- 3. Next-Key Lock（临键锁）：Record Lock + Gap Lock，锁定记录本身及其前面的间隙（左开右闭区间）
-- 例：(1, 5], (5, 10]
```

**RR 隔离级别下，InnoDB 默认加 Next-Key Lock，精准退化规则如下：**

| 查询索引类型 | 匹配结果 | 实际加锁范围 |
|-------------|---------|-------------|
| **唯一索引（含主键）等值查询** | **命中记录** | 退化为 **Record Lock**（只锁该行本身，不锁间隙） |
| **唯一索引（含主键）等值查询** | **未命中记录** | 向右扫描至首个不满足条件的记录，该记录上退化为 **Gap Lock**（仅锁其前方间隙） |
| **非唯一索引等值查询** | **命中记录** | 命中的每条记录加 **Next-Key Lock**；且继续向右扫描至**首个不满足条件的记录，该记录上退化为 Gap Lock**（锁住命中的值两侧全部间隙，防止插入相同索引值） |
| **非唯一索引等值查询** | **未命中记录** | 向右扫描至首个不满足条件的记录，该记录上退化为 **Gap Lock** |
| **范围查询（`>`/`<`/`>=`/`<=`）** | 命中/未命中 | 原则上按扫描到的索引区间加 **Next-Key Lock**（向右访问至首个不满足条件的值停止） |

### 11.7.3 死锁

```sql
-- 事务 A
BEGIN;
UPDATE account SET balance = balance - 100 WHERE id = 1;  -- 锁住 id=1
UPDATE account SET balance = balance + 100 WHERE id = 2;  -- 等待 id=2

-- 事务 B
BEGIN;
UPDATE account SET balance = balance - 100 WHERE id = 2;  -- 锁住 id=2
UPDATE account SET balance = balance + 100 WHERE id = 1;  -- 等待 id=1 → 死锁
```

**InnoDB 死锁检测与处理：**
- **主动检测**：维护锁等待图（wait-for graph），一旦出现环路立即判定死锁（可通过 `innodb_deadlock_detect` 开关控制，超高并发热点行更新可评估关闭并依赖超时）
- **被动超时**：`innodb_lock_wait_timeout`（默认 50 秒）等待超时释放
- **回滚策略**：检测到死锁后，InnoDB 依据事务权重 **`trx_weight`**（核心比较事务**修改/插入/删除的行数及产生的 Undo Log 数量**）选择代价最小的事务进行回滚，而非单纯比较持有的行锁数量

---

## 11.8 分库分表策略

### 11.8.1 垂直拆分

```text
垂直分库：按业务领域拆分数据库（用户库、订单库、商品库），实现微服务自治与连接隔离
垂直分表：按字段冷热/长度将宽表拆为主表 + 扩展详情表，提升单页数据行密度与热点查询效率
```

### 11.8.2 水平拆分

```text
按分片键（Sharding Key）将数据行分散路由到多个库/表中（如 order_0 ~ order_15）：
- 哈希取模（user_id % 16）：数据分布均匀，但扩容需迁移大量数据（常配合 2 的幂次倍增扩容）
- 范围分片（按时间/ID 区间）：扩容极方便，但容易产生写入热点（最新分片压力集中）
- 一致性哈希 / 路由表：扩容迁移量小，架构略复杂
```

### 11.8.3 分库分表带来的典型挑战

- **分布式事务**：跨库写需借助 Seata（AT/TCC）或本地消息表/MQ 最终一致性
- **跨库 JOIN**：通过字段适当冗余、广播表、应用层内存组装或宽表同步 ES 解决
- **全局唯一 ID**：雪花算法（Snowflake）、美团 Leaf、数据库号段模式
- **跨分片分页排序**：各分片查询后归并排序，深分页性能极差（需业务限制或改游标/ES）
- **在线平滑扩容**：双写 → 存量数据迁移 → 增量数据比对校验 → 灰度切读切写

### 11.8.4 ShardingSphere 分库分表实战架构

Apache ShardingSphere 是 Java 生态主流的分库分表中间件，提供两种互补形态：

| 接入形态 | 架构原理 | 优缺点与适用场景 |
|---------|---------|-----------------|
| **ShardingSphere-JDBC** | 轻量级 Java 框架，作为增强版 JDBC 驱动嵌入应用进程直连数据库 | **无中间代理网络跳数，性能最高、去中心化**；仅限 JVM 语言，配置变更依赖应用侧 |
| **ShardingSphere-Proxy** | 独立部署的透明数据库代理，对外伪装为标准 MySQL/PostgreSQL 服务 | **跨语言通用（Go/Python/Java 均可）、DBA 统一管控运维**；多一跳网络转发与代理集群高可用维护成本 |

**核心概念：**
- **逻辑表（Logic Table）**：业务 SQL 中编写的统一表名（如 `t_order`）
- **真实表（Actual Table）**：底层数据库中物理存在的分表（如 `ds_0.t_order_0`、`ds_1.t_order_1`）
- **绑定表（Binding Table）**：指分片规则完全一致的主子关联表（如 `t_order` 与 `t_order_item` 均按 `order_id` 分片）；配置绑定表后，两者 `JOIN` 时只在同一分片内局部关联，彻底避免笛卡尔积跨库查询
- **广播表（Broadcast Table）**：所有分片库中都保存一份完全一致副本的小字典/配置表（如省市区、行业字典）；写操作自动广播同步到所有库，任意业务表均可本地直接 `JOIN`
- **分片策略**：标准分片（单分片键支持 `=`、`IN`、`BETWEEN`）、复合分片（多字段组合路由）、Hint 强制分片（不依赖 SQL 字段，代码通过 `HintManager` 手动指定目标库表）

---

## 11.9 读写分离与主从复制

```text
主库（Master，负责写） ─→ 从库 1（Slave，负责读）
                     ├→ 从库 2（Slave，负责读）
                     └→ 从库 3（Slave，负责读）
```

**主从复制三线程原理：**
1. Master 事务提交时按 2PC 将变更写入 **Binlog**，并由 **Binlog Dump 线程**推送给从库
2. Slave 的 **I/O 线程**接收 Binlog 事件并顺序写入本地中继日志 **Relay Log**
3. Slave 的 **SQL 线程**（或并行复制 Worker 线程池）读取并重放 Relay Log 还原数据变更

**关键核心机制：**
- **Binlog 三种格式**：
  - `STATEMENT`：记录原始 SQL，日志紧凑，但含 `UUID()`/`NOW()` 等非确定性函数易导致主从数据不一致；
  - **`ROW`（MySQL 5.7.7+ 默认，生产强烈推荐）**：记录每一行变更前后的完整镜像，严格保证主从一致且支持误删闪回，但大批量 `UPDATE/DELETE` 会产生较大日志量；
  - `MIXED`：默认 `STATEMENT`，遇非确定性语句自动切为 `ROW`。
- **GTID（Global Transaction Identifier）**：为集群内每个已提交事务分配全局唯一标识（`source_id:transaction_id`）。开启 GTID 后主从切换无需人工定位 Binlog 文件名与偏移量（`MASTER_AUTO_POSITION = 1`），极大简化 MHA/Orchestrator/MGR 等高可用故障自动切换。
- **并行复制（MTS，Multi-Threaded Slaves）**：为解决单 SQL 线程重放导致的从库复制延迟，MySQL 逐步演进：5.6 按库并行 → 5.7 基于组提交的 `LOGICAL_CLOCK`（同一组提交区间内无冲突事务并行重放）→ **8.0 基于 `WRITESET`**（检测事务修改行的主键/唯一键哈希集合无交集即可并发重放，主库低并发场景下从库也能高度并行，大幅压缩主从延迟）。

**主从延迟业务兜底方案：** 关键写后即读走主库（强制路由 Hint）、引入半同步复制（Semi-Sync）、敏感数据借缓存短时过渡。

---

## 11.10 慢 SQL 分析与优化

```sql
-- 开启慢查询日志
SET GLOBAL slow_query_log = ON;
SET GLOBAL long_query_time = 1;  -- 超过 1 秒记录到慢查询日志

-- 查看慢查询日志文件路径
SHOW VARIABLES LIKE 'slow_query_log_file';
```

**常用优化思路：**
1. 使用 `EXPLAIN`（及 MySQL 8.0 `EXPLAIN ANALYZE`）分析执行计划与真实行扫描成本
2. 避免 `SELECT *`，尽量利用覆盖索引减少回表与网络传输
3. 合理设计联合索引顺序（区分度高、高频等值列靠左，范围列放右）
4. 大分页优化：`LIMIT 1000000, 10` 改写为**延迟关联**或**游标分页**
   ```sql
   -- 慢：扫描并回表 1000010 行后丢弃前 1000000 行
   SELECT * FROM user ORDER BY id LIMIT 1000000, 10;

   -- 快：延迟关联（子查询仅走覆盖索引查主键，再回表 10 行）
   SELECT u.* FROM user u
   INNER JOIN (SELECT id FROM user ORDER BY id LIMIT 1000000, 10) tmp
   ON u.id = tmp.id;
   ```
5. 避免在 `WHERE` 条件中对索引列使用函数、运算或触发隐式类型转换
6. 合理利用小表驱动大表与 Semi-Join 优化，避开 `NOT IN` 空值陷阱
7. 大批量写入/更新改为分批（如每批 500~1000 条）执行，防止长事务锁表与主从大延迟

---

## 面试精选

### 1. InnoDB 为什么用 B+ 树不用 B 树或红黑树？

红黑树是二叉树，分支少、树极高、磁盘 I/O 次数多；B 树非叶子节点也存完整数据，单页存放 key 数量大减导致树高增加；B+ 树非叶子节点只存 key 和页指针，16KB 页单层可挂约 1170 个指针，**3 层 B+ 树即可支撑约 2000 万行数据**，仅需 2~3 次 I/O，且叶子节点由双向链表串联，极度适合范围查询和排序。

### 2. 什么是回表？怎么避免？

通过非聚簇索引（二级索引）查询时，叶子节点只存主键值，若查询字段不在索引中，需要再拿主键去聚簇索引查完整行数据，这就是回表。避免方式：建立**覆盖索引**使查询所需列全部命中索引（`EXPLAIN` 中 `Extra` 为 `Using index`），并避免无脑 `SELECT *`。

### 3. 聚簇索引和非聚簇索引的区别？

聚簇索引的叶子节点直接存储完整行数据，每张 InnoDB 表只有一个：优先选主键；无主键则选**第一个全列 `NOT NULL` 的唯一索引**；都没有则自动生成 6 字节隐藏 `DB_ROW_ID`。非聚簇索引叶子节点只存主键值，查非索引列需要回表。

### 4. MVCC 的原理？RC 和 RR 的区别？

InnoDB 每行记录包含 `DB_TRX_ID`、`DB_ROLL_PTR`（以及无主键时的 `DB_ROW_ID`）隐藏列，历史修改通过 `DB_ROLL_PTR` 串联成 Undo Log 版本链。快照读时根据 `ReadView`（含活跃事务集合 `m_ids`、`min_trx_id`、`max_trx_id`、`creator_trx_id`）判定版本链中哪一版可见。RC 每次快照读都创建新 ReadView（能看到已提交修改）；RR 仅在事务**第一次快照读 `SELECT`** 时创建 ReadView 并全程复用。

### 5. 什么是 Next-Key Lock？退化规则和解决幻读的边界是什么？

Next-Key Lock = Record Lock + Gap Lock，锁定记录本身及其前面的间隙（左开右闭）。RR 级别下，唯一索引等值命中退化为 Record Lock、未命中退化为 Gap Lock；**非唯一索引等值命中则命中行加 Next-Key Lock（且向右首个不满足条件的记录退化为 Gap Lock）、未命中退化为 Gap Lock**。RR 下纯快照读靠 MVCC、纯当前读靠 Next-Key Lock 防止幻读，但“快照读 + 当前读混用”仍可能发生幻读。

### 6. MySQL 有哪些锁？没有索引时会“锁表”吗？

表级锁包括表锁、元数据锁（MDL）、意向锁（IS/IX）、自增锁；行级锁包括 Record Lock、Gap Lock、Next-Key Lock 和插入意向锁。严格来说，InnoDB 行锁加在索引项上——当查询未命中任何索引触发**全表扫描**时，InnoDB 会在聚簇索引上锁住所有扫描到的记录及间隙，**效果等同于锁表**（实际底层仍是逐行记录锁/临键锁，并非表锁，并发阻塞与死锁风险极高）。

### 7. Redo Log、Undo Log 和 Binlog 的区别？

Redo Log 是 InnoDB 引擎层的物理循环日志，保证持久性（WAL）；Undo Log 是引擎层逻辑回滚日志，保证原子性并支撑 MVCC 版本链；Binlog 是 Server 层逻辑归档日志，用于主从复制与时间点恢复。事务提交通过**两阶段提交（2PC）**保证 Redo Log 与 Binlog 逻辑一致，生产配合“双 1”参数确保零数据丢失。

### 8. 怎么优化大分页查询？

`LIMIT 1000000, 10` 会扫描并回表 1000010 行再丢弃前 1000000 行。优化方案：1）延迟关联（子查询仅走覆盖索引查主键后再回表）；2）游标分页（记录上一页最大 `id`，改写为 `WHERE id > last_id ORDER BY id LIMIT 10`）；3）业务层面限制最大翻页深度或改用 ES 检索。

### 9. 什么情况下索引会失效？

对索引列做函数或算术运算、隐式类型转换、`LIKE '%xxx'` 前缀模糊、`OR` 连接无索引列、联合索引跳过最左列（违背最左前缀），以及区分度过低时优化器主动评估全表扫描更划算。定位方式是通过 `EXPLAIN` 重点检查 `type`、`key` 与 `key_len`。

---

**系列导航**：📖 返回总纲：{% post_link 'Java开发工程师学习进阶大纲' 'Java 进阶学习大纲' %} ｜ ⬅️ 上一篇：{% post_link '第十章：JVM深度解析' %} ｜ ➡️ 下一篇：{% post_link '第十二章：Redis' %}
