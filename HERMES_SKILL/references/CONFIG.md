# Hermes config.yaml 配置指南

## 配置文件位置

- macOS: `~/.hermes/config.yaml`
- Linux: `~/.hermes/config.yaml`

## 添加 Fincept MCP Server

在 `mcp_servers` 下添加：

```yaml
mcp_servers:
  fincept:
    enabled: true
    command: "/path/to/FinceptTerminal.app/Contents/MacOS/FinceptTerminal"
    args: ["--mcp-server"]
    timeout: 120
    env: {}
```

## 完整示例

```yaml
server:
  name: Hermes
  version: "1.0"

mcp_servers:
  fincept:
    enabled: true
    command: "/Users/mmjj/FinceptTerminal/build/FinceptTerminal.app/Contents/MacOS/FinceptTerminal"
    args: ["--mcp-server"]
    timeout: 120
    env: {}

providers:
  openai:
    api_key: "sk-xxx"
    model: "gpt-4o"

memory:
  vault_path: "~/Library/Mobile Documents/iCloud~md~obsidian/Documents/mmjjobsidian"
```

## 验证配置

重启 Hermes 后，在任意对话中说 "ping" 或 "用 fincept 查一下 AAPL 的新闻"，确认 MCP 工具响应正常。

## 检查日志

```bash
tail -f ~/.hermes/logs/hermes.log
```

## 常见配置错误

### 路径中有空格
```yaml
command: "/Users/mmjj/My Apps/FinceptTerminal.app/Contents/MacOS/FinceptTerminal"
# ✅ 加引号
```

### args 写成数组字符串
```yaml
args: --mcp-server  # ❌ 错误
args: ["--mcp-server"]  # ✅ 正确
```

### timeout 单位是秒
```yaml
timeout: 120  # ✅ 2分钟，足够
```
