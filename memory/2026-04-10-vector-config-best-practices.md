# Vector 统一采集配置最佳实践

## 日期
2026-04-10

## 背景
主人大大问：syslog已经在vector做了tcp/udp端口开放，不需要otelcol-contrib体现，然后filelog、wineventlog、sql抽数（splunk dbconnect迁移）这几个都整合在一个配置文件里是否合理？

## 结论：✅ 完全合理，且推荐这样做

---

## 1. 架构设计原则

### 1.1 分层采集架构
```
┌─────────────────────────────────────────────────────────────┐
│                     数据采集层 (Vector)                       │
├─────────────┬─────────────┬─────────────┬───────────────────┤
│   Syslog    │   Filelog   │ WindowsEvent│   SQL/DB Connect  │
│  (TCP/UDP)  │  (本地文件)  │   (Windows) │   (定时查询)       │
└─────────────┴─────────────┴─────────────┴───────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────┐
│                     处理层 (Vector VRL)                      │
│              - 解析/标准化 → ECS 格式                        │
│              - 富化 (添加元数据)                              │
│              - 过滤/采样                                      │
└─────────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────┐
│                     输出层 (Vector Sinks)                    │
│              - Kafka (消息队列)                              │
│              - Elasticsearch (直接写入)                      │
└─────────────────────────────────────────────────────────────┘
```

### 1.2 为什么整合到一个配置文件？

| 优势 | 说明 |
|------|------|
| **统一管理** | 一个文件管所有采集源，运维简单 |
| **资源共享** | 共享transforms、sinks、enrichment逻辑 |
| **一致处理** | 所有数据源走相同的清洗/标准化流程 |
| **减少开销** | 一个Vector进程 vs 多个进程，资源利用率高 |
| **原子更新** | 配置变更一次性生效，避免状态不一致 |

---

## 2. 推荐配置文件结构

```yaml
# ============================================
# Vector 统一采集配置
# 覆盖: Syslog + Filelog + WindowsEventLog + SQL
# ============================================

# --------------------------------------------
# 1. 全局配置
# --------------------------------------------
api:
  enabled: true
  address: 127.0.0.1:8686

# --------------------------------------------
# 2. Sources - 所有采集源
# --------------------------------------------
sources:
  # ---- 2.1 Syslog (已在Vector开放端口) ----
  syslog_tcp:
    type: syslog
    address: 0.0.0.0:514
    mode: tcp
    path: /tmp/syslog-tcp.sock  # 可选Unix socket
  
  syslog_udp:
    type: syslog
    address: 0.0.0.0:514
    mode: udp
  
  # ---- 2.2 Filelog ----
  filelog_app:
    type: file
    include:
      - /var/log/myapp/*.log
      - /opt/app/logs/*.json
    exclude:
      - "*.gz"
      - "*.tmp"
    read_from: beginning
    multiline:
      mode: continue_through
      start_pattern: '^\d{4}-\d{2}-\d{2}'
      timeout_ms: 1000
    fingerprint:
      strategy: checksum
      lines: 2
      ignored_header_bytes: 0
  
  filelog_nginx:
    type: file
    include:
      - /var/log/nginx/access.log
      - /var/log/nginx/error.log
    read_from: end
  
  # ---- 2.3 Windows Event Log ----
  windows_security:
    type: windows_event
    channel: Security
    poll_interval_secs: 1
    # 批量读取优化
    batch_timeout_secs: 1
    # 从最新开始读取
    read_from: end
  
  windows_system:
    type: windows_event
    channel: System
    poll_interval_secs: 1
  
  windows_application:
    type: windows_event
    channel: Application
    poll_interval_secs: 1
  
  # ---- 2.4 SQL 数据库抽数 (Splunk DB Connect 迁移) ----
  # 使用 exec source + 自定义脚本实现定时查询
  sql_audit_logs:
    type: exec
    command: |
      python3 /opt/vector/scripts/fetch_sql_logs.py \
        --query "SELECT * FROM audit_logs WHERE created_at > %(last_fetch)s" \
        --cursor-file /var/lib/vector/sql_cursor.json
    mode: scheduled
    scheduled:
      type: interval
      interval_secs: 60
    encoding:
      codec: json
  
  sql_user_activity:
    type: exec
    command: |
      python3 /opt/vector/scripts/fetch_sql_logs.py \
        --query "SELECT * FROM user_activity WHERE timestamp > %(last_fetch)s" \
        --cursor-file /var/lib/vector/user_cursor.json
    mode: scheduled
    scheduled:
      type: interval
      interval_secs: 300  # 5分钟
    encoding:
      codec: json

# --------------------------------------------
# 3. Transforms - 统一处理逻辑
# --------------------------------------------
transforms:
  # ---- 3.1 统一路由标记 ----
  route_by_source:
    type: remap
    inputs:
      - syslog_tcp
      - syslog_udp
      - filelog_app
      - filelog_nginx
      - windows_security
      - windows_system
      - windows_application
      - sql_audit_logs
      - sql_user_activity
    source: |
      # 标记数据来源类型
      if exists(.source_id) {
        .event.provider = .source_id
      } else {
        .event.provider = "unknown"
      }
      
      # 根据source_id设置具体类型
      if .source_id == "syslog_tcp" || .source_id == "syslog_udp" {
        .event.dataset = "system.syslog"
      } else if .source_id == "filelog_app" {
        .event.dataset = "application.log"
      } else if .source_id == "filelog_nginx" {
        .event.dataset = "webserver.nginx"
      } else if .source_id == "windows_security" {
        .event.dataset = "windows.security"
      } else if .source_id == "windows_system" {
        .event.dataset = "windows.system"
      } else if .source_id == "windows_application" {
        .event.dataset = "windows.application"
      } else if .source_id == "sql_audit_logs" {
        .event.dataset = "database.audit"
      } else if .source_id == "sql_user_activity" {
        .event.dataset = "database.activity"
      }
  
  # ---- 3.2 Syslog 标准化 ----
  parse_syslog:
    type: remap
    inputs:
      - route_by_source
    source: |
      # 只处理syslog来源
      if .event.provider == "syslog_tcp" || .event.provider == "syslog_udp" {
        # 解析syslog格式
        if !exists(.message) && exists(.) {
          .message = to_string!(.)
        }
        
        # 提取severity
        if exists(.severity) {
          .log.level = downcase(.severity)
        }
        
        # 提取facility
        if exists(.facility) {
          .log.syslog.facility.code = .facility
        }
        
        # 提取hostname
        if exists(.hostname) {
          .host.name = .hostname
        }
        
        # 提取app name
        if exists(.appname) {
          .service.name = .appname
        }
        
        # 提取procid
        if exists(.procid) {
          .process.pid = to_int!(.procid) ?? null
        }
        
        # 提取msgid
        if exists(.msgid) {
          .event.code = .msgid
        }
        
        # 时间戳转换
        if exists(.timestamp) {
          .@timestamp = .timestamp
        }
      }
  
  # ---- 3.3 Filelog 标准化 ----
  parse_filelog:
    type: remap
    inputs:
      - parse_syslog
    source: |
      # 处理filelog来源
      if starts_with(.event.provider, "filelog_") {
        # 尝试JSON解析
        if is_string(.message) {
          parsed, err = parse_json(.message)
          if err == null {
            # 合并解析后的字段
            . = merge(., parsed)
            .event.original = .message
            del(.message)
          }
        }
        
        # 提取日志级别 (常见模式)
        if exists(.message) && match(.message, r'(?i)\b(ERROR|ERR|FATAL|CRITICAL)\b') {
          .log.level = "error"
        } else if exists(.message) && match(.message, r'(?i)\b(WARN|WARNING)\b') {
          .log.level = "warn"
        } else if exists(.message) && match(.message, r'(?i)\b(INFO|INFORMATION)\b') {
          .log.level = "info"
        } else if exists(.message) && match(.message, r'(?i)\b(DEBUG|TRACE)\b') {
          .log.level = "debug"
        } else {
          .log.level = "info"  # 默认
        }
        
        # 添加文件路径信息
        if exists(.file) {
          .log.file.path = .file
        }
      }
  
  # ---- 3.4 Windows Event 标准化 ----
  parse_winevent:
    type: remap
    inputs:
      - parse_filelog
    source: |
      # 处理Windows Event来源
      if starts_with(.event.provider, "windows_") {
        # 提取事件ID
        if exists(.EventID) {
          .event.code = to_string!(.EventID)
          .winlog.event_id = .EventID
        }
        
        # 提取ProviderName
        if exists(.ProviderName) {
          .winlog.provider_name = .ProviderName
        }
        
        # 提取Channel
        if exists(.Channel) {
          .winlog.channel = .Channel
        }
        
        # 提取Level
        if exists(.Level) {
          levels = {
            "1": "critical",
            "2": "error", 
            "3": "warn",
            "4": "info",
            "5": "debug"
          }
          level_str = to_string!(.Level)
          .log.level = get(levels, [level_str]) ?? "info"
          .winlog.level = .Level
        }
        
        # 提取Computer
        if exists(.Computer) {
          .host.name = .Computer
        }
        
        # 提取Message
        if exists(.Message) {
          .message = .Message
        }
        
        # 提取TimeCreated
        if exists(.TimeCreated) {
          .@timestamp = .TimeCreated
        }
        
        # 保留原始XML
        if exists(.Xml) {
          .event.original = .Xml
        }
      }
  
  # ---- 3.5 SQL 数据标准化 ----
  parse_sqllog:
    type: remap
    inputs:
      - parse_winevent
    source: |
      # 处理SQL来源
      if starts_with(.event.provider, "sql_") {
        # SQL查询结果已经是JSON格式
        # 确保时间戳字段存在
        if !exists(.@timestamp) {
          if exists(.created_at) {
            .@timestamp = .created_at
          } else if exists(.timestamp) {
            .@timestamp = .timestamp
          } else {
            .@timestamp = now()
          }
        }
        
        # 设置日志级别 (数据库审计通常是info)
        if !exists(.log.level) {
          .log.level = "info"
        }
        
        # 添加数据库类型标记
        .service.type = "database"
      }
  
  # ---- 3.6 通用富化 ----
  enrich_common:
    type: remap
    inputs:
      - parse_sqllog
    source: |
      # 确保ECS核心字段存在
      if !exists(.@timestamp) {
        .@timestamp = now()
      }
      
      if !exists(.event.kind) {
        .event.kind = "event"
      }
      
      if !exists(.event.category) {
        .event.category = ["host"]
      }
      
      if !exists(.event.type) {
        .event.type = ["info"]
      }
      
      # 添加采集主机信息
      .agent.type = "vector"
      .agent.version = "0.49.0"
      .agent.name = get_hostname!()
      
      # 添加环境标签
      .tags = ["production", "vector-collector"]
      
      # 确保message字段存在
      if !exists(.message) {
        .message = encode_json(.)
      }
  
  # ---- 3.7 采样/过滤 (可选) ----
  filter_debug:
    type: filter
    inputs:
      - enrich_common
    condition: |
      # 过滤掉大量debug日志，保留10%
      if .log.level == "debug" {
        random_int(0, 9) == 0
      } else {
        true
      }

# --------------------------------------------
# 4. Sinks - 输出目标
# --------------------------------------------
sinks:
  # ---- 4.1 输出到 Kafka (推荐) ----
  kafka_all:
    type: kafka
    inputs:
      - filter_debug
    bootstrap_servers: kafka:9092
    topic: |
      # 按数据源路由到不同topic
      "logs-" + .event.dataset
    compression: snappy
    encoding:
      codec: json
    batch:
      max_bytes: 10485760  # 10MB
      timeout_secs: 1
    healthcheck:
      enabled: true
  
  # ---- 4.2 直接输出到 ES (备用) ----
  es_direct:
    type: elasticsearch
    inputs:
      - filter_debug
    endpoints:
      - http://elasticsearch:9200
    api_version: "v8"
    # Data Stream 模式 (ES 9.0.3 推荐)
    data_stream:
      type: logs
      dataset: "{{ event.dataset }}"
      namespace: "default"
    # 批量写入优化
    batch:
      max_bytes: 10485760  # 10MB
      max_events: 1000
      timeout_secs: 1
    compression: gzip
    healthcheck:
      enabled: true
    # 认证 (如果需要)
    # auth:
    #   strategy: basic
    #   user: elastic
    #   password: "${ELASTIC_PASSWORD}"
  
  # ---- 4.3 控制台输出 (调试) ----
  console_debug:
    type: console
    inputs:
      - filter_debug
    target: stdout
    encoding:
      codec: json
    # 调试时启用，生产关闭
    # inputs: []

# --------------------------------------------
# 5. 测试配置
# --------------------------------------------
tests:
  - name: syslog_test
    inputs:
      - insert_at: syslog_tcp
        type: log
        log_fields:
          message: '<34>1 2003-10-11T22:14:15.003Z mymachine.example.com su - ID47 - \'su root\' failed for lonvick on /dev/pts/8'
    outputs:
      - extract_from: enrich_common
        conditions:
          - .log.level == "warn"
          - .host.name == "mymachine.example.com"
```

---

## 3. SQL 抽数脚本示例

```python
#!/usr/bin/env python3
# /opt/vector/scripts/fetch_sql_logs.py
"""
Splunk DB Connect 迁移脚本
支持增量查询和游标管理
"""

import json
import os
import sys
import argparse
from datetime import datetime
import psycopg2  # 或其他数据库驱动

def load_cursor(cursor_file):
    """加载上次查询位置"""
    if os.path.exists(cursor_file):
        with open(cursor_file, 'r') as f:
            return json.load(f)
    return {'last_fetch': '1970-01-01 00:00:00'}

def save_cursor(cursor_file, last_fetch):
    """保存查询位置"""
    os.makedirs(os.path.dirname(cursor_file), exist_ok=True)
    with open(cursor_file, 'w') as f:
        json.dump({'last_fetch': last_fetch}, f)

def fetch_logs(query, cursor_file, db_config):
    """执行增量查询"""
    cursor_data = load_cursor(cursor_file)
    last_fetch = cursor_data['last_fetch']
    
    # 替换查询中的占位符
    formatted_query = query % {'last_fetch': f"'{last_fetch}'"}
    
    conn = psycopg2.connect(**db_config)
    cur = conn.cursor()
    cur.execute(formatted_query)
    
    columns = [desc[0] for desc in cur.description]
    max_timestamp = last_fetch
    
    for row in cur.fetchall():
        record = dict(zip(columns, row))
        # 输出JSON格式供Vector消费
        print(json.dumps(record, default=str))
        
        # 更新时间戳游标
        if 'created_at' in record:
            max_timestamp = max(max_timestamp, str(record['created_at']))
        elif 'timestamp' in record:
            max_timestamp = max(max_timestamp, str(record['timestamp']))
    
    cur.close()
    conn.close()
    
    # 保存游标
    save_cursor(cursor_file, max_timestamp)

if __name__ == '__main__':
    parser = argparse.ArgumentParser()
    parser.add_argument('--query', required=True)
    parser.add_argument('--cursor-file', required=True)
    args = parser.parse_args()
    
    db_config = {
        'host': os.getenv('DB_HOST', 'localhost'),
        'port': os.getenv('DB_PORT', '5432'),
        'database': os.getenv('DB_NAME', 'logs'),
        'user': os.getenv('DB_USER', 'vector'),
        'password': os.getenv('DB_PASSWORD', '')
    }
    
    fetch_logs(args.query, args.cursor_file, db_config)
```

---

## 4. 关键设计决策

### 4.1 为什么SQL用exec source而不是专门的db source？

| 方案 | 优点 | 缺点 |
|------|------|------|
| **exec source + 脚本** (推荐) | 灵活、支持复杂逻辑、增量查询、游标管理 | 需要维护脚本 |
| http source + 外部服务 | 可复用、解耦 | 架构复杂、需要额外服务 |
| 原生db source (如果存在) | 简单 | Vector没有内置db source |

**推荐原因**：Splunk DB Connect的核心是"定时执行SQL查询+增量拉取"，用exec source+Python脚本可以完全复刻这个逻辑，且更灵活。

### 4.2 配置拆分策略

虽然整合到一个文件是合理的，但可以按以下方式组织：

```
/etc/vector/
├── vector.yaml              # 主配置文件 (include其他文件)
├── sources/
│   ├── syslog.yaml
│   ├── filelog.yaml
│   ├── windows_event.yaml
│   └── sql_connect.yaml
├── transforms/
│   ├── ecs_normalize.yaml
│   └── enrichment.yaml
└── sinks/
    ├── kafka.yaml
    └── elasticsearch.yaml
```

**主配置使用include**：
```yaml
# vector.yaml
includes:
  - sources/*.yaml
  - transforms/*.yaml
  - sinks/*.yaml
```

### 4.3 性能优化建议

| 优化项 | 配置 | 说明 |
|--------|------|------|
| 批量写入 | `batch.max_bytes: 10MB` | 减少网络往返 |
| 压缩 | `compression: snappy/gzip` | 节省带宽 |
| 多worker | `request.concurrency: adaptive` | 自适应并发 |
| 缓冲区 | `buffer.type: disk` | 防止数据丢失 |

---

## 5. 监控与运维

```yaml
# 启用Vector API用于监控
api:
  enabled: true
  address: 0.0.0.0:8686
  playground: false  # 生产关闭

# Prometheus指标导出
sources:
  vector_metrics:
    type: internal_metrics
    scrape_interval_secs: 60

sinks:
  prometheus_exporter:
    type: prometheus_exporter
    inputs: [vector_metrics]
    address: 0.0.0.0:9598
```

---

## 6. 总结

✅ **整合到一个配置文件完全合理**
- 统一管理、资源共享、一致处理
- 减少运维复杂度

✅ **SQL抽数方案**
- 使用exec source + 自定义脚本
- 支持增量查询和游标管理
- 完全复刻Splunk DB Connect功能

✅ **标准化流程**
- 所有数据源 → ECS格式
- 统一字段命名和处理逻辑
- 便于后续分析和可视化
