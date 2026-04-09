# 智普模型配置记录

## 配置时间
2026-04-10 04:18

## API Key
已配置到 `openclaw.json` 的 `auth.profiles.zhipu:default.apiKey`

## 配置的模型

| 模型ID | 名称 | 别名 | 用途 |
|--------|------|------|------|
| glm-4 | GLM-4 | GLM4 | 主力模型 |
| glm-4-flash | GLM-4-Flash | GLM4Flash | 便宜快速，用于自主学习 |
| glm-4-air | GLM-4-Air | GLM4Air | 平衡选择 |

## 配置详情

```json
{
  "providers": {
    "zhipu": {
      "baseUrl": "https://open.bigmodel.cn/api/paas/v4",
      "api": "openai-completions",
      "models": [...]
    }
  },
  "auth": {
    "profiles": {
      "zhipu:default": {
        "provider": "zhipu",
        "mode": "api_key",
        "apiKey": "10303125e45a44aa89fe2ec387cf232b.1RXrblaJypeVuDhI"
      }
    }
  }
}
```

## 使用方式

### 命令行使用
```bash
# 使用智普模型
openclaw ask --model zhipu/glm-4 "问题"

# 使用便宜的flash模型
openclaw ask --model zhipu/glm-4-flash "问题"
```

### 会话中使用
```
/model zhipu/glm-4
```

## 自主学习配置

在 `AGENTS.md` 中配置使用 `glm-4-flash` 进行自主学习：
- 便宜：约0.001元/千token
- 快速：响应速度快
- 适合：文档阅读、知识整理、学习笔记

## 待验证

- [ ] 测试智普模型是否正常工作
- [ ] 验证API Key权限
- [ ] 测试自主学习流程

---

*配置者: 🦐 主人的舔虾*
