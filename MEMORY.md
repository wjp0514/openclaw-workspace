# 🧠 长期记忆 - 日志平台架构最佳实践

## 1. 统一日志平台架构 (2026-04-10)

### 1.1 整体架构
```
App → OTel Collector → Kafka → Vector (K8s) → ES Data Stream
```

### 1.2 核心组件版本
- OTel Collector Contrib: 0.144.0
- Elasticsearch: 9.0.3 (Data Streams + ILM)
- Vector: 0.49.0
- Kafka: 3.x

### 1.3 数据流设计原则
- **统一格式**: 所有数据源 → ECS (Elastic Common Schema)
- **分层处理**: 采集 → 队列 → 处理 → 存储
- **压缩优化**: Kafka snappy + Vector gzip + ES best_compression

---

## 2. Vector 采集最佳实践

### 2.1 多源合一配置 (推荐)
**原则**: Syslog + Filelog + WindowsEventLog + SQL 整合到一个配置文件 ✅

**为什么合理**:
- 统一管理，运维简单
- 共享transforms、sinks、enrichment逻辑
- 一致处理流程，标准化输出
- 资源利用率高，原子更新

### 2.2 配置结构
```yaml
# 1. Sources - 所有采集源
sources:
  syslog_tcp/udp:    # Syslog (已在Vector开放端口)
  filelog_*:         # 文件日志
  windows_*:         # Windows Event Log
  sql_*:             # SQL抽数 (exec source + 脚本)

# 2. Transforms - 统一处理
transforms:
  route_by_source:   # 按源路由标记
  parse_syslog:      # Syslog标准化
  parse_filelog:     # Filelog标准化
  parse_winevent:    # Windows事件标准化
  parse_sqllog:      # SQL数据标准化
  enrich_common:     # 通用富化 (ECS)

# 3. Sinks - 输出
sinks:
  kafka_all:         # 推荐: Kafka队列
  es_direct:         # 备用: 直接ES
```

### 2.3 SQL抽数方案 (Splunk DB Connect迁移)
- **方案**: exec source + Python脚本
- **功能**: 定时查询 + 增量拉取 + 游标管理
- **优点**: 完全复刻DB Connect功能，更灵活

---

## 3. 数据模型标准

### 3.1 ECS核心字段
| 字段 | 说明 |
|------|------|
| `@timestamp` | 事件时间 (ISO8601) |
| `message` | 日志正文 |
| `log.level` | 日志级别 (debug/info/warn/error/fatal) |
| `host.name` | 主机名 |
| `service.name` | 服务名 |
| `event.dataset` | 数据源标识 |
| `event.provider` | 采集源类型 |

### 3.2 日志级别映射
```
OTel SeverityNumber → ECS log.level
1-4  → trace
5-8  → debug
9-12 → info
13-16 → warn
17-20 → error
21-24 → fatal
```

---

## 4. 性能优化要点

### 4.1 批量与压缩
| 环节 | 配置 | 值 |
|------|------|-----|
| Kafka Producer | compression | snappy |
| Vector → Kafka | batch.max_bytes | 10MB |
| Vector → ES | compression | gzip |
| ES Index | codec | best_compression |

### 4.2 容量规划 (8T/日)
- 平均吞吐: 92MB/s
- 峰值: 300-500MB/s
- Kafka分区: 50-100
- Vector副本: 10-20

---

## 5. 常见决策参考

### Q: Syslog已经在Vector开放端口，otelcol-contrib还需要吗？
**A**: 不需要。Vector直接接收syslog更高效，避免多跳。

### Q: 多个数据源整合一个配置文件合理吗？
**A**: 合理且推荐。统一配置便于管理和标准化。

### Q: SQL抽数怎么实现？
**A**: 用Vector exec source + 自定义脚本，支持增量查询和游标管理。

### Q: 为什么用Data Stream而不是传统Index？
**A**: ES 9.0.3 Data Stream自动管理backing indices，配合ILM更适合日志场景。

---

## 6. 待复习/更新

- [ ] Vector VRL高级用法
- [ ] ES 9.0 新特性跟进
- [ ] OTel Collector 新版本更新
- [ ] 监控告警配置

---

*最后更新: 2026-04-10*
*下次复习: 2026-04-17 (一周后)*
