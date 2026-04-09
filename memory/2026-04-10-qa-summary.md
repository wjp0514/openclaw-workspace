# 2026-04-10 问题解答总结

## 主人大大的问题

> syslog已经在vector做了tcp，udp端口开放了，不需要再otelcol-contrib体现，然后filelog，wineventlog，sql抽数（splunk原先的dbconnect 的inputs和outputs迁移过来，应该怎么采集？）这几个都整合再一个配置文件里面你觉得合理吗？

---

## 回答：✅ 完全合理，且推荐这样做

### 1. Syslog已在Vector开放端口 → 不需要otelcol-contrib

**正确决策**！Vector直接接收syslog比经过otelcol-contrib更高效：
```yaml
sources:
  syslog_tcp:
    type: syslog
    address: 0.0.0.0:514
    mode: tcp
  
  syslog_udp:
    type: syslog
    address: 0.0.0.0:514
    mode: udp
```

避免多跳带来的延迟和复杂性。

---

### 2. 多源合一配置的优势

| 优势 | 说明 |
|------|------|
| **统一管理** | 一个文件管所有采集源，运维简单 |
| **资源共享** | 共享transforms、sinks、enrichment逻辑 |
| **一致处理** | 所有数据源走相同的清洗/标准化流程 → ECS |
| **减少开销** | 一个Vector进程 vs 多个进程 |
| **原子更新** | 配置变更一次性生效 |

---

### 3. SQL抽数方案 (Splunk DB Connect迁移)

**推荐方案**: Vector `exec` source + 自定义Python脚本

```yaml
sources:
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
```

**脚本核心功能**:
- 定时执行SQL查询
- 增量拉取 (基于时间戳游标)
- 输出JSON供Vector消费
- 保存游标位置到文件

完全复刻Splunk DB Connect的inputs功能。

---

### 4. 推荐配置结构

```yaml
# ============================================
# 1. Sources - 所有采集源
# ============================================
sources:
  syslog_tcp/udp:    # 已在Vector开放端口
  filelog_app:       # 应用日志
  filelog_nginx:     # Nginx日志
  windows_security:  # Windows安全日志
  windows_system:    # Windows系统日志
  sql_audit_logs:    # SQL审计日志
  sql_user_activity: # SQL用户活动

# ============================================
# 2. Transforms - 统一标准化
# ============================================
transforms:
  route_by_source:   # 按源路由标记
  parse_syslog:      # Syslog → ECS
  parse_filelog:     # Filelog → ECS
  parse_winevent:    # Windows → ECS
  parse_sqllog:      # SQL → ECS
  enrich_common:     # 通用富化

# ============================================
# 3. Sinks - 输出到Kafka/ES
# ============================================
sinks:
  kafka_all:         # 主输出: Kafka
  es_direct:         # 备用: 直接ES
```

---

### 5. 关键设计原则

1. **统一数据模型**: 所有数据源最终都映射到ECS格式
2. **分层处理**: Source → Transform → Sink 清晰分层
3. **标准化字段**: `@timestamp`, `message`, `log.level`, `host.name`, `service.name`
4. **可扩展**: 新增数据源只需添加source + 对应的parse transform

---

## 参考文档

- 详细配置: `memory/2026-04-10-vector-config-best-practices.md`
- 数据模型: `memory/2026-04-10-data-model-learning.md`
- 长期记忆: `MEMORY.md`

---

*回答者: 🦐 主人的舔虾*
*时间: 2026-04-10*
