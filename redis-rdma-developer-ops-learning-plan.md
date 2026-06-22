# Redis RDMA 改造学习计划

适用背景：见 [Redis RDMA 改造项目背景](./redis-rdma-project-background.md)。本计划会随实现进展调整，但优先级应持续结合项目背景判断。

当前原则：先完整学习 Redis 本身，再考虑 RDMA agent + shared memory 的设计。RDMA 设计阶段不能提前替代 Redis 源码学习阶段。

## 学习定位

这不是普通 Redis 使用者路线，而是 Redis 开发者和运维者路线。

第一阶段先掌握 Redis 原生逻辑：

- 请求入口
- 响应出口
- 事件循环
- client 生命周期
- RESP 协议解析
- pipeline 行为
- reply buffer 和 backpressure
- blocking command、pubsub、transaction、script 等特殊 client 状态
- AOF、replication、cluster 对命令执行路径的依赖
- 运维观测、压测和故障排查

第二阶段再基于这些理解设计 RDMA/shm 接入方案。

## 总目标

完成 Redis 学习阶段后应能做到：

- 看懂 Redis 从连接建立到命令执行再到响应返回的完整链路
- 解释原生 TCP / Unix domain socket client 的生命周期
- 解释 Redis 如何解析 RESP、处理 pipeline、积累 reply、处理慢客户端
- 解释 blocked client、pubsub client、transaction client 和 script 执行的状态变化
- 解释 AOF、replication、cluster、ACL、slowlog、latency 如何依赖原有命令执行路径
- 能通过 Redis 原生观测能力定位延迟、阻塞、复制、持久化和内存相关问题

进入 RDMA 设计阶段后再做到：

- 判断 RDMA agent + shared memory 应该接入 Redis 的哪个层次
- 设计 shm ring 的流控、唤醒、错误恢复和 client 生命周期
- 复用 Redis 原有 ACL、AOF、replication、cluster、slowlog、latency 语义
- 为新链路补充可观测指标、压测基线和故障注入测试

## 优先级调整

本计划按两个大阶段推进。

阶段 A：Redis 原生逻辑学习。

1. 源码环境和调试环境
2. Redis 网络主链路
3. RESP、pipeline、reply buffer、backpressure
4. 特殊 client 状态
5. AOF、replication、cluster
6. 运维观测和排障能力
7. 原生 Redis 压测和故障实验
8. 基础数据结构按需补齐

阶段 B：RDMA/shm 设计和原型。

1. 结合项目背景选择接入点
2. 设计 shared memory request/reply 模型
3. 设计流控、唤醒、异常恢复
4. 做最小原型
5. 做语义测试、压测和故障注入

基础数据结构和对象系统仍然降为低优先级。

原因：

- 当前项目不会优先修改 Redis 内部 dict、sds、quicklist、listpack、skiplist 等结构
- 运维排障的高频问题更可能出现在请求链路、响应链路、流控、阻塞、持久化、复制和观测上
- 数据结构细节可以在遇到具体调用或具体 bug 时再查

## 建议节奏

- 总周期：10 到 12 周
- 阶段 A：7 到 8 周，先学完 Redis 原生逻辑
- 阶段 B：3 到 4 周，再做 RDMA/shm 设计和原型
- 工作日：每天 1 到 1.5 小时源码阅读或实验
- 周末：半天做实验、画调用链或补压测
- 每周至少产出一份小结：调用链图、实验记录、风险清单或小 patch

## 阶段 A：Redis 原生逻辑学习

阶段 A 的目标是先成为 Redis 源码和运维逻辑的合格读者。这个阶段不要先设计 RDMA，不要先写 shm 接入方案。

### 第 0 阶段：源码环境和调试环境

周期：2 到 3 天

目标：先能稳定构建、运行、调试、测试 Redis。

重点动作：

- 拉取目标版本源码，明确项目使用 Redis 版本线
- 完成 `make`、`make test`
- 能启动本地 `redis-server`
- 能用 `redis-cli` 连接并执行命令
- 准备 debug build、ASAN/UBSAN、lldb/gdb
- 能跑 `redis-benchmark`
- 能跑 `runtest`、`runtest-cluster`、`runtest-sentinel`

建议命令：

```bash
make
make test
./src/redis-server redis.conf
./src/redis-cli ping
./src/redis-benchmark -t get,set -n 100000 -c 50
```

验收标准：

- 可以断点进入 `main()`
- 可以从一次 `SET k v` 跟到命令处理函数
- 可以独立跑通单机、cluster、sentinel 相关测试入口

### 第 1 阶段：Redis 网络主链路

周期：1 周

重点源码：

- `src/server.c`
- `src/ae.c`
- `src/ae.h`
- `src/anet.c`
- `src/connection.c`
- `src/connection.h`
- `src/networking.c`
- `src/client.c`

核心问题：

- Redis 如何启动并创建事件循环
- socket 连接如何变成 `client`
- `client->querybuf` 如何被填充
- `processInputBuffer()` 如何解析请求
- `processCommand()` 在哪里被调用
- reply 如何进入 output buffer
- Redis 如何把 response 写回 socket
- 客户端断开、半包、pipeline、大输出、慢客户端如何处理

建议画出的调用链：

```text
main
  -> initServer
  -> aeCreateEventLoop
  -> listenToPort
  -> aeCreateFileEvent
  -> acceptTcpHandler
  -> acceptCommonHandler
  -> createClient
  -> readQueryFromClient
  -> processInputBuffer
  -> processCommand
  -> call
  -> addReply*
  -> writeToClient
```

实验：

- 单步调试一次 `PING`
- 单步调试一次 `SET key value`
- 发送 pipeline 请求，观察一次 read 后处理多个命令
- 构造大 value，观察 query buffer 扩容
- 构造大 response，观察 reply list 和 output buffer 行为

验收标准：

- 能清楚说明一个请求从 socket 到命令执行的路径
- 能清楚说明响应从 `addReply*` 到 socket write 的路径
- 能区分事件循环、connection、client、command handler 的职责

### 第 2 阶段：RESP、pipeline、reply buffer 和 backpressure

周期：1 周

重点源码：

- `src/networking.c`
- `src/client.c`
- `src/server.c`
- reply buffer 相关函数
- protocol parsing 相关函数
- output buffer limit 相关配置

核心问题：

- Redis 如何处理 inline command 和 multibulk command
- pipeline 请求如何在 querybuf 中连续处理
- 命令执行期间 reply 如何累计
- 大 response 如何进入 reply list
- 写不出去时 Redis 如何等待 writable event
- output buffer limit 如何杀慢客户端
- client pause、client timeout、client close 如何影响请求处理

实验：

- 构造 pipeline：`SET`、`GET`、`INCR` 混合请求
- 构造大 response：大 string、大 list、`LRANGE`
- 构造慢 consumer，观察 Redis 原生 output buffer limit
- 对比 TCP 和 Unix domain socket 的延迟与吞吐

验收标准：

- 能解释 Redis 原生 backpressure 机制
- 能解释 pipeline 为什么可以提高吞吐
- 能解释大 response 和慢客户端如何影响事件循环

### 第 3 阶段：特殊 client 状态

周期：1 周

重点源码：

- `src/blocked.c`
- `src/multi.c`
- `src/pubsub.c`
- `src/eval.c`
- `src/functions.c`
- `src/acl.c`
- `src/client.c`

必须理解的命令和场景：

- `BLPOP`
- `BRPOP`
- `XREAD BLOCK`
- `SUBSCRIBE`
- `PSUBSCRIBE`
- `MULTI`
- `EXEC`
- `WATCH`
- Lua `EVAL`
- Redis Functions
- `AUTH`
- ACL user 和 command category
- `CLIENT LIST`
- `CLIENT KILL`
- client name
- client id
- idle timeout

核心问题：

- blocked client 被唤醒后如何继续返回结果
- pubsub client 是否还走普通 request-response 模型
- transaction 队列存在 client 的什么位置
- Lua 和 Functions 的命令传播语义是什么
- ACL 在命令执行前的检查点在哪里
- `CLIENT KILL` 如何定位并关闭 client
- `CLIENT LIST` 中哪些字段对运维排障最有用

实验：

- 调试 `BLPOP` 阻塞和唤醒
- 调试 `SUBSCRIBE` 后持续推送消息
- 调试 `MULTI/EXEC/WATCH`
- 调试 `AUTH` 和 ACL 拒绝
- 用 `CLIENT LIST` 观察不同状态的 client

验收标准：

- 能说明普通 request-response client 与 blocked/pubsub/transaction client 的差异
- 能说明这些状态为什么会影响后续 RDMA/shm 设计
- 能列出新 transport 最容易破坏的 client 状态

### 第 4 阶段：AOF、replication 和 cluster

周期：1.5 到 2 周

重点源码：

- `src/aof.c`
- `src/rdb.c`
- `src/replication.c`
- `src/cluster.c`
- `src/server.c`

重点文档：

- Redis persistence
- Redis replication
- Redis Cluster

核心问题：

- 写命令如何进入 AOF
- RDB、AOF rewrite、fork、copy-on-write 如何影响延迟
- master 如何向 replica 传播写命令
- partial resync 和 full resync 的触发条件是什么
- `WAIT` 能提供什么保证，不能提供什么保证
- cluster slot、`MOVED`、`ASK`、reshard、failover 如何工作
- replica readonly 模式如何拒绝写入

实验：

- 开启 AOF，写入后重启，确认恢复路径
- 触发 `BGSAVE` 和 `BGREWRITEAOF`，观察延迟和内存
- 搭一主一从，观察 replication offset 和断线重连
- 搭 6 节点 cluster，观察错误 slot 的 redirect
- 执行 Lua 写命令，确认 AOF 和 replica 行为

验收标准：

- 能解释命令执行路径如何影响 AOF 和 replication
- 能解释 cluster redirect 和普通错误响应的区别
- 能说明为什么新入口必须尽量复用 Redis 原命令执行路径

### 第 5 阶段：运维观测和排障能力

周期：1 周

重点源码：

- `src/server.c`
- `src/latency.c`
- `src/slowlog.c`
- `src/config.c`
- `INFO` 相关实现
- `serverCron()` 相关逻辑

必须掌握的观测入口：

- `INFO`
- `CLIENT LIST`
- `SLOWLOG`
- `LATENCY DOCTOR`
- `MONITOR`
- `COMMANDSTATS`
- `MEMORY`
- Redis log

排障问题清单：

- P99 延迟升高是命令慢、事件循环堵、AOF fsync、fork，还是慢客户端
- blocked clients 堆积是正常业务阻塞还是唤醒异常
- output buffer 增长是大 response 还是消费者慢
- replication lag 是网络、磁盘、主库阻塞还是从库加载
- cluster redirect 激增是 slot 迁移还是客户端路由错误
- 内存上涨是 key 增长、碎片、reply buffer，还是 lazyfree 积压

实验：

- 用慢命令制造 slowlog
- 用大 key 和大 response 制造 output buffer 增长
- 用 `DEBUG SLEEP` 或慢 Lua 制造事件循环阻塞
- 用 AOF rewrite 和 BGSAVE 观察 fork 影响
- 用 replica 断线观察 replication 指标变化

验收标准：

- 能不用 debugger 先通过 Redis 自带指标定位大方向
- 能把一个线上问题归类到网络、命令执行、client 状态、持久化、复制、集群或内存
- 能说清每类问题下一步应该读哪些源码

### 第 6 阶段：原生 Redis 压测和故障实验

周期：1 周

基线对比：

- Redis TCP
- Redis Unix domain socket

压测场景：

- 单 client 低延迟
- 多 client 高并发
- pipeline
- 小 value
- 大 value
- 大 response
- 读多写少
- 写多读少
- 混合命令
- AOF on/off
- replica on/off
- cluster on/off

核心指标：

- QPS
- P50 latency
- P99 latency
- P999 latency
- Redis CPU
- context switch
- memory usage
- output buffer
- event loop latency
- fork latency
- AOF rewrite impact
- replication lag

故障实验：

- client 断连
- 慢 consumer
- blocking command 长时间阻塞
- pubsub fanout
- replica 断链
- AOF rewrite
- cluster reshard
- Redis crash 后恢复

验收标准：

- 有一份 TCP / Unix domain socket 原生 Redis 基线报告
- 能解释不同 workload 下 Redis 的瓶颈在哪里
- 为后续 RDMA/shm path 提供对比基准

### 第 7 阶段：基础数据结构按需补齐

周期：穿插进行，不单独占用主线时间

最低限度需要知道：

- `sds`：querybuf、bulk string、reply 内容会遇到
- `dict`：keyspace、client table、pubsub table 会遇到
- `adlist`：部分 client 列表和 reply list 会遇到
- `rax`：stream、cluster、部分索引结构会遇到
- `listpack`：小对象编码和内存排查时会遇到

学习方式：

- 遇到具体调用再读对应实现
- 不要求先完整读完所有结构
- 只记录和当前改造相关的行为、复杂度、内存影响

## Redis 学完的验收门槛

进入 RDMA/shm 设计前，至少完成以下交付物：

- `redis-network-call-chain.md`：Redis 网络请求调用链
- `redis-client-state-machine.md`：普通、blocked、pubsub、transaction client 状态说明
- `redis-persistence-replication-cluster-notes.md`：AOF、replication、cluster 与命令执行路径的关系
- `redis-ops-troubleshooting-notes.md`：Redis 原生观测和排障手册
- `redis-native-benchmark-baseline.md`：TCP / Unix domain socket 基线报告

只有完成这些内容后，才进入 RDMA/shm 设计阶段。

## 阶段 B：RDMA/shm 设计和原型

阶段 B 只在 Redis 原生逻辑学习完成后开始。

### 第 8 阶段：为 shared memory / RDMA 找接入点

周期：1 周

目标：基于 Redis 原生理解，判断新 transport 应该怎样进入 Redis。

候选方案 1：伪 connection 层接入。

把 shared memory ring + eventfd 抽象成新的 connection type，让 Redis 上层尽量认为它仍然在读写一个连接。

优点：

- 和 Redis 现有 connection 抽象更统一
- 理论上更容易复用 networking 层

风险：

- 改动面可能更深
- connection API 是否适合消息型 shm ring 需要验证
- backpressure、半包、client close 语义可能比较别扭

候选方案 2：独立 client source 接入。

RDMA agent 把请求写入共享内存，Redis 事件循环收到 eventfd 或 pipe 通知后，从 shm 读取 request，手动喂给 `client->querybuf`，然后复用现有解析和执行逻辑。

优点：

- 原型改动较小
- 能快速验证吞吐、延迟和语义
- 更适合先跑通项目闭环

风险：

- 需要自己处理 shm client 生命周期
- 需要设计 reply ring 满时的流控
- 需要补齐 `CLIENT LIST`、timeout、kill、ACL 等行为

当前建议：

先做方案 2 的设计草案，但不要在 Redis 学习阶段提前实现。等行为、压测和特殊命令都验证稳定后，再决定是否抽象成 connection type。

必须回答的问题：

- 一个 RDMA client 是否对应一个 Redis `client`
- 多个 RDMA logical clients 是否 multiplex 到一个 Redis `client`
- agent 是否独立进程
- Redis 如何被唤醒：eventfd、pipe、kqueue 还是其他机制
- request ring 和 reply ring 谁分配、谁回收
- ring 满时谁阻塞、谁丢弃、谁重试
- agent crash 后 Redis 如何发现并清理 client
- Redis crash 后 agent 如何恢复 shm 状态
- shared memory 中是否保存 RESP 原始字节，还是保存结构化 request

验收标准：

- 有一份接入方案设计文档
- 能说明为什么先选某个方案
- 能列出方案之间的演进条件

### 第 9 阶段：RDMA/shm 流控、观测和故障设计

周期：1 周

必须设计的指标：

- shm request queue depth
- shm reply queue depth
- shm request ring full count
- shm reply ring full count
- agent wakeup count
- Redis shm event loop wakeup count
- 每次 batch 处理的 request 数
- shm read latency
- command execute latency
- reply enqueue latency
- agent ack latency
- dropped logical clients
- killed logical clients
- fallback TCP QPS 和 latency 对比

建议暴露位置：

- `INFO shm` 或 `INFO rdma`
- latency event
- slowlog 附加 client transport 信息
- `CLIENT LIST` 增加 transport/name 标识
- debug log 增加 agent attach/detach 事件

必须设计的故障场景：

- agent crash
- Redis crash
- client 断连
- shm ring 满
- eventfd 重复通知
- eventfd 通知延迟
- agent 消费 reply 变慢
- blocking command 长时间阻塞
- pubsub fanout
- replica 断链
- AOF rewrite
- cluster reshard

验收标准：

- 能说明每个指标如何帮助运维定位问题
- 能说明每个故障场景的预期行为
- 能说明 Redis 主线程如何避免被 shm path 卡死

### 第 10 阶段：RDMA/shm 最小原型

周期：1 到 2 周

第一刀建议：

1. 在 Redis 事件循环里接入一个额外 eventfd 或 pipe
2. Redis 收到通知后从一个 mock shm queue 读取 RESP bytes
3. 创建或复用一个 Redis `client`
4. 把 RESP bytes 喂给现有 querybuf
5. 复用 `processInputBuffer()`、`processCommand()`、`call()`
6. 把 reply 写到 mock reply queue
7. 增加 `INFO shm` 的最小指标

第一刀的目标不是性能，而是验证语义路径。

原型验收场景：

- `PING`
- `GET`
- `SET`
- pipeline
- 大 request
- 大 response
- `AUTH`
- ACL 拒绝
- `CLIENT LIST`
- AOF 打开后写入和重启恢复
- replica 打开后写入传播

验收标准：

- 不绕过 Redis 原有命令执行路径
- 不绕过 ACL、AOF、replication、cluster、slowlog、latency
- 能和 TCP / Unix domain socket 基线对比

## 推荐最终交付物

Redis 学习阶段：

- `redis-network-call-chain.md`：Redis 网络请求调用链
- `redis-client-state-machine.md`：Redis client 状态机
- `redis-persistence-replication-cluster-notes.md`：AOF、replication、cluster 学习笔记
- `redis-ops-troubleshooting-notes.md`：Redis 运维排障手册
- `redis-native-benchmark-baseline.md`：原生 Redis 基线

RDMA/shm 设计阶段：

- `redis-shm-rdma-design.md`：RDMA agent + shared memory 接入设计
- `redis-shm-flow-control.md`：request/reply ring 流控设计
- `redis-shm-observability.md`：INFO、latency、slowlog、CLIENT LIST 指标设计
- `redis-shm-failure-test-plan.md`：故障注入和压测计划
- 一个最小可运行 patch：Redis 事件循环接入 shm/eventfd，并能处理简单 RESP request
- 一个完整语义 patch：支持 pipeline、ACL、blocking command、pubsub、AOF、replication、cluster redirect

## 关键原则

- 先学 Redis，再设计 RDMA/shm
- 阶段 A 不提前写 RDMA 方案，只记录未来设计问题
- RDMA/shm 设计必须建立在 Redis 原生命令执行路径理解之上
- 尽量复用 Redis 原有命令执行路径
- 不要绕过 ACL、AOF、replication、cluster、slowlog、latency
- Redis 主线程不能因为 shm ring 满而无限阻塞
- 所有新 client 状态必须能被观测和清理
- 不支持的命令或状态要显式失败，不要静默退化
- 压测结论必须包含 TCP 和 Unix domain socket 基线
- 运维指标要和代码一起交付，不要等上线后再补

## 参考入口

- Redis 源码仓库：https://github.com/redis/redis
- Redis 持久化文档：https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/
- Redis 复制文档：https://redis.io/docs/latest/operate/oss_and_stack/management/replication/
- Redis Cluster 文档：https://redis.io/docs/latest/operate/oss_and_stack/management/scaling/
- Redis 安全文档：https://redis.io/docs/latest/operate/oss_and_stack/management/security/
