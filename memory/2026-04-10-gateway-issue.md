# Gateway启动问题记录

## 时间
2026-04-10 04:24

## 问题
Gateway无法正常启动，执行命令后进程被SIGKILL

## 尝试的命令
1. `openclaw gateway restart` - 失败
2. `openclaw gateway status` - 失败
3. `openclaw gateway start` - 失败

## 错误信息
```
Exec failed (xxx, signal SIGKILL)
```

## 可能原因
1. 配置文件修复后需要重新加载
2. 插件加载问题: `surePluginRegistryLoaded`
3. 端口被占用: 18789
4. 需要手动清理进程

## 建议手动操作

### 步骤1: 检查并清理现有进程
```powershell
# 查找openclaw进程
Get-Process | Where-Object {$_.ProcessName -like "*openclaw*"}

# 如果有，结束进程
Stop-Process -Name "openclaw" -Force
```

### 步骤2: 验证配置文件
```bash
openclaw doctor
```

### 步骤3: 重新启动Gateway
```bash
openclaw gateway start
```

### 步骤4: 配对Feishu
```bash
openclaw pairingapprove feishu LWWMFUP9
```

### 步骤5: 设置智普API Key
```bash
openclaw auth set zhipu:default
# 输入: 10303125e45a44aa89fe2ec387cf232b.1RXrblaJypeVuDhI
```

## 当前状态
- 配置文件已修复 ✅
- Gateway启动失败 ❌
- Feishu配对码待使用: LWWMFUP9
- 智普API Key待设置

---

*记录时间: 2026-04-10 04:24*
