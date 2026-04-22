# Fincept MCP Server Patch

给 [Fincept Terminal](https://github.com/HBAI-Ltd/Fincept-app) 添加 MCP Server 模式，让任何 MCP Client（如 Claude Desktop、Cursor、Zed、或其他 AI Agent）都能直接调用 Fincept 的 219 个金融工具。

**协议**：JSON-RPC 2.0 over stdio | **MCP 版本**：2024-11-05

---

## 这个补丁做了什么

官方 Fincept Terminal 只实现了 MCP **Client**（能调用外部 MCP Server），本补丁新增了 **MCP Server** 能力，使 Fincept Terminal 可以作为 MCP Server 被调用。

新增两个文件：
- `src/mcp/McpServer.h` — MCP Server 头文件
- `src/mcp/McpServer.cpp` — MCP Server 实现（含 219 个工具的 `tools/call` 分发）

---

## 包含内容

```
fincept-mcp-patches/
├── PATCHES/
│   └── mcpserver.patch     # McpServer.h + McpServer.cpp（新增文件）
├── references/
│   └── MCP_SETUP_GUIDE.md  # 编译、启动、验证完整指南
└── README.md
```

---

## 快速安装（3步）

### 前提条件

- Fincept Terminal 源码（4.0.2）
- Qt 6.x（建议 `brew install qt@6`）
- CMake 3.20+
- macOS 或 Linux

### Step 1 — Clone 官方仓库

```bash
git clone https://github.com/HBAI-Ltd/Fincept-app.git
cd Fincept-app
```

### Step 2 — Apply 补丁

```bash
git apply /path/to/fincept-mcp-patches/PATCHES/mcpserver.patch
```

### Step 3 — 编译

```bash
cmake --preset macos-release -DFINCEPT_ALLOW_QT_DRIFT=ON
cmake --build --preset macos-release -j8
```

详细编译步骤见 [references/MCP_SETUP_GUIDE.md](references/MCP_SETUP_GUIDE.md)。

---

## 启动 MCP Server

```bash
./build/FinceptTerminal.app/Contents/MacOS/FinceptTerminal --mcp-server
```

无 GUI，纯 stdio。日志写入 `~/Library/ApplicationSupport/Fincept/logs/fincept-mcp.log`（macOS）。

---

## 手动测试

```bash
# Ping
echo '{"jsonrpc":"2.0","id":1,"method":"ping"}' \
  | ./build/.../FinceptTerminal --mcp-server

# 工具列表（期望返回 219 个工具）
echo '{"jsonrpc":"2.0","id":2,"method":"tools/list"}' \
  | ./build/.../FinceptTerminal --mcp-server
```

---

## 配置 AI Agent 使用

### Hermes（推荐）

在 `~/.hermes/config.yaml` 添加：

```yaml
mcp_servers:
  fincept:
    enabled: true
    command: "/path/to/FinceptTerminal"
    args: ["--mcp-server"]
    timeout: 120
```

重启 Hermes 后，219 个工具自动出现在工具列表。

### Claude Desktop

在 `~/.claude.json` 添加：

```json
"mcpServers": {
  "fincept": {
    "command": "/path/to/FinceptTerminal",
    "args": ["--mcp-server"]
  }
}
```

### 其他 MCP Client

任何支持 stdio 传输的 MCP Client 均可，command 填 FinceptTerminal 路径，args 填 `--mcp-server`。

---

## 工具分类（219个，14类）

| 类别 | 工具数 | 示例 |
|------|--------|------|
| 行情 & K线 | 5 | `get_quote`, `get_candles`, `get_order_book` |
| 新闻 & 舆情 | 6 | `get_news`, `search_news`, `get_news_summary` |
| 自选股管理 | 5 | `get_watchlists`, `add_to_watchlist` |
| 持仓 & 组合 | 15+ | `get_holdings`, `list_portfolios`, `get_portfolio_snapshots` |
| SEC Filing（美股） | 40+ | `edgar_10k_markdown`, `edgar_8k_events`, `edgar_insider_transactions` |
| M&A 建模 | 48 | `ma_dcf`, `ma_lbo_model`, `ma_merger_model`, `ma_fairness_opinion` |
| 替代资产 | 26 | `alt_reit`, `alt_private_equity`, `alt_digital_asset`, `alt_real_estate` |
| 加密货币 | 5 | `get_ticker`, `get_candles` |
| 研究笔记 | 3 | `create_note`, `get_notes` |
| 数据源管理 | 10+ | `ds_list_connectors`, `ds_add_connection` |
| 论坛社区 | 12 | `forum_get_posts`, `forum_create_post` |
| 纸质交易 | 8 | `pt_place_order`, `pt_get_portfolio` |
| 用户 & 设置 | 20+ | `get_auth_status`, `get_setting`, `list_prompts` |
| 其他 | — | 宏观经济、度假、房产等 |

---

## 故障排查

见 [references/MCP_SETUP_GUIDE.md](references/MCP_SETUP_GUIDE.md#常见编译错误)。

| 问题 | 解决 |
|------|------|
| 编译报错 `u""_s` | 确保 CMake 加 `-DFINCEPT_ALLOW_QT_DRIFT=ON -DCMAKE_CXX_STANDARD=20` |
| MCP 工具不出现 | 重启 AI Agent；确认 config.yaml 格式正确 |
| 连接超时 | 检查 FinceptTerminal 进程是否在跑；增加 timeout 到 120 |

---

## Credits

- 补丁编写：Hermes Agent（MiniMax-M2.7）
- Fincept Terminal：HBAI-Ltd / [Fincept-app](https://github.com/HBAI-Ltd/Fincept-app)
- MCP 协议：Model Context Protocol（[modelcontextprotocol.io](https://modelcontextprotocol.io)）
