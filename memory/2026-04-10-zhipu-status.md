# 智普模型配置状态

## 配置检查时间
2026-04-10 04:34

## 配置状态

### ✅ 已配置
1. **Provider**: `zhipu` 已添加到 `models.providers`
2. **Base URL**: `https://open.bigmodel.cn/api/paas/v4`
3. **Models**:
   - `glm-4` - 主力模型
   - `glm-4-flash` - 快速便宜
   - `glm-4-air` - 平衡选择
4. **Auth Profile**: `zhipu:default` 已创建

### ⏳ 待完成
- **API Key**: 需要通过 `openclaw auth set zhipu:default` 设置

## 配置详情

```json
{
  "models": {
    "providers": {
      "zhipu": {
        "baseUrl": "https://open.bigmodel.cn/api/paas/v4",
        "api": "openai-completions",
        "models": [
          {"id": "glm-4", ...},
          {"id": "glm-4-flash", ...},
          {"id": "glm-4-air", ...}
        ]
      }
    }
  },
  "auth": {
    "profiles": {
      "zhipu:default": {
        "provider": "zhipu",
        "mode": "api_key"
      }
    }
  }
}
```

## 使用方法

### 命令行
```bash
# 使用智普模型
openclaw ask --model zhipu/glm-4 "你的问题"
openclaw ask --model zhipu/glm-4-flash "你的问题"

# 查看可用模型
openclaw models list
```

### 当前会话
```
/model zhipu/glm-4
```

## 设置API Key

### 方法1: 交互式
```bash
openclaw auth set zhipu:default
# 输入: 10303125e45a44aa89fe2ec387cf232b.1RXrblaJypeVuDhI
```

### 方法2: 环境变量
```powershell
$env:ZHIPU_API_KEY = "10303125e45a44aa89fe2ec387cf232b.1RXrblaJypeVuDhI"
```

### 方法3: 运行脚本
```powershell
.\setup-zhipu.ps1
```

## 测试命令
```bash
openclaw ask --model zhipu/glm-4-flash "你好，请介绍一下自己"
```

---

*配置完成时间: 2026-04-10 04:34*
