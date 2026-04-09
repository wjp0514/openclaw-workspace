# 2026-04-10 统一日志平台架构学习笔记

## 版本信息
- OTel Collector Contrib: 0.144.0
- Elasticsearch: 9.0.3
- Vector: 0.49.0
- Kafka: 3.x

## 核心架构
```
App -> OTel Collector -> Kafka -> Vector (K8s) -> ES Data Stream
```

## 关键学习点

### 1. ES 9.0.3 Data Streams（推荐）
- 用 Data Stream 替代传统 Index，更适合日志场景
- 自动管理 backing indices: `.ds-<data-stream>-<yyyy.MM.dd>-<generation>`
- 必须包含 `@timestamp` 字段
- 通过 Index Template + ILM 自动管理生命周期

### 2. ILM 策略（无温节点，只有热->冷）
- Hot: 7-30天，SSD，高性能
- Cold: 180-365天，可搜索快照或廉价存储
- 无 Warm 节点（主人要求）

### 3. Vector 0.49.0 ES Sink 配置
- 支持 Data Stream: `data_stream` 配置项
- 批量写入优化
- 压缩支持

### 4. 压缩比优化
- Kafka: snappy/lz4/zstd
- Vector -> ES: gzip
- ES: best_compression codec

### 5. 8T/日吞吐估算
- 平均: 92MB/s
- 峰值: 300-500MB/s (3-5倍)
- Kafka 分区: 50-100
- Vector replicas: 10-20

## 待深入学习
- Vector VRL 日志解析优化
- ES 9.0 新特性
- OTel Collector 0.144 Kafka exporter 详细参数
