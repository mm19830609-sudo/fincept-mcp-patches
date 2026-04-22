---
name: fincept
description: Fincept Terminal MCP Server 集成 — 219个金融分析工具（行情、新闻、EDGAR、M&A、DCF、加密货币等），通过本地 MCP Server 与 Fincept Terminal 通信
triggers:
  - fincept terminal
  - 金融分析
  - A股 自选股
  - M&A 建模
  - DCF 估值
  - SEC filing
  - 华尔街 量化
---

# Fincept MCP Server Skill

通过 Hermes 内置 MCP 客户端连接本地 Fincept Terminal MCP Server，调用 219 个金融分析工具。

## 前置条件

1. **Fincept Terminal 已安装并能编译**（需要 Qt6 + CMake）
2. **MCP Server 已编译启用**：运行 `FinceptTerminal --mcp-server`
3. **Hermes 已配置 MCP 服务器**（见 `references/CONFIG.md`）

## 配置方法

### 1. 编译 Fincept MCP Server

```bash
# Clone Fincept 源码
git clone https://github.com/HBAI-Ltd/Fincept-app.git
cd Fincept-app

# 下载 patch（见仓库根目录 PATCHES/）
git apply PATCHES/mcpserver.patch

# 编译
cmake --preset macos-release -DFINCEPT_ALLOW_QT_DRIFT=ON
cmake --build --preset macos-release -j8

# 启动 MCP Server
./build/.../FinceptTerminal --mcp-server
```

### 2. 配置 Hermes

在 `~/.hermes/config.yaml` 添加：

```yaml
mcp_servers:
  fincept:
    enabled: true
    command: "/path/to/FinceptTerminal.app/Contents/MacOS/FinceptTerminal"
    args: ["--mcp-server"]
    timeout: 120
```

重启 Hermes 后生效。

详细步骤见 `references/CONFIG.md`。

---

## 核心功能（14类）

### 行情 & K线
`get_quote`, `get_ticker`, `get_candles`, `get_order_book`, `get_exchange_info`

### 新闻 & 舆情
`get_news`, `get_top_news`, `search_news`, `get_news_sources`, `get_news_summary`

### 自选股管理（妙想API）
`get_watchlists`, `add_to_watchlist`, `remove_from_watchlist`, `create_watchlist`

### 持仓 & 组合
`get_holdings`, `add_holding`, `update_holding`, `remove_holding`,
`list_portfolios`, `get_portfolio`, `add_portfolio_asset`, `get_portfolio_snapshots`

### SEC Filing（美国上市公司）
`edgar_10k_markdown`, `edgar_10k_sections`, `edgar_10q_full_text`,
`edgar_8k_events`, `edgar_insider_transactions`, `edgar_13f_holdings`,
`edgar_search_filings`, `edgar_get_financials`

### M&A 建模
`ma_dcf`, `ma_lbo_model`, `ma_merger_model`, `ma_precedent_transactions`,
`ma_trading_comps`, `ma_sources_uses`, `ma_fairness_opinion`,
`ma_accretion_dilution`, `ma_cost_synergies`, `ma_football_field`

### 替代资产分析
`alt_equity_indexed_annuity`, `alt_fixed_annuity`, `alt_variable_annuity`,
`alt_reit`, `alt_preferred_stock`, `alt_high_yield_bond`, `alt_emerging_market_bond`,
`alt_structured_note`, `alt_convertible_bond`, `alt_covered_call`,
`alt_real_estate`, `alt_private_equity`, `alt_managed_futures`,
`alt_leveraged_fund`, `alt_digital_asset`, `alt_natural_resources`,
`alt_precious_metals`, `alt_tips`, `alt_ibond`, `alt_sri_fund`,
`alt_stable_value_fund`, `alt_market_neutral`, `alt_long_short_equity`

### 宏观经济
`datahub_list_topics`, `datahub_peek`, `datahub_request`, `datahub_subscribe_briefly`

### 研究笔记
`create_note`, `get_notes`, `delete_note`

### 数据源管理
`ds_list_connectors`, `ds_search_connectors`, `ds_add_connection`,
`ds_get_connector`, `ds_test_connection`, `ds_list_connections`

完整工具列表（219个）见 `references/TOOLS_QUICKREF.md`。

---

## 常见用法示例

### 股票新闻 + 技术面
```
mcp_fincept_get_news(symbol="AAPL", limit=5)
mcp_fincept_get_candles(symbol="AAPL", timeframe="1d", limit=100)
```

### DCF 估值
```
mcp_fincept_ma_dcf(
  revenue=100e9, ebitda=25e9, wacc=0.08,
  terminal_growth=0.025, net_debt=10e9,
  shares_outstanding=5e9
)
```

### SEC Filing 分析
```
mcp_fincept_edgar_10k_sections(ticker="AAPL", sections="business,risk_factors,mda")
mcp_fincept_edgar_insider_transactions(ticker="AAPL", limit=20)
```

### M&A 模拟
```
mcp_fincept_ma_merger_model(
  deal_value=50e9, target_ebitda=5e9,
  acquirer_eps=6.5, synergies=500e6
)
```

### 自选股管理
```
mcp_fincept_get_watchlists()
mcp_fincept_add_to_watchlist(symbol="AAPL", name="Apple Inc.")
```

---

## 故障排查

常见问题见 `references/TROUBLESHOOTING.md`。

| 问题 | 解决 |
|------|------|
| MCP 工具没出现 | 重启 Hermes；确认 config.yaml 格式正确 |
| Server 连接超时 | 增加 timeout 到 120；检查 FinceptTerminal 是否在运行 |
| 工具调用返回错误 | 查看 Hermes 日志；确认 JSON-RPC 格式 |
| 编译失败 | 确保 Qt6 + CMake 3.20+；查看 `references/MCP_SETUP_GUIDE.md` |
