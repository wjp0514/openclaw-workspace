# Vector Kafka 批量解析 - 自主学习笔记

## 学习目标
理解OTel Collector批量发送 → Vector消费时的正确处理流程

## 关键问题
1. OTel Collector的Kafka Exporter发送格式是什么？
2. Vector Kafka Source如何处理批量消息？
3. VRL如何解析批量JSON数据？

## 初步理论分析

### OTel Collector Kafka Exporter
根据OTel规范，Kafka Exporter通常：
- 将多条日志打包成一个OTLP批处理请求
- 序列化为Protobuf或JSON格式
- 作为单条Kafka消息发送

### Vector Kafka Source
Vector的kafka source：
- 消费单条Kafka消息
- 消息内容可能是批量数据
- 需要在transform中解包

### 可能的处理方案

#### 方案1: 如果消息是JSON数组
```yaml
transforms:
  unpack_batch:
    type: remap
    inputs: [kafka_source]
    source: |
      # 解析JSON数组
      batch = parse_json!(.message)
      if is_array(batch) {
        # 需要展开数组 - 但VRL不直接支持展开
        # 可能需要使用lua transform或其他方式
      }
```

#### 方案2: 使用lua transform展开
```yaml
transforms:
  unpack_batch:
    type: lua
    inputs: [kafka_source]
    version: "2"
    hooks:
      process: |
        function (event, emit)
          local batch = cjson.decode(event.log.message)
          if type(batch) == "table" and #batch > 0 then
            for i, record in ipairs(batch) do
              emit({log = record})
            end
          else
            emit(event)
          end
        end
```

#### 方案3: 配置OTel Collector不批量发送
在OTel Collector中配置：
```yaml
exporters:
  kafka:
    protocol_version: 2.0.0
    # 设置较小的batch size
    sending_queue:
      queue_size: 10
```

## 需要验证的问题

1. OTel Collector Kafka Exporter默认是否批量发送？
2. 批量发送时的消息格式是什么？
3. Vector是否有原生的批量展开支持？
4. 性能影响如何？

## 建议的验证步骤

1. 配置OTel Collector发送测试数据到Kafka
2. 使用kafka-console-consumer查看消息格式
3. 根据实际格式配置Vector解析
4. 性能测试对比不同方案

## 结论

**需要实际测试验证**，目前只是理论分析。

推荐先查看Kafka中的实际消息格式，再决定解析方案。

---

*学习状态: 理论分析完成，待实际验证*
*模型: glm-4-flash (自主学习)*
