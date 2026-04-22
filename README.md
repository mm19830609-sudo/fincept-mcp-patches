# Fincept MCP Server — Patch Package

给 [Fincept Terminal](https://github.com/HBAI-Ltd/Fincept-app) 添加 MCP Server 模式的补丁，让外部 AI Agent（如 Claude Code、Copilot、或其他 MCP Client）能直接调用 Fincept 的 219 个工具。

---

## 包含内容

| 文件 | 说明 |
|------|------|
| `PATCHES/mcpserver.patch` | `src/mcp/McpServer.h` + `McpServer.cpp`（新增文件，作为 patch） |
| `PATCHES/main_cmake.patch` | `src/app/main.cpp` + `CMakeLists.txt`（修改现有文件） |
| `references/MCP_SETUP_GUIDE.md` | 完整编译 + 启动 + 验证指南 |
| `references/TOOLS_OVERVIEW.md` | 219个工具分类速查 |
| `references/CONFIG_EXAMPLE.md` | Hermes `config.yaml` 配置示例 |
| `references/TROUBLESHOOTING.md` | 常见问题与解决方案 |

---

## 快速安装（3步）

### 前提条件

- Fincept Terminal 源码（需要编译）
- Qt 6.x
- CMake 3.20+
- macOS/Linux（本文以 macOS 为例）

### Step 1 — Clone 官方仓库

```bash
git clone https://github.com/HBAI-Ltd/Fincept-app.git
cd Fincept-app
```

### Step 2 — Apply 补丁

```bash
# 下载本仓库，假设补丁在 ~/Downloads/fincept-mcp-patches
git apply ~/Downloads/fincept-mcp-patches/PATCHES/mcpserver.patch
git apply ~/Downloads/fincept-mcp-patches/PATCHES/main_cmake.patch
```

> 如果有冲突（conflict），可以加 `--3way` 尝试三方合并。

### Step 3 — 编译

```bash
# macOS Release 构建
cmake --preset macos-release -DFINCEPT_ALLOW_QT_DRIFT=ON
cmake --build --preset macos-release -j8
```

---

## 启动 MCP Server

```bash
./build/FinceptTerminal.app/Contents/MacOS/FinceptTerminal --mcp-server
```

无 GUI，纯 stdio 模式。日志写入 `~/Library/ApplicationSupport/Fincept/logs/fincept-mcp.log`。

---

## 验证连通性

```bash
# Ping
echo '{"jsonrpc":"2.0","id":1,"method":"ping"}' | ./build/.../FinceptTerminal --mcp-server

# 工具列表
echo '{"jsonrpc":"2.0","id":2,"method":"tools/list"}' | ./build/.../FinceptTerminal --mcp-server
```

---

## 配置 AI Agent（Hermes 为例）

```yaml
# ~/.hermes/config.yaml
mcpServers:
  fincept:
    command: /path/to/FinceptTerminal
    args: ["--mcp-server"]
    timeout: 120
```

重启 Hermes 后，Fincept 的 219 个工具就会出现在工具列表里。

---

## 详细文档

- [编译与启动指南](references/MCP_SETUP_GUIDE.md)
- [工具分类速查](references/TOOLS_OVERVIEW.md)
- [Hermes 配置示例](references/CONFIG_EXAMPLE.md)
- [故障排查](references/TROUBLESHOOTING.md)

---

## 工具覆盖范围（219个工具）

- 📰 **新闻舆情**：实时新闻、关键词监控、情绪分析
- 📊 **SEC Filing**：10-K/10-Q/8-K/13F/内部人交易（XBRL原始数据）
- 📐 **M&A 分析**：DCF/LBO/并购模型/估值对比（48个工具）
- 📈 **行情数据**：股票/加密货币 K线、订单簿
- 🤖 **AI Agent**：11位投资大师分析框架（巴菲特/霍华德·马克斯/林奇等）
- 💼 **组合管理**：持仓、交易记录、Paper Trading
- 📊 **Alt Investment**：26个另类投资品深度分析
- 💬 **社区论坛**：帖子/评论/投票

---

## 已知限制

- MCP Server 依赖 Fincept 内部 Service，无法独立编译
- 需要 Fincept 源码树，不是一个独立二进制
- macOS 上编译需要 Xcode Command Line Tools

---

## Credits

- 补丁编写：Hermes Agent（基于 MiniMax-M2.7）
- Fincept Terminal：HBAI-Ltd / Fincept-app
- MCP 协议：Model Context Protocol (modelcontextprotocol.io)
