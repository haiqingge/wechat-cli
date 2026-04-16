# WeChat CLI

微信数据查询命令行工具，供 LLM 调用。

## 功能

- 查询会话列表
- 获取联系人
- 搜索聊天记录
- 导出消息记录
- 统计聊天数据

## 使用方法

### Windows

```powershell
# 查看帮助
.\wechat-cli.exe --help

# 初始化（首次使用）
.\wechat-cli.exe init

# 查看会话列表
.\wechat-cli.exe sessions

# 查看联系人
.\wechat-cli.exe contacts
```

### 首次使用

1. 运行 `wechat-cli init`
2. 打开微信，确认登录
3. 等待数据库初始化完成

## 依赖

- Windows 10/11
- 微信已安装并登录

## 注意事项

- 需要微信保持登录状态
- 读取的是本地微信缓存数据
- 不侵犯隐私，仅用于数据分析