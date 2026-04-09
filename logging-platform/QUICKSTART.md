# 统一日志平台快速部署指南

## 架构概览

```
Syslog ──┐
Filelog ─┼─▶ OTel Collector 0.144.0 ──▶ Kafka ──▶ Vector 0.49.0 ──▶ ES 9.0.3 Data Stream
WinEvent ┤                                      (统一 Schema)
SQL ──────┘
```

---

## 1. 部署 Elasticsearch 9.0.3

### 创建 Data Stream + ILM

```bash
# 创建 ILM Policy (热7-30天，冷180天)
curl -X PUT "localhost:9200/_ilm/policy/logs-lifecycle-policy" -H 'Content-Type: application/json' -d'
{
  "policy": {
    "phases": {
      "hot": {
        "min_age": "0ms",
        "actions": {
          "set_priority": { "priority": 100 },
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
          "set_priority": { "priority": 0 },
          "allocate": {
            "require": { "data": "cold" }
          }
        }
      },
      "delete": {
        "min_age": "180d",
        "actions": { "delete": {} }
      }
    }
  }
}'

# 创建 Index Template
curl -X PUT "localhost:9200/_index_template/logs-unified-template" -H 'Content-Type: application/json' -d'
{
  "index_patterns": ["logs-unified-*"],
  "data_stream": {},
  "template": {
    "settings": {
      "index.lifecycle.name": "logs-lifecycle-policy",
      "index.codec": "best_compression",
      "index.number_of_shards": 1,
      "index.number_of_replicas": 1,
      "index.refresh_interval": "5s"
    },
    "mappings": {
      "dynamic_templates": [
        {
          "strings_as_keywords": {
            "match_mapping_type": "string",
            "mapping": { "type": "keyword", "ignore_above": 1024 }
          }
        }
      ],
      "properties": {
        "@timestamp": { "type": "date" },
        "message": { "type": "text", "norms": false },
        "log.level": { "type": "keyword" },
        "event.provider": { "type": "keyword" },
        "event.category": { "type": "keyword" },
        "host.name": { "type": "keyword" },
        "service.name": { "type": "keyword" },
        "labels": { "type": "object" }
      }
    }
  },
  "priority": 500
}'

# 创建 Data Stream
curl -X PUT "localhost:9200/_data_stream/logs-unified-production"
```

---

## 2. 部署 Kafka

```bash
# 使用 Strimzi Operator (推荐)
kubectl apply -f 'https://strimzi.io/install/latest?namespace=kafka'

# 创建 Kafka 集群
kubectl apply -f - <<EOF
apiVersion: kafka.strimzi.io/v1beta2
kind: Kafka
metadata:
  name: kafka
  namespace: kafka
spec:
  kafka:
    version: 3.6.0
    replicas: 3
    listeners:
      - name: plain
        port: 9092
        type: internal
        tls: false
    config:
      offsets.topic.replication.factor: 3
      transaction.state.log.replication.factor: 3
      transaction.state.log.min.isr: 2
      default.replication.factor: 3
      min.insync.replicas: 2
      num.partitions: 50
      log.retention.hours: 72
      log.segment.bytes: 1073741824
      log.retention.check.interval.ms: 300000
    storage:
      type: persistent-claim
      size: 500Gi
      class: fast-ssd
  zookeeper:
    replicas: 3
    storage:
      type: persistent-claim
      size: 50Gi
EOF

# 创建 Topic
kubectl apply -f - <<EOF
apiVersion: kafka.strimzi.io/v1beta2
kind: KafkaTopic
metadata:
  name: logs-unified
  namespace: kafka
  labels:
    strimzi.io/cluster: kafka
spec:
  partitions: 50
  replicas: 3
  config:
    retention.ms: 259200000  # 3天
    compression.type: zstd
EOF
```

---

## 3. 部署 OTel Collector

```bash
# 使用 Helm
helm repo add open-telemetry https://open-telemetry.github.io/opentelemetry-helm-charts

# 创建 ConfigMap
kubectl create configmap otel-collector-config \
  --from-file=otel-collector-config.yaml \
  -n observability

# 部署 Collector
helm install otel-collector open-telemetry/opentelemetry-collector \
  --namespace observability \
  --set image.repository=otel/opentelemetry-collector-contrib \
  --set image.tag=0.144.0 \
  --set configMap.create=false \
  --set configMap.name=otel-collector-config \
  --set replicaCount=3
```

---

## 4. 部署 Vector

```bash
# 创建 ConfigMap
kubectl create configmap vector-config \
  --from-file=vector-config.yaml \
  -n observability

# 创建 Secret
kubectl create secret generic es-credentials \
  --from-literal=ES_USER=elastic \
  --from-literal=ES_PASSWORD=your-password \
  --from-literal=ES_ENDPOINT=http://es-hot:9200 \
  --from-literal=KAFKA_BROKERS=kafka-0:9092,kafka-1:9092,kafka-2:9092 \
  -n observability

# 部署 Vector
kubectl apply -f - <<EOF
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
        args: ["--config", "/etc/vector/vector.yaml"]
        resources:
          requests:
            memory: "2Gi"
            cpu: "1000m"
          limits:
            memory: "4Gi"
            cpu: "2000m"
        envFrom:
        - secretRef:
            name: es-credentials
        volumeMounts:
        - name: config
          mountPath: /etc/vector
        - name: data
          mountPath: /var/lib/vector
        ports:
        - containerPort: 8686
          name: api
        - containerPort: 9090
          name: metrics
        livenessProbe:
          httpGet:
            path: /health
            port: 8686
          initialDelaySeconds: 10
          periodSeconds: 30
      volumes:
      - name: config
        configMap:
          name: vector-config
      - name: data
        emptyDir:
          sizeLimit: 10Gi
---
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
EOF
```

---

## 5. 配置数据源

### Syslog 转发到 OTel

```bash
# 在 Vector (作为 Syslog 接收器) 配置
# 或使用 rsyslog 转发

echo '*.* @@otel-collector:54526' >> /etc/rsyslog.conf
systemctl restart rsyslog
```

### File Log 采集

OTel Collector 已配置自动采集：
- `/var/log/containers/*.log`
- `/var/log/pods/*/*/*.log`
- `/app/logs/*.log`

### Windows Event Log

OTel Collector 在 Windows 节点上自动采集 Security/System/Application 日志。

### SQL 抽数

```bash
# 使用脚本定期抽取，写入文件
# 示例：MySQL 慢查询
mysql -e "SELECT * FROM mysql.slow_log WHERE start_time > NOW() - INTERVAL 5 MINUTE" \
  | jq -c '{query_time: .start_time, query: .sql_text, duration: .query_time}' \
  >> /var/log/sqlextract/mysql-slow.json

# OTel Collector 自动采集 /var/log/sqlextract/*.json
```

---

## 6. 验证部署

```bash
# 检查 Kafka 消费
cd /opt/kafka
bin/kafka-console-consumer.sh --topic logs-unified --from-beginning

# 检查 ES Data Stream
curl "localhost:9200/_data_stream/logs-unified-production"

# 检查文档数
curl "localhost:9200/logs-unified-production/_count"

# 查看最近日志
curl "localhost:9200/logs-unified-production/_search?sort=@timestamp:desc&size=10"

# 查看 Vector 指标
curl vector-processor:9090/metrics
```

---

## 7. Kibana 索引模式

```
# 创建 Data View (Kibana 8.x+)
Stack Management > Data Views > Create Data View

Index pattern: logs-unified-*
Timestamp field: @timestamp
```

---

## 8. 监控告警

### 关键指标

| 指标 | 告警阈值 |
|------|----------|
| kafka_consumer_lag | > 10000 |
| vector_processed_events_total | 监控趋势 |
| elasticsearch_indices_indexing_rate | 监控趋势 |
| elasticsearch_cluster_health_status | != green |

### Vector 告警规则 (Prometheus)

```yaml
groups:
- name: logging-platform
  rules:
  - alert: HighKafkaLag
    expr: kafka_consumer_lag_sum > 10000
    for: 5m
    labels:
      severity: warning
    annotations:
      summary: "Kafka consumer lag is high"
      
  - alert: VectorProcessingErrors
    expr: rate(vector_component_errors_total[5m]) > 0
    for: 5m
    labels:
      severity: critical
```

---

## 故障排查

### 问题：Kafka Lag 过高
```bash
# 扩容 Vector
kubectl scale deployment vector-processor --replicas=20

# 或增加 Kafka 分区
kubectl patch kafkatopic logs-unified --type merge -p '{"spec":{"partitions":100}}'
```

### 问题：ES 写入拒绝
```bash
# 检查 ES 集群状态
curl "localhost:9200/_cluster/health"

# 降低 Vector 批量大小
# 修改 vector-config.yaml batch.max_bytes: 5242880
```

### 问题：数据丢失
```bash
# 检查 Kafka retention
cd /opt/kafka
bin/kafka-configs.sh --describe --topic logs-unified

# 检查 Vector 磁盘缓冲
du -sh /var/lib/vector
```

---

## 文件清单

| 文件 | 说明 |
|------|------|
| `architecture.md` | 完整架构设计 |
| `unified-schema.md` | 统一数据格式规范 |
| `otel-collector-config.yaml` | OTel Collector 配置 |
| `vector-config.yaml` | Vector 配置 |
| `QUICKSTART.md` | 本快速部署指南 |

---

*Generated by 主人的舔虾 🦐*
