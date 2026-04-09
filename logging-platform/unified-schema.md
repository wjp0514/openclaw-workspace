# 统一日志数据格式规范

## 目标
统一 syslog、filelog、wineventlog、SQL 抽数等多种数据源的格式，基于 OTel Logs Data Model + ECS。

---

## 核心字段规范

### 必需字段 (Top Level)

| 字段 | 类型 | 说明 | 示例 |
|------|------|------|------|
| `@timestamp` | date | 事件发生时间 (ISO8601) | `2026-04-10T03:30:00.123Z` |
| `message` | text | 日志正文 | `User login failed` |
| `log.level` | keyword | 日志级别 (小写) | `error` |
| `event.kind` | keyword | 事件类型 | `event` |
| `event.provider` | keyword | 数据来源 | `syslog` / `filelog` / `wineventlog` / `sqlextract` |

### 主机信息 (host.*)

| 字段 | 类型 | 说明 | 来源 |
|------|------|------|------|
| `host.name` | keyword | 主机名 | Syslog HOSTNAME / Win Computer / File host |
| `host.ip` | ip | 主机IP | 采集时自动添加 |
| `host.os.type` | keyword | 操作系统类型 | `linux` / `windows` / `macos` |
| `host.os.version` | keyword | OS 版本 | `Windows Server 2022` |
| `host.architecture` | keyword | CPU 架构 | `x86_64` / `arm64` |

### 服务信息 (service.*)

| 字段 | 类型 | 说明 | 来源 |
|------|------|------|------|
| `service.name` | keyword | 服务/应用名 | Syslog APP-NAME / Win ProviderName |
| `service.version` | keyword | 版本号 | 解析或手动配置 |
| `service.type` | keyword | 服务类型 | `system` / `application` / `database` |

### 事件信息 (event.*)

| 字段 | 类型 | 说明 | 示例 |
|------|------|------|------|
| `event.category` | keyword | 事件分类 | `authentication` / `database` / `process` |
| `event.action` | keyword | 具体动作 | `user-login` / `sql-query` |
| `event.code` | keyword | 事件代码 | `4624` (Win) / `SSHD` (Syslog) |
| `event.outcome` | keyword | 结果 | `success` / `failure` |
| `event.ingested` | date | 采集时间 | `2026-04-10T03:30:01.456Z` |
| `event.original` | keyword | 原始日志 (可选) | 完整原始格式 |

### 日志元数据 (log.*)

| 字段 | 类型 | 说明 | 来源 |
|------|------|------|------|
| `log.level` | keyword | 级别: trace/debug/info/warn/error/fatal | 映射标准化 |
| `log.logger` | keyword | 日志器名称 | 类名/模块名 |
| `log.file.path` | keyword | 日志文件路径 | Filelog 采集路径 |
| `log.file.name` | keyword | 日志文件名 | `app.log` |
| `log.offset` | long | 文件偏移量 | Filelog 位置 |
| `log.source.address` | keyword | 来源地址 | Syslog 客户端IP |

### 进程信息 (process.*)

| 字段 | 类型 | 说明 |
|------|------|------|
| `process.pid` | long | 进程ID |
| `process.name` | keyword | 进程名 |
| `process.command_line` | keyword | 完整命令行 |
| `process.parent.pid` | long | 父进程ID |

### 用户信息 (user.*)

| 字段 | 类型 | 说明 |
|------|------|------|
| `user.name` | keyword | 用户名 |
| `user.id` | keyword | 用户ID |
| `user.domain` | keyword | 域 |

### 网络信息 (source.* / destination.*)

| 字段 | 类型 | 说明 |
|------|------|------|
| `source.ip` | ip | 源IP |
| `source.port` | long | 源端口 |
| `destination.ip` | ip | 目标IP |
| `destination.port` | long | 目标端口 |

### 自定义字段 (labels.*)

所有未映射到标准字段的自定义数据放在 `labels` 下：

```json
{
  "labels": {
    "custom_app_id": "12345",
    "custom_region": "cn-north-1",
    "sql_table": "users",
    "sql_operation": "SELECT"
  }
}
```

---

## 数据源特定字段

### Syslog 特有 (syslog.*)

| 字段 | 类型 | 说明 |
|------|------|------|
| `syslog.facility.code` | long | Facility 代码 (0-23) |
| `syslog.facility.name` | keyword | Facility 名称 |
| `syslog.priority` | long | Priority 值 |
| `syslog.version` | keyword | RFC5424 版本 |
| `syslog.procid` | keyword | Process ID |
| `syslog.msgid` | keyword | Message ID |
| `syslog.structured_data` | object | 结构化数据 |

### Windows Event Log 特有 (winlog.*)

| 字段 | 类型 | 说明 |
|------|------|------|
| `winlog.event_id` | keyword | 事件ID |
| `winlog.provider_name` | keyword | 提供程序名 |
| `winlog.channel` | keyword | 通道 (Security/System/Application) |
| `winlog.computer_name` | keyword | 计算机名 |
| `winlog.record_id` | keyword | 记录ID |
| `winlog.task` | keyword | 任务类别 |
| `winlog.opcode` | keyword | 操作码 |
| `winlog.keywords` | keyword | 关键字 |
| `winlog.process.thread.id` | long | 线程ID |
| `winlog.user.identifier` | keyword | 用户SID |
| `winlog.user.domain` | keyword | 用户域 |
| `winlog.user.name` | keyword | 用户名 |
| `winlog.user.type` | keyword | 用户类型 |

### SQL 抽数特有 (sql.*)

| 字段 | 类型 | 说明 |
|------|------|------|
| `sql.database.name` | keyword | 数据库名 |
| `sql.database.instance` | keyword | 实例名 |
| `sql.table.name` | keyword | 表名 |
| `sql.operation` | keyword | 操作类型 (SELECT/INSERT/UPDATE/DELETE) |
| `sql.query.text` | keyword | SQL 语句 (脱敏后) |
| `sql.query.hash` | keyword | 查询哈希 |
| `sql.rows.affected` | long | 影响行数 |
| `sql.duration.ms` | float | 执行耗时 |
| `sql.error.code` | keyword | 错误码 |
| `sql.error.message` | text | 错误信息 |

---

## 日志级别映射表

### 统一级别 (log.level)

| 级别 | 数值 | 说明 |
|------|------|------|
| `trace` | 1 | 最详细追踪 |
| `debug` | 5 | 调试信息 |
| `info` | 9 | 一般信息 |
| `warn` | 13 | 警告 |
| `error` | 17 | 错误 |
| `fatal` | 21 | 致命错误 |

### Syslog Severity 映射

| Syslog | 统一级别 | SeverityNumber |
|--------|----------|----------------|
| 0 Emergency | fatal | 21+ |
| 1 Alert | fatal | 21+ |
| 2 Critical | fatal | 21+ |
| 3 Error | error | 17 |
| 4 Warning | warn | 13 |
| 5 Notice | info | 9 |
| 6 Informational | info | 9 |
| 7 Debug | debug | 5 |

### Windows Event Level 映射

| Win Level | 值 | 统一级别 |
|-----------|-----|----------|
| Critical | 1 | fatal |
| Error | 2 | error |
| Warning | 3 | warn |
| Information | 4 | info |
| Verbose | 5 | debug |

---

## 完整示例

### Syslog 示例

```json
{
  "@timestamp": "2026-04-10T03:30:00.123Z",
  "message": "Failed password for root from 192.168.1.100 port 22",
  "log.level": "error",
  "event.kind": "event",
  "event.provider": "syslog",
  "event.category": "authentication",
  "event.action": "failed-login",
  "event.outcome": "failure",
  "event.code": "SSHD",
  "event.ingested": "2026-04-10T03:30:00.456Z",
  "host.name": "server01",
  "host.ip": ["192.168.1.10"],
  "host.os.type": "linux",
  "service.name": "sshd",
  "service.type": "system",
  "source.ip": "192.168.1.100",
  "source.port": 54321,
  "user.name": "root",
  "syslog.facility.code": 4,
  "syslog.facility.name": "auth",
  "syslog.priority": 86,
  "log.source.address": "192.168.1.10:514"
}
```

### Windows Event Log 示例

```json
{
  "@timestamp": "2026-04-10T03:30:00.123Z",
  "message": "An account was successfully logged on.",
  "log.level": "info",
  "event.kind": "event",
  "event.provider": "wineventlog",
  "event.category": "authentication",
  "event.action": "logged-in",
  "event.outcome": "success",
  "event.code": "4624",
  "event.ingested": "2026-04-10T03:30:01.789Z",
  "host.name": "DC01",
  "host.ip": ["10.0.0.10"],
  "host.os.type": "windows",
  "host.os.version": "Windows Server 2022",
  "service.name": "Microsoft-Windows-Security-Auditing",
  "winlog.event_id": "4624",
  "winlog.provider_name": "Microsoft-Windows-Security-Auditing",
  "winlog.channel": "Security",
  "winlog.computer_name": "DC01.corp.local",
  "winlog.record_id": "12345678",
  "winlog.task": "Logon",
  "winlog.keywords": ["Audit Success"],
  "user.name": "john.doe",
  "user.domain": "CORP",
  "source.ip": "10.0.0.50",
  "process.name": "svchost.exe",
  "process.pid": 1234
}
```

### File Log (JSON) 示例

```json
{
  "@timestamp": "2026-04-10T03:30:00.123Z",
  "message": "Order created successfully: order_id=12345",
  "log.level": "info",
  "event.kind": "event",
  "event.provider": "filelog",
  "event.category": "web",
  "event.action": "order-created",
  "event.outcome": "success",
  "event.ingested": "2026-04-10T03:30:00.234Z",
  "host.name": "app-server-01",
  "host.ip": ["172.16.0.10"],
  "service.name": "order-service",
  "service.version": "2.3.1",
  "service.type": "application",
  "log.logger": "OrderController",
  "log.file.path": "/var/log/app/order-service.log",
  "log.file.name": "order-service.log",
  "log.offset": 123456789,
  "labels": {
    "order_id": "12345",
    "customer_id": "C98765",
    "amount": 199.99
  }
}
```

### SQL 抽数示例

```json
{
  "@timestamp": "2026-04-10T03:30:00.123Z",
  "message": "Slow query detected: SELECT * FROM orders WHERE created_at > '2026-04-01'",
  "log.level": "warn",
  "event.kind": "event",
  "event.provider": "sqlextract",
  "event.category": "database",
  "event.action": "slow-query",
  "event.ingested": "2026-04-10T03:30:05.678Z",
  "host.name": "db-server-01",
  "host.ip": ["10.0.1.10"],
  "service.name": "mysql-prod",
  "service.type": "database",
  "sql.database.name": "ecommerce",
  "sql.database.instance": "mysql-prod-01",
  "sql.table.name": "orders",
  "sql.operation": "SELECT",
  "sql.query.text": "SELECT * FROM orders WHERE created_at > ?",
  "sql.query.hash": "a1b2c3d4e5f6",
  "sql.rows.affected": 15000,
  "sql.duration.ms": 5234.5,
  "labels": {
    "query_plan": "full_table_scan",
    "suggestion": "add_index_on_created_at"
  }
}
```

---

## ES Index Template 配置

```json
PUT _index_template/logs-unified-template
{
  "index_patterns": ["logs-unified-*"],
  "data_stream": {},
  "template": {
    "settings": {
      "index.lifecycle.name": "logs-lifecycle-policy",
      "index.codec": "best_compression",
      "index.number_of_shards": 1,
      "index.number_of_replicas": 1,
      "index.refresh_interval": "5s",
      "index.mapping.total_fields.limit": 20000
    },
    "mappings": {
      "dynamic_templates": [
        {
          "strings_as_keywords": {
            "match_mapping_type": "string",
            "mapping": {
              "type": "keyword",
              "ignore_above": 1024
            }
          }
        }
      ],
      "properties": {
        "@timestamp": { "type": "date" },
        "message": { 
          "type": "text",
          "norms": false,
          "fields": {
            "keyword": { "type": "keyword", "ignore_above": 32766 }
          }
        },
        "log.level": { "type": "keyword" },
        "log.logger": { "type": "keyword" },
        "log.file.path": { "type": "keyword" },
        "log.file.name": { "type": "keyword" },
        "log.offset": { "type": "long" },
        "log.source.address": { "type": "keyword" },
        "event.kind": { "type": "keyword" },
        "event.provider": { "type": "keyword" },
        "event.category": { "type": "keyword" },
        "event.action": { "type": "keyword" },
        "event.code": { "type": "keyword" },
        "event.outcome": { "type": "keyword" },
        "event.ingested": { "type": "date" },
        "event.original": { "type": "keyword", "index": false, "doc_values": false },
        "host.name": { "type": "keyword" },
        "host.ip": { "type": "ip" },
        "host.os.type": { "type": "keyword" },
        "host.os.version": { "type": "keyword" },
        "host.architecture": { "type": "keyword" },
        "service.name": { "type": "keyword" },
        "service.version": { "type": "keyword" },
        "service.type": { "type": "keyword" },
        "process.pid": { "type": "long" },
        "process.name": { "type": "keyword" },
        "process.command_line": { "type": "keyword" },
        "process.parent.pid": { "type": "long" },
        "user.name": { "type": "keyword" },
        "user.id": { "type": "keyword" },
        "user.domain": { "type": "keyword" },
        "source.ip": { "type": "ip" },
        "source.port": { "type": "long" },
        "destination.ip": { "type": "ip" },
        "destination.port": { "type": "long" },
        "syslog.facility.code": { "type": "long" },
        "syslog.facility.name": { "type": "keyword" },
        "syslog.priority": { "type": "long" },
        "syslog.version": { "type": "keyword" },
        "syslog.procid": { "type": "keyword" },
        "syslog.msgid": { "type": "keyword" },
        "winlog.event_id": { "type": "keyword" },
        "winlog.provider_name": { "type": "keyword" },
        "winlog.channel": { "type": "keyword" },
        "winlog.computer_name": { "type": "keyword" },
        "winlog.record_id": { "type": "keyword" },
        "winlog.task": { "type": "keyword" },
        "winlog.opcode": { "type": "keyword" },
        "winlog.keywords": { "type": "keyword" },
        "winlog.process.thread.id": { "type": "long" },
        "winlog.user.identifier": { "type": "keyword" },
        "winlog.user.domain": { "type": "keyword" },
        "winlog.user.name": { "type": "keyword" },
        "winlog.user.type": { "type": "keyword" },
        "sql.database.name": { "type": "keyword" },
        "sql.database.instance": { "type": "keyword" },
        "sql.table.name": { "type": "keyword" },
        "sql.operation": { "type": "keyword" },
        "sql.query.text": { "type": "keyword" },
        "sql.query.hash": { "type": "keyword" },
        "sql.rows.affected": { "type": "long" },
        "sql.duration.ms": { "type": "float" },
        "sql.error.code": { "type": "keyword" },
        "sql.error.message": { "type": "text" },
        "labels": { "type": "object", "enabled": true },
        "trace.id": { "type": "keyword" },
        "span.id": { "type": "keyword" }
      }
    }
  },
  "priority": 500
}
```

---

*Generated by 主人的舔虾 🦐*
*基于 OTel Logs Data Model + ECS 9.3.0*
