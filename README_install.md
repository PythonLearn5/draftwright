# Draftwright Windows 安装指南

本文档说明如何在 **Windows** 环境安装、验证并卸载 [Draftwright](README.md)。

Draftwright 把 STEP 模型转换为带尺寸的工程图（SVG / PDF / 可编辑 DXF），本项目同时提供三种交付形态：

| 交付形态 | 产物 | 目标用户 |
| --- | --- | --- |
| **Rust CLI** | `draftwright.exe`、`draftwright-mcp.exe` | 命令行 / 集成到 agent |
| **Python wheel** | `draftwright` 包 + 两个同名命令 | Python 脚本调用 |
| **浏览器 WASM** | `draftwright-wasm` 包 | 前端 / WebAssembly |

本项目为 Rust workspace，根包为 `draftwright`，成员包含 `crates/draftwright-wasm`、`crates/draftwright-py`。

---

## 1. 系统要求

| 项目 | 要求 |
| --- | --- |
| 操作系统 | Windows x64；Windows ARM64 使用 x64 模拟运行 |
| PowerShell | 5.1 或 7（安装脚本 `#requires -Version 5.1`） |
| Python（可选） | 3.11 及以上 |
| Rust（可选） | 见 [rust-toolchain.toml](rust-toolchain.toml)，固定 `channel = 1.99`，含 `clippy`、`rustfmt` |
| Node.js（可选，仅 WASM 开发） | 22 或以上，配合 `wasm-pack 0.15.0` |

> 只有「从源码构建」需要 Rust 工具链；普通用户安装预编译产物无需 Rust。

---

## 2. 安装方式

按使用场景选择其一即可。

### 方式一：PowerShell 一键安装（推荐，无需管理员）

官方安装脚本 [install.ps1](install.ps1) 会下载与当前平台匹配的预编译包、校验 SHA-256，并安装两个可执行文件。

```powershell
irm https://raw.githubusercontent.com/pzfreo/draftwright/main/install.ps1 | iex
```

如需先审查脚本：下载 `install.ps1`，阅读后执行 `.\install.ps1`，或查看 `.\install.ps1 -Help`。

**行为说明**

- 安装目标（默认）：`%LOCALAPPDATA%\Programs\draftwright\bin`
- 安装文件：`draftwright.exe`、`draftwright-mcp.exe`
- 自动把安装目录写入 **USER PATH**，无需管理员权限
- 安装前校验 SHA-256，校验失败则不写入任何文件
- 安装完成后自动执行 `draftwright --version` 自检

**可选环境变量**（在 `irm` 之前设置）

```powershell
$env:DRAFTWRIGHT_VERSION    = 'v0.6.1'                       # 固定版本，也接受 '0.6.1'；默认最新稳定版
$env:DRAFTWRIGHT_INSTALL_DIR = 'D:\tools\draftwright\bin'    # 自定义安装目录
irm https://raw.githubusercontent.com/pzfreo/draftwright/main/install.ps1 | iex
```

> 安装完成后需要**打开一个新的终端**，PATH 才会生效。

### 方式二：Python wheel

适用于已有 Python 3.11+ 且希望在脚本中调用 `draftwright` 的用户（支持 Windows x64）。

```powershell
pip install draftwright
```

该方式会同时把 `draftwright` 和 `draftwright-mcp` 两个命令装到 PATH。

需要 build123d 形状/装配 API 时（build123d ≥ 0.10）：

```powershell
pip install "draftwright[build123d]"
# build123d 0.10 另行需要： pip install "ocp-gordon<0.3"
```

若使用 uv 项目：

```powershell
uv add draftwright
```

### 方式三：cargo install

适用于已配置 Rust 工具链的用户，会同时构建并安装两个二进制：

```powershell
cargo install draftwright
```

作为库依赖（Rust 项目）：

```toml
[dependencies]
draftwright = "0.6"
```

### 方式四：预编译压缩包

从 [Releases](https://github.com/pzfreo/draftwright/releases) 下载 Windows x64 包
（`draftwright-<version>-x86_64-pc-windows-msvc.zip`），解压后把其中的
`draftwright.exe`、`draftwright-mcp.exe` 放到任意目录并加入 PATH。

压缩包内容包含两个二进制、`schemas/` 以及 agent 文档。

### 方式五：从源码构建（开发者）

见 [第 6 节](#6-从源码构建windows)。

---

## 3. 安装方式对照

| 你的身份 | 安装命令 | 是否需要 Rust | 是否需要 Python |
| --- | --- | --- | --- |
| 仅需命令行 | `irm ... \| iex` | 否 | 否 |
| Python 脚本 | `pip install draftwright` | 否 | 是（3.11+） |
| Rust 库/命令 | `cargo install draftwright` | 是 | 否 |
| 离线/自定义 | 下载 Releases 压缩包 | 否 | 否 |
| 参与开发 | `cargo build --release` | 是 | 视模块而定 |

---

## 4. 验证安装

```powershell
draftwright --version
draftwright-mcp --version
draftwright --help
```

快速试跑一张图纸：

```powershell
draftwright render part.step -o part --formats svg,pdf,dxf
```

---

## 5. PowerShell 补全（可选）

```powershell
draftwright completions powershell | Out-String | Invoke-Expression
```

要持久化，把上面这行加入 `$PROFILE`。

> 如果你此前安装过 0.4/0.5 旧版 Python 包并注册过补全脚本，需要先用新脚本覆盖旧脚本，否则按 Tab 会出现混乱。

---

## 6. 从源码构建（Windows）

### 6.1 前置准备

1. 安装 [Rust](https://rustup.rs/)（`rustup` 会依据 [rust-toolchain.toml](rust-toolchain.toml) 自动切换到 1.99）。
2. 安装 **Visual Studio Build Tools**，勾选「使用 C++ 的桌面开发」工作负载（提供 MSVC 链接器，Windows 上构建 Rust 原生代码必需）。
3. （仅 WASM）安装 Node.js 22+ 与 `wasm-pack 0.15.0`。

### 6.2 构建 CLI 与 MCP 二进制

```powershell
cargo build --release
```

产物：

- `target\release\draftwright.exe`
- `target\release\draftwright-mcp.exe`

安装到 cargo bin 目录（可选）：

```powershell
cargo install --path .
```

### 6.3 构建 Python 扩展（开发用）

构建后端为 `maturin`（`[build-system] requires = ["maturin>=1.16,<2"]`），Python ≥ 3.11。

```powershell
pip install maturin
maturin develop --release
```

### 6.4 构建浏览器 WASM 包

```powershell
rustup target add wasm32-unknown-unknown
cargo install wasm-pack --version 0.15.0 --locked
wasm-pack build crates/draftwright-wasm --target web --profile wasm-release --locked
```

生成目录 `crates/draftwright-wasm/pkg/`（已被 `.gitignore` 忽略）。详见 [docs/wasm.md](docs/wasm.md)。

### 6.5 运行测试（可选）

完整的 workspace 测试需要指向 quiddity 语料库：

```powershell
$env:DRAFTWRIGHT_CORPUS        = "D:\path\to\quiddity\tests\corpus"
$env:DRAFTWRIGHT_CORPUS_REQUIRED = "1"
$env:DRAFTWRIGHT_TEST_PLAN_CACHE = "$PWD\target\test-plan-cache"
cargo test --workspace --release
```

本地 Python 测试：

```powershell
python -m unittest discover -s tests/python -v
```

---

## 7. 环境变量

| 变量 | 作用 | 适用场景 |
| --- | --- | --- |
| `DRAFTWRIGHT_VERSION` | 固定安装脚本下载的版本（如 `v0.6.1` 或 `0.6.1`） | 安装脚本 |
| `DRAFTWRIGHT_INSTALL_DIR` | 覆盖默认安装目录 | 安装脚本 |
| `DRAFTWRIGHT_CACHE` | MCP / 服务模式使用的持久化缓存目录（默认 `.cache/draftwright`） | `mcp-http` / `mcp-stdio` |
| `DRAFTWRIGHT_CORPUS` / `DRAFTWRIGHT_CORPUS_REQUIRED` | 测试语料库路径 / 是否强制要求 | 测试 |
| `DRAFTWRIGHT_TEST_PLAN_CACHE` | 测试用计划缓存目录 | 测试 |
| `DRAFTWRIGHT_ENGINE_VERSION` | 由 `build.rs` 生成，用于缓存失效判断 | 构建内部 |

---

## 8. MCP 客户端集成（可选）

预编译包内含 `draftwright-mcp.exe`，可作为 stdio MCP 服务器注册到 Claude 等 MCP 客户端。

```powershell
# 兼容旧 API 的独立可执行文件
draftwright-mcp --version

# 新的无状态适配器
draftwright mcp-stdio
draftwright mcp-http 127.0.0.1:8765   # 本地 Streamable HTTP，端点 /mcp
```

在 MCP 客户端配置中，把 `draftwright-mcp.exe`（或其绝对路径）注册为 stdio 服务器即可。
示例（Claude Desktop 的 `claude_desktop_config.json`，路径请按实际安装目录替换）：

```json
{
  "mcpServers": {
    "draftwright": {
      "command": "C:\\Users\\<用户名>\\AppData\\Local\\Programs\\draftwright\\bin\\draftwright-mcp.exe"
    }
  }
}
```

更多工具与协议细节见 [docs/mcp.md](docs/mcp.md)。

---

## 9. 卸载

- **安装脚本安装**：删除安装目录（默认 `%LOCALAPPDATA%\Programs\draftwright\bin`），并从「用户环境变量 Path」中移除该目录。
- **pip 安装**：`pip uninstall draftwright`
- **cargo 安装**：`cargo uninstall draftwright`

---

## 10. 常见问题

**Q：安装后提示 `draftwright` 不是可识别的命令？**
打开一个**新终端**。安装脚本更新的是 USER PATH，已打开的终端不会自动刷新环境变量。

**Q：之前装过 0.4/0.5 的旧 Python 包，命令指向旧版本？**
0.6 与原 Python 包同名，旧命令可能仍残留在 PATH 上并覆盖新版本。先卸载旧包再安装：

```powershell
uv tool uninstall draftwright      # 若用 uv
pipx uninstall draftwright         # 若用 pipx
cargo uninstall draftwright        # 若 ~/.cargo/bin 中有旧 Rust 构建
uv tool install draftwright        # 或： pipx install draftwright
draftwright --version              # 应输出 0.6.0 或更高
```

**Q：Windows ARM64 能否安装？**
可以。安装脚本会安装 x64 版本，通过 Windows 的 x64 模拟运行。

**Q：安装/覆盖时提示文件被占用？**
`draftwright-mcp.exe` 可能正被某个 MCP 客户端打开。关闭占用它的客户端后重试。安装脚本会自动备份原文件并在失败时回滚。

**Q：如何指定安装到非系统盘？**
设置 `$env:DRAFTWRIGHT_INSTALL_DIR` 后执行安装脚本。

**Q：需要使用旧版 0.4 API 怎么办？**
`pip install "draftwright<0.6"` 可继续使用旧 API。详见 [docs/python.md](docs/python.md#migrating-from-python-0-4)。

---

## 11. 相关文档

- [README](README.md)：项目概览与各平台安装总表
- [docs/cli.md](docs/cli.md)：命令行参考、`--set` 设置与 shell 补全
- [docs/engine.md](docs/engine.md)：构建、识别与修订工作流
- [docs/python.md](docs/python.md)：Python API 与迁移
- [docs/mcp.md](docs/mcp.md)：MCP 与 agent 集成
- [docs/wasm.md](docs/wasm.md)：浏览器 WASM 包构建
- [CONTRIBUTING.md](CONTRIBUTING.md)：贡献与本地测试、CI 分层

---

## 许可证

Draftwright 采用 [GNU AGPL v3.0](LICENSE)，另可联系 paul@draftwright.io 获取商业授权。
内置 IBM Plex 字体遵循 SIL Open Font License 1.1。
