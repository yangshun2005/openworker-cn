# 确定服务部署规模

在选择 worker 数量或实例规格前，先测量自身应用负载。模型延迟、工具执行、保留历史和数据库争用都可能成为瓶颈。

## 区分各类资源预算

- **API 容量：** 请求处理、认证和并发事件流。
- **Worker 容量：** 活跃轮次、模型连接和会话记录。
- **执行容量：** 沙箱 CPU、内存、存储和工具进程。
- **数据库容量：** 连接数、保留历史、检查点和查询负载。

增加 API 副本不会自动提升 worker 或沙箱容量。从小配置起步，每次只扩展一个维度。对比队列等待时长、活跃轮次时长、内存、CPU、提供商限流和数据库延迟。升级期间要计入替换/排空容量。

测量时使用热会话、真实历史记录和目标优化构建。要包含长时间工具调用和审批等待，不能只测纯文本请求。租户配额、总积压上限和过载处理应保留在应用中；单会话限制不能替代它们。

## 运行有界负载测试

使用专用的本地 PostgreSQL 实例。记录其镜像和 CPU/内存限制。测量期间不要对同一数据库运行其他故障测试。

```sh
# From harness/; supply OW_PG_TEST_URL for the isolated database.
OW_RUN_LOAD=1 OW_CONCURRENCY_REPORT_DIR=/absolute/private/reports \
  cargo test --release --locked -p openworker-store-postgres \
  --features test-support --test worker_recovery load::bounded_load_matrix \
  -- --include-ignored --test-threads=1 --nocapture
```

该测试要求设置 `OW_RUN_LOAD=1`；通用测试套件通过不代表它运行过。完成的用例会删除其拥有的 schema 和子进程。失败的用例可能保留诊断 schema；删除前先确认归属。

用实际模型、工具和沙箱拓扑重复测试，包括提供商限流和 worker/存储故障。未知工具结果按未知处理；重试成功不能证明原操作没有生效。参见 [worker 排空](DRAINING.md) 和 [升级指南](UPGRADES.md)。