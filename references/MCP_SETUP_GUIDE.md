# MCP Server 编译与启动指南

## 前提条件

- **Fincept Terminal 源码**（4.0.2）：`git clone https://github.com/HBAI-Ltd/Fincept-app.git`
- **Qt 6.x**（推荐通过 Homebrew 安装）
- **CMake 3.20+**
- **Xcode Command Line Tools**（macOS）

```bash
# 检查 Qt 版本
qmake --version

# 如果没有 Qt
brew install qt@6
brew link qt@6 --force
```

---

## 完整安装步骤

### 1. Clone 并打补丁

```bash
git clone https://github.com/HBAI-Ltd/Fincept-app.git
cd Fincept-app
git apply /path/to/mcpserver.patch
git apply /path/to/main_cmake.patch
```

### 2. 编译

```bash
# macOS Release
cmake --preset macos-release -DFINCEPT_ALLOW_QT_DRIFT=ON
cmake --build --preset macos-release -j8

# Linux
cmake --preset linux-release
cmake --build --preset linux-release -j8
```

编译产物位置：
- macOS: `build/FinceptTerminal.app/Contents/MacOS/FinceptTerminal`
- Linux: `build/FinceptTerminal`

### 3. 验证编译成功

```bash
./build/.../FinceptTerminal --version
# 或直接检查文件存在
ls -la build/.../FinceptTerminal
```

---

## 启动 MCP Server

### 基本启动

```bash
./build/FinceptTerminal.app/Contents/MacOS/FinceptTerminal --mcp-server
```

### 指定 Profile

```bash
./build/.../FinceptTerminal --mcp-server --profile myprofile
```

### 指定日志路径

日志默认写入 `~/Library/ApplicationSupport/Fincept/logs/fincept-mcp.log`（macOS）。

---

## 手动测试连通性

### Ping

```bash
echo '{"jsonrpc":"2.0","id":1,"method":"ping"}' | ./build/.../FinceptTerminal --mcp-server
# 期望返回: {"jsonrpc":"2.0","id":1,"result":{"pong":true}}
```

### 工具列表

```bash
echo '{"jsonrpc":"2.0","id":2,"method":"tools/list"}' | ./build/.../FinceptTerminal --mcp-server
# 期望返回包含 "tools":[{"name":"get_news",...},...] 共219个
```

### 调用具体工具

```bash
echo '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"ping"}}' | ./build/.../FinceptTerminal --mcp-server
```

---

## 协议细节

- **协议版本**：JSON-RPC 2.0
- **传输方式**：stdio（stdin 输入，stdout 输出）
- **MCP 协议版本**：2024-11-05
- **字符编码**：UTF-8

### 支持的方法

| 方法 | 说明 |
|------|------|
| `initialize` | MCP 握手（客户端初始化后自动发送） |
| `ping` | 健康检查 |
| `tools/list` | 列出所有可用工具 |
| `tools/call` | 调用指定工具 |
| `notifications/initialized` | 客户端初始化完成通知 |

### 工具命名格式

工具调用时 `name` 参数格式：`服务器ID__工具名`

- Fincept 内部工具：`fincept__get_news`
- 外部工具：前缀为外部服务器 ID

---

## 日志查看

```bash
# macOS
tail -f ~/Library/ApplicationSupport/Fincept/logs/fincept-mcp.log

# Linux
tail -f ~/.local/share/Fincept/logs/fincept-mcp.log
```

---

## 常见编译错误

### `u""_s` 字面量报错

```
error: no matching literal operator for call to 'operator""_s'
```

**解决**：Qt 版本不支持 C++20 UTF-16 字面量操作符。确保 CMake 使用正确的 C++ 标准：

```bash
cmake --preset macos-release -DFINCEPT_ALLOW_QT_DRIFT=ON -DCMAKE_CXX_STANDARD=20
```

### `QJsonArray::clear()` 不存在

```
error: no member named 'clear' in 'QJsonArray'
```

**解决**：确保补丁是最新的，旧版代码没有此问题。

### 缺少头文件

```
fatal error: 'xxx.h' file not found
```

**解决**：确保在 Fincept 源码根目录运行 cmake，不要在 `build/` 目录内编译。

---

## 停止 Server

MCP Server 是前台进程，关闭终端即停止。

或者在另一个终端：

```bash
pkill -f "FinceptTerminal --mcp-server"
```
