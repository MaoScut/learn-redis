# Redis RDMA 改造项目背景

本文档用于记录 Redis RDMA 改造相关的稳定背景信息。后续学习计划、设计方案或实现路径可以调整，但应持续结合这里的背景和约束来判断优先级。

## 项目背景

新项目需要修改 Redis 源码，引入 RDMA 相关加速链路。

目标不是让 Redis 进程本身直接使用 RDMA verbs，也不是把 Redis 改造成完整的 RDMA server。当前设想是：

```text
Redis client
  <-> RDMA network
RDMA agent
  <-> shared memory
Redis server
```

其中：

- client 和 RDMA agent 之间走 RDMA 网络
- RDMA agent 和 Redis server 之间走共享内存通信
- Redis server 仍然应尽量复用原有命令执行、权限、持久化、复制、集群和观测逻辑

## 学习定位

这不是普通 Redis 使用者路线。

当前更需要掌握的是：

- Redis 请求入口
- Redis 响应出口
- 事件循环
- client 生命周期
- RESP 协议解析
- pipeline 行为
- reply buffer 和 backpressure
- blocking command、pubsub、transaction、script 等特殊 client 状态
- AOF、replication、cluster 对新入口的语义要求
- 运维观测、压测和故障注入

基础数据结构和对象系统不是当前最高优先级。它们仍然重要，但可以按需补齐。

## 当前优先级判断

基础数据结构优先级降低，原因如下：

- 当前项目预期不会优先修改 Redis 内部基础结构，例如 dict、sds、quicklist、listpack、skiplist
- 运维排障的高频问题更可能出现在请求链路、响应链路、流控、阻塞、持久化、复制和观测上
- 数据结构细节可以在遇到具体调用或具体 bug 时再查

网络和 client 状态机优先级提高，原因如下：

- RDMA agent + shared memory 本质上是 Redis 的新请求入口和新响应出口
- 新链路必须决定如何创建、复用、暂停、唤醒、关闭和观测 Redis client
- 新链路如果绕过现有处理路径，容易破坏 ACL、AOF、replication、cluster、slowlog、latency 等语义
- 新链路最大的工程风险很可能不是 `GET/SET` 是否跑通，而是 backpressure、慢 consumer、blocking command、pubsub、pipeline 和异常恢复

## 关键设计倾向

当前更倾向先做较小改动面的原型，而不是一开始就重构 Redis connection 抽象。

初步方向：

1. RDMA agent 将请求写入 shared memory
2. Redis 通过 eventfd、pipe、kqueue 或等价机制被唤醒
3. Redis 从 shared memory 读取 RESP bytes 或结构化 request
4. Redis 创建或复用一个 `client`
5. 请求尽量进入现有 `querybuf` / `processInputBuffer()` / `processCommand()` / `call()` 路径
6. Redis 将响应写入 shared memory reply ring
7. RDMA agent 将响应返回给远端 client

这样做的目的：

- 快速验证语义路径
- 最大化复用 Redis 原有命令处理逻辑
- 降低对 AOF、replication、cluster、ACL、slowlog、latency 的破坏风险
- 后续如果证明需要，再抽象成新的 connection type

## 需要持续回答的问题

client 映射：

- 一个远端 RDMA client 是否对应一个 Redis `client`
- 多个远端 logical clients 是否允许 multiplex 到一个 Redis `client`
- Redis `CLIENT LIST`、`CLIENT KILL`、client name、client id 如何表现

通信模型：

- shared memory 中保存 RESP 原始字节，还是保存结构化 request
- request ring 和 reply ring 如何分配、回收和扩容
- ring 满时谁等待、谁失败、谁重试
- 是否需要 per-client ring，还是共享 ring

唤醒和调度：

- Redis 如何被 agent 唤醒
- 是否允许 batch 处理多个 request
- batch size 如何限制，避免饿死普通 TCP client
- Redis 主线程是否可能被 shm path 长时间占用

流控和异常：

- reply ring 满时 Redis 是否能继续处理其他 client
- agent 消费慢时是否 kill client、暂停读取或返回错误
- agent crash 后 Redis 如何清理状态
- Redis crash 后 agent 如何恢复或重建 shm
- eventfd 通知丢失、重复或延迟时如何恢复

语义一致性：

- ACL 是否完全复用
- AOF 是否完整记录写命令
- replication 是否完整传播写命令
- cluster `MOVED` / `ASK` 是否原样返回
- blocking command 是否能正确阻塞和唤醒
- pubsub 是否能持续推送
- transaction、watch、Lua、Functions 是否保持原语义

观测和运维：

- 如何区分 TCP client 和 RDMA/shm client
- 如何观察 request queue depth 和 reply queue depth
- 如何定位瓶颈在 client、RDMA agent、shared memory、Redis 执行、AOF 还是 replica
- 如何为新链路设计告警和故障注入

## 非目标

当前阶段不以以下事情为首要目标：

- 全面重写 Redis 网络层
- 大规模重构 Redis 基础数据结构
- 让 Redis 直接感知 RDMA verbs
- 为所有 Redis 命令提前做完整适配承诺
- 只追求 benchmark 数字而忽略语义一致性和运维可解释性

## 学习计划调整原则

后续如果学习计划需要调整，应优先围绕这些问题调整：

- 当前实现卡在 Redis 哪一层
- 是否已经复用现有命令执行路径
- 是否影响 ACL、AOF、replication、cluster、slowlog、latency
- 是否已经验证 pipeline、blocking command、pubsub、transaction、Lua
- 是否已有观测指标能解释线上问题
- 是否已有 TCP / Unix domain socket / shm path 的对比基线

如果计划和本背景冲突，以项目背景和当前实现风险为准。
