# 配置文件修复记录

## 问题
配置文件中使用了不被识别的key：
- `models.providers.zhipu.models.*.alias` - 不被支持
- `auth.profiles.zhipu:default.apiKey` - 不被支持

## 修复

### 1. 移除了alias
```json
// 错误的
"alias": "GLM4"

// 正确的 - 直接移除
```

### 2. 移除了内联apiKey
```json
// 错误的
"zhipu:default": {
  "provider": "zhipu",
  "mode": "api_key",
  "apiKey": "xxx"
}

// 正确的
"zhipu:default": {
  "provider": "zhipu",
  "mode": "api_key"
}
```

## 正确的API Key设置方式

应该使用命令行：
```bash
openclaw auth set zhipu:default
# 然后交互式输入API Key
```

或者使用环境变量：
```bash
export ZHIPU_API_KEY=xxx
```

## 当前状态

- ✅ 配置文件格式已修复
- ⏳ 等待Gateway启动后设置API Key
- ⏳ Feishu配对码 LWWMFUP9 待处理

---

*修复时间: 2026-04-10 04:21*
