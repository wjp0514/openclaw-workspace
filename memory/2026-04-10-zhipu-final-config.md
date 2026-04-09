# 智普模型最终配置

## 配置时间
2026-04-10 04:42

## 版本
OpenClaw 2026.4.9

## 配置说明

根据OpenClaw 2026.4.9的配置规范，`api_key`模式的auth profile支持`key`字段。

## 当前配置

```json
{
  "auth": {
    "profiles": {
      "zhipu:default": {
        "provider": "zhipu",
        "mode": "api_key",
        "key": "10303125e45a44aa89fe2ec387cf232b.1RXrblaJypeVuDhI"
      }
    }
  }
}
```

## 可用模型

| 模型 | 命令 |
|------|------|
| GLM-4 | `openclaw ask --model zhipu/glm-4 "问题"` |
| GLM-4-Flash | `openclaw ask --model zhipu/glm-4-flash "问题"` |
| GLM-4-Air | `openclaw ask --model zhipu/glm-4-air "问题"` |

## 测试命令

```bash
# 测试智普模型
openclaw ask --model zhipu/glm-4-flash "你好，请介绍一下自己"

# 查看模型状态
openclaw models status --probe

# 验证配置
openclaw doctor
```

## 配置状态

- ✅ Provider: zhipu
- ✅ Base URL: https://open.bigmodel.cn/api/paas/v4
- ✅ Models: glm-4, glm-4-flash, glm-4-air
- ✅ Auth Profile: zhipu:default
- ✅ API Key: 已配置

---

*配置完成: 2026-04-10 04:42*
