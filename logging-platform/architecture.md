# 统一日志平台架构设计 (8T/日)

## 版本锁定
| 组件 | 版本 | 备注 |
|------|------|------|
| OTel Collector Contrib | 0.144.0 | 包含 Kafka exporter |
| Kafka | 3.6+ | 消息队列 |
| Vector | 0.49.0 | 日志处理引擎 |
| Elasticsearch | 9.0.3 | 存储 + Data Streams |

---

## 架构图

```
┌─────────────────┐     ┌─────────────────────────┐     ┌─────────────┐
│   Applications  │────▶│  OTel Collector Contrib │────▶│    Kafka    │
│  (K8s DaemonSet)│     │  (Gateway Deployment)   │     │  (50分区)   │
└─────────────────┘     └─────────────────────────┘     └──────┬──────┘
                                                               │
                                                               ▼
┌─────────────────┐     ┌─────────────────────────┐     ┌─────────────┐
│   Kibana/Grafana │◀────│  Elasticsearch 9.0.3    │◀────│   Vector    │
│   (可视化)       │     │  (Data Streams + ILM)   │     │  (K8s)      │
└─────────────────┘     └─────────────────────────┘     └─────────────┘
```

---

## 关键设计决策

### 1. ES Data Streams vs Index
**选择: Data Streams** ✅

原因:
- ES 9.x 主推，专为时序数据优化
- 自动 rollover，无需手动管理索引
- 内置 ILM 支持
- 更好的压缩和存储效率
- 写操作只能到最新 backing index，避免并发问题

Backing index 命名: `.ds-logs-generic-2026.04.10-000001`

### 2. 存储分层策略 (无温节点)

| 阶段 | 天数 | 存储类型 | 配置 |
|------|------|----------|------|
| Hot | 0-7天 | SSD | 高性能，可读写 |
| Hot | 7-30天 | SSD | 只读，forcemerge |
| Cold | 30-180天 | 廉价存储/对象存储 | Searchable Snapshot |
| Delete | 180天+ | - | 自动删除 |

**为什么无温节点?**
- 温节点定位模糊（比热慢、比冷快）
- 现代 SSD 成本下降，冷热直接跳更经济
- 简化架构，减少运维复杂度

### 3. 压缩策略

| 环节 | 压缩方式 | 预期压缩比 |
|------|----------|-----------|
| Kafka Producer | zstd / snappy | 3-5x |
| Kafka Consumer | 自动解压 | - |
| Vector -> ES | gzip | 5-10x |
| ES 存储 | best_compression codec | 10-20x |

**总压缩比预期: 50-100x** (原始日志 -> ES 存储)

---

## 容量规划

### 数据量估算
```
8TB/日 = 92MB/s 平均
峰值系数 4x = 368MB/s
考虑冗余 2x = 736MB/s (Kafka 写入)
```

### Kafka 配置
```yaml
分区数: 50-100 (根据下游并发度)
副本因子: 3
Retention: 3天 (约 24TB 磁盘)
Segment: 1GB
压缩: zstd (最佳压缩比)
```

### Vector (K8s)
```yaml
Replicas: 15-20
CPU: 2 core / pod
Memory: 4GB / pod
并发: 每个 pod 消费 3-5 个分区
```

### Elasticsearch
```yaml
# Master 节点 (3个)
- 4C8G, 不存数据

# Hot Data 节点 (8-10个)
- 16C64G
- SSD 2TB x 2 / 节点
- 总容量: 32-40TB SSD

# Cold 节点 (可选，如果用 Searchable Snapshots 可省略)
# 或用对象存储 (S3/OSS) 存储冷数据
```

---

## 配置文件

### 1. OTel Collector Contrib 0.144.0

```yaml
# otel-collector-config.yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
        max_recv_msg_size_mib: 64
      http:
        endpoint: 0.0.0.0:4318
        
  # 直接接收文件日志（可选）
  filelog:
    include:
      - /var/log/containers/*.log
    exclude:
      - /var/log/containers/*_otel-collector_*.log
    start_at: beginning
    operators:
      - type: json_parser
        timestamp:
          parse_from: attributes.time
          layout: '%Y-%m-%dT%H:%M:%S.%fZ'

processors:
  batch:
    timeout: 1s
    send_batch_size: 1024
    send_batch_max_size: 2048
    
  memory_limiter:
    limit_mib: 4000
    spike_limit_mib: 800
    
  resource:
    attributes:
      - key: cluster
        value: production
        action: upsert
      - key: environment
        value: prod
        action: upsert

exporters:
  kafka:
    brokers:
      - kafka-0.kafka:9092
      - kafka-1.kafka:9092
      - kafka-2.kafka:9092
    topic: logs-raw
    encoding: otlp_proto
    producer:
      max_message_bytes: 10000000  # 10MB
      compression: zstd            # 最佳压缩
      batch:
        size: 1000
        bytes: 1000000
        timeout: 1s
    timeout: 10s
    sending_queue:
      enabled: true
      num_consumers: 10
      queue_size: 1000
    retry_on_failure:
      enabled: true
      initial_interval: 1s
      max_interval: 30s
      max_elapsed_time: 300s

service:
  pipelines:
    logs:
      receivers: [otlp, filelog]
      processors: [memory_limiter, resource, batch]
      exporters: [kafka]
  
  telemetry:
    logs:
      level: info
    metrics:
      level: detailed
```

### 2. Vector 0.49.0 (Kafka Consumer)

```yaml
# vector.yaml
api:
  enabled: true
  address: 0.0.0.0:8686

sources:
  kafka_logs:
    type: kafka
    bootstrap_servers: "kafka-0.kafka:9092,kafka-1.kafka:9092,kafka-2.kafka:9092"
    group_id: vector-logs-consumers
    topics: 
      - logs-raw
    # 关键：批量拉取提升吞吐
    fetch_min_bytes: 1048576      # 1MB
    fetch_wait_max_ms: 500
    # 解码 OTel 格式
    decoding:
      codec: bytes

transforms:
  # 解析 OTel protobuf 格式
  parse_otel:
    type: remap
    inputs: ["kafka_logs"]
    source: |
      # 解析 protobuf 或 JSON
      # 这里假设经过处理后是 JSON
      . = parse_json!(string!(.message))
      
      # 确保有 @timestamp 字段 (ES Data Stream 必需)
      if !exists(."@timestamp") {
        ."@timestamp" = now()
      }
      
      # 字段裁剪 - 减少存储
      del(.debug)
      del(.trace_id)  # 如果不需要追踪
      del(.span_id)
      
      # 添加元数据
      .source = "vector"
      .processed_at = now()

  # 日志级别过滤 (可选)
  filter_logs:
    type: filter
    inputs: ["parse_otel"]
    condition: |
      .severity_number != null && .severity_number <= 9  # 只保留 ERROR 及以上

sinks:
  # ES Data Stream 配置
  elasticsearch:
    type: elasticsearch
    inputs: ["parse_otel"]  # 或 filter_logs
    endpoints:
      - http://es-hot-0:9200
      - http://es-hot-1:9200
      - http://es-hot-2:9200
    
    # Data Stream 配置 (ES 9.x 推荐)
    data_stream:
      type: logs
      dataset: generic
      namespace: production
    
    # 认证
    auth:
      strategy: basic
      user: "${ES_USER}"
      password: "${ES_PASSWORD}"
    
    # 批量写入优化
    batch:
      max_bytes: 10485760      # 10MB
      max_events: 1000
      timeout_secs: 5
    
    # 压缩
    compression: gzip
    
    # 重试策略
    request:
      timeout_secs: 30
      retry_initial_backoff_secs: 1
      retry_max_duration_secs: 60
    
    # TLS (生产环境启用)
    tls:
      verify_certificate: true
    
    # 健康检查
    healthcheck:
      enabled: true

  # 可选：输出到控制台调试
  console:
    type: console
    inputs: ["parse_otel"]
    encoding:
      codec: json
      json:
        pretty: true
```

### 3. Elasticsearch 9.0.3 Data Stream + ILM

```json
// 1. 创建 ILM Policy (热7-30天，冷180天)
PUT _ilm/policy/logs-lifecycle-policy
{
  "policy": {
    "phases": {
      "hot": {
        "min_age": "0ms",
        "actions": {
          "set_priority": {
            "priority": 100
          },
          "rollover": {
            "max_primary_shard_size": "50gb",
            "max_age": "1d",
            "max_docs": 100000000
          },
          "forcemerge": {
            "max_num_segments": 1,
            "index_codec": "best_compression"
          }
        }
      },
      "cold": {
        "min_age": "30d",
        "actions": {
          "set_priority": {
            "priority": 0
          },
          "searchable_snapshot": {
            "snapshot_repository": "s3_repository",
            "force_merge_index": true
          },
          "allocate": {
            "require": {
              "data": "cold"
            }
          }
        }
      },
      "delete": {
        "min_age": "180d",
        "actions": {
          "delete": {}
        }
      }
    }
  }
}

// 2. 创建 Index Template (Data Stream 用)
PUT _index_template/logs-generic-template
{
  "index_patterns": ["logs-generic-*"],
  "data_stream": {},
  "template": {
    "settings": {
      "index.lifecycle.name": "logs-lifecycle-policy",
      "index.lifecycle.rollover_alias": "logs-generic",
      "index.codec": "best_compression",
      "index.number_of_shards": 1,
      "index.number_of_replicas": 1,
      "index.refresh_interval": "5s",
      "index.mapping.total_fields.limit": 10000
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
        "@timestamp": {
          "type": "date"
        },
        "message": {
          "type": "text",
          "norms": false
        },
        "severity_text": {
          "type": "keyword"
        },
        "severity_number": {
          "type": "integer"
        },
        "source": {
          "type": "keyword"
        },
        "cluster": {
          "type": "keyword"
        },
        "environment": {
          "type": "keyword"
        }
      }
    }
  },
  "priority": 500
}

// 3. 创建 Data Stream
PUT _data_stream/logs-generic-production
```

### 4. K8s Vector Deployment

```yaml
# vector-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: vector-processor
  namespace: observability
spec:
  replicas: 15
  selector:
    matchLabels:
      app: vector-processor
  template:
    metadata:
      labels:
        app: vector-processor
    spec:
      containers:
      - name: vector
        image: timberio/vector:0.49.0-distroless-libc
        args:
          - --config
          - /etc/vector/vector.yaml
        resources:
          requests:
            memory: "2Gi"
            cpu: "1000m"
          limits:
            memory: "4Gi"
            cpu: "2000m"
        env:
        - name: ES_USER
          valueFrom:
            secretKeyRef:
              name: es-credentials
              key: username
        - name: ES_PASSWORD
          valueFrom:
            secretKeyRef:
              name: es-credentials
              key: password
        volumeMounts:
        - name: config
          mountPath: /etc/vector
          readOnly: true
        - name: data
          mountPath: /var/lib/vector
        livenessProbe:
          httpGet:
            path: /health
            port: 8686
          initialDelaySeconds: 10
          periodSeconds: 30
        readinessProbe:
          httpGet:
            path: /health
            port: 8686
          initialDelaySeconds: 5
          periodSeconds: 10
      volumes:
      - name: config
        configMap:
          name: vector-config
      - name: data
        emptyDir: {}
---
# HPA 自动扩缩容
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: vector-processor-hpa
  namespace: observability
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: vector-processor
  minReplicas: 10
  maxReplicas: 30
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 60
      policies:
      - type: Percent
        value: 100
        periodSeconds: 60
    scaleDown:
      stabilizationWindowSeconds: 300
      policies:
      - type: Percent
        value: 10
        periodSeconds: 60
```

---

## 监控指标

### 关键指标

| 组件 | 指标 | 告警阈值 |
|------|------|----------|
| OTel Collector | kafka_exporter_queue_size | > 1000 |
| Kafka | consumer_lag | > 10000 |
| Vector | component_received_events_total | 监控趋势 |
| Vector | component_sent_events_total | 对比接收 |
| ES | indexing_rate | 监控趋势 |
| ES | disk_usage | > 80% |

### Vector 监控配置

```yaml
# 在 vector.yaml 中添加
sources:
  vector_metrics:
    type: internal_metrics
    scrape_interval_secs: 15

sinks:
  prometheus:
    type: prometheus_exporter
    inputs: ["vector_metrics"]
    address: 0.0.0.0:9090
```

---

## 性能优化清单

- [ ] Kafka 分区数 >= 消费者数
- [ ] Vector batch 大小 10MB+
- [ ] ES refresh_interval 5s (非实时场景可调大)
- [ ] ES forcemerge 到 1 segment
- [ ] ES best_compression codec
- [ ] 禁用不需要的字段 (all, _source 压缩)
- [ ] 使用 Data Streams 自动 rollover
- [ ] 配置 Searchable Snapshots 节省冷存储成本

---

## 故障处理

| 场景 | 处理 |
|------|------|
| Kafka Lag 过高 | 扩容 Vector Pod |
| ES 写入拒绝 | 降低 Vector batch 频率，扩容 ES |
| 磁盘不足 | 调整 ILM 删除策略，扩容存储 |
| 数据丢失 | 检查 Kafka retention，Vector 磁盘缓冲 |

---

*Generated by 主人的舔虾 🦐*
*学习记录时间: 2026-04-10*
