# 智普模型配置验证报告

## 验证时间
2026-04-10 04:45

## 配置文件检查

### ✅ 已配置的模型 Providers

```json
{
  "models": {
    "providers": {
      "moonshot": { ... },
      "zhipu": {
        "baseUrl": "https://open.bigmodel.cn/api/paas/v4",
        "api": "openai-completions",
        "models": [
          {"id": "glm-4", "name": "GLM-4", ...},
          {"id": "glm-4-flash", "name": "GLM-4-Flash", ...},
          {"id": "glm-4-air", "name": "GLM-4-Air", ...}
        ]
      }
    }
  }
}
```

### ✅ 已配置的 Auth Profile

```json
{
  "auth": {
    "profiles": {
      "moonshot:default": {
        "provider": "moonshot",
        "mode": "api_key"
      },
      "zhipu:default": {
        "provider": "zhipu",
        "mode": "api_key",
        "key": "10303125e45a44aa89fe2ec387cf232b.1RXrblaJypeVuDhI"
      }
    }
  }
}
```

## 问题分析

### Gateway状态
- ❌ Gateway持续崩溃 (SIGKILL)
- ❌ 无法执行 `openclaw models list` 验证
- ❌ 无法执行 `openclaw doctor` 验证

### 可能原因
1. Gateway进程异常，需要重启
2. 配置文件虽然格式正确，但Gateway加载时可能有问题
3. 系统环境问题

## 建议手动验证步骤

### 步骤1: 重启Gateway
```powershell
# 结束所有openclaw进程
Get-Process | Where-Object {$_.ProcessName -like "*openclaw*"} | Stop-Process -Force

# 重新启动
openclaw gateway start
```

### 步骤2: 验证配置
```bash
openclaw doctor
```

### 步骤3: 查看模型列表
```bash
openclaw models list
```

### 步骤4: 测试智普模型
```bash
openclaw ask --model zhipu/glm-4-flash "你好"
```

## 如果仍然不显示智普模型

可能的原因：
1. `models.mode` 需要设置为 `"merge"` ✅ 已设置
2. Gateway缓存问题，需要重启
3. 配置格式问题

## 备选方案

如果配置文件方式不工作，可以尝试环境变量：

```powershell
$env:ZHIPU_API_KEY = "10303125e45a44aa89fe2ec387cf232b.1RXrblaJypeVuDhI"
openclaw gateway restart
```

---

## 结论

**配置文件中智普模型已正确配置**，但Gateway崩溃导致无法验证是否生效。

需要主人大大手动重启Gateway后验证。

---

*验证时间: 2026-04-10 04:45*
*🦐 配置已做，等待Gateway恢复*
