# 2026-04-10 数据模型学习笔记

## 1. OpenTelemetry Logs Data Model

### 核心字段
| OTel 字段 | 类型 | 说明 | 映射到 ECS |
|-----------|------|------|-----------|
| Timestamp | uint64 (nanos) | 事件发生时间 | @timestamp |
| ObservedTimestamp | uint64 (nanos) | 采集系统观察到的时间 | event.ingested |
| SeverityText | string | 日志级别文本 (DEBUG/INFO/WARN/ERROR) | log.level |
| SeverityNumber | int | 日志级别数字 (1-24) | log.level (转换) |
| Body | any | 日志正文 | message |
| Resource | map | 资源信息 (host, service) | host.*, service.* |
| Attributes | map | 事件属性 | 各种字段 |
| TraceId | bytes | 追踪ID | trace.id |
| SpanId | bytes | 跨度ID | span.id |

### SeverityNumber 映射
| 数值 | 名称 | 级别 |
|------|------|------|
| 1-4 | TRACE | 最详细 |
| 5-8 | DEBUG | 调试 |
| 9-12 | INFO | 信息 |
| 13-16 | WARN | 警告 |
| 17-20 | ERROR | 错误 |
| 21-24 | FATAL | 致命 |

## 2. Elastic Common Schema (ECS)

### 核心字段集
- **Base**: @timestamp, labels, message, tags
- **Event**: event.action, event.category, event.kind, event.type, event.outcome
- **Host**: host.name, host.ip, host.os.*, host.architecture
- **Service**: service.name, service.version, service.type
- **Log**: log.level, log.logger, log.origin.*
- **Source/Destination**: 网络相关
- **Process**: process.pid, process.name, process.command_line
- **File**: file.path, file.name, file.hash.*
- **User**: user.name, user.id, user.domain

### event.kind 分类
- event: 事件日志
- metric: 指标
- state: 状态
- pipeline_error: 管道错误
- alert: 告警

### event.category 分类
- authentication, database, driver, file, host, iam, intrusion_detection
- malware, network, package, process, registry, session, threat, web

## 3. 数据源映射

### Syslog (RFC5424) → OTel → ECS
| Syslog | OTel | ECS |
|--------|------|-----|
| TIMESTAMP | Timestamp | @timestamp |
| SEVERITY | Severity | log.level |
| FACILITY | Attributes["syslog.facility"] | log.syslog.facility.code |
| HOSTNAME | Resource["host.name"] | host.name |
| APP-NAME | Resource["service.name"] | service.name |
| PROCID | Attributes["syslog.procid"] | process.pid |
| MSGID | Attributes["syslog.msgid"] | event.code |
| MSG | Body | message |
| STRUCTURED-DATA | Attributes | 各种字段 |

### Windows Event Log → OTel → ECS
| WinEvent | OTel | ECS |
|----------|------|-----|
| TimeCreated | Timestamp | @timestamp |
| Level | Severity | log.level |
| Computer | Resource["host.name"] | host.name |
| EventID | Attributes["winlog.event_id"] | event.code |
| Message | Body | message |
| ProviderName | Attributes["winlog.provider_name"] | winlog.provider_name |
| Channel | Attributes["winlog.channel"] | winlog.channel |
| Other fields | Attributes["winlog.*"] | winlog.* |

### File Log (JSON/Plain) → OTel → ECS
- 解析后映射到对应 ECS 字段
- 未知字段放入 labels 或自定义字段

## 4. 统一数据格式设计原则

1. **时间戳**: 统一用 @timestamp (ISO8601)
2. **日志级别**: 统一用 log.level (lowercase: debug/info/warn/error/fatal)
3. **主机信息**: host.name, host.ip, host.os.type
4. **服务信息**: service.name, service.version
5. **消息体**: message (text 类型用于搜索)
6. **原始日志**: event.original (保留原始格式用于调试)
7. **数据来源**: event.provider (syslog/filelog/wineventlog/sql)
8. **自定义字段**: 放在 labels 下避免冲突
