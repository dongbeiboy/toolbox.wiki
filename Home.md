# TOfont 工具箱

嵌入式开发工具箱，基于 **.NET 9 + WinUI 3**，采用工具注册驱动导航的架构，可持续扩展新工具。

## 工具

### 🅰️ 字模提取
- 文字取模 / 图片取模 / 字体库生成 / 字库导入
- 逐行 / 逐列 / 逐行进位 / 逐列进位 4 种扫描模式
- 高位在前 / 低位在前、阴码 / 阳码切换
- 输出 C51 / ANSI C 格式字节数组

### 🔌 串口助手
- **调试助手** — 串口配置（端口 / 波特率 / 数据位 / 停止位 / 校验位），HEX / 文本收发，多字节分包缓冲，7 种编码切换（GBK / UTF-8 / ASCII / GB2312 / UTF-16LE / UTF-16BE / Big5）
- **Shell 终端** — 类 PuTTY 交互式终端：行模式（回车发送、↑↓ 命令历史）、字符直通模式、仿真终端（退格 / 回车覆盖 / ANSI 转义解析）、信号发送（Ctrl+C / Ctrl+D / Ctrl+Z）
- USB 拔插自动检测，端口列表自动刷新；离开页面自动关闭串口释放资源

### 🧩 MCP 管理
- 管理 stdio 类型的 MCP Server 配置（Command / Args / WorkingDirectory / 环境变量），配置持久化到 `%LocalAppData%\TOfont\mcps.json`
- 启动 / 停止会话，列出并调用服务器暴露的工具，查看进程 stderr 日志
- 与逻辑分析仪页共享同名配置的会话（同一子进程）；配置损坏时自动备份并回退

### 📊 逻辑分析仪（DLA-16）
- 通过 MCP 连接 FNIRSI DLA-16（需先在「MCP 管理」配置 `dla-16` 对应的 Python MCP 服务）
- 连接 / 断开（带超时可取消）、Ping、设备信息、状态查询
- 单通道（CH0~CH15）采集、自动刷新、通道高低电平占比统计
- 导出 CSV / VCD；仅提供真机验证过的采样率档位（当前为 10 MHz）

## 文档

| 页面 | 说明 |
|---|---|
| [功能说明](功能说明) | 各工具的详细使用说明 |
| [CLI 服务](CLI服务) | 本地 HTTP 接口，供 agent 远程使用串口 |

## 构建

```bash
# 核心库与 CLI
dotnet build TOfont.sln

# WinUI 应用（Debug，x64）
dotnet build src/TOfont.WinUI/TOfont.WinUI.csproj -p:Platform=x64
```

> 构建前若应用正在运行，需先结束进程，否则 exe 被占用会导致构建失败。

## 下载与发布

### 产物（每次发布 3 个）

| 文件 | 说明 | 适合 |
|---|---|---|
| `TOfont-setup-{ver}.exe` | 安装版，含 .NET 运行时 | 双击即装，小白友好 |
| `TOfont-setup-nofx-{ver}.exe` | 安装版，不含 .NET 运行时 | 体积小，需装 .NET 9 桌面运行时 |
| `TOfont-win-x64.zip` | 绿色版，含 .NET 运行时 | 解压即用，免安装免卸载 |

### 升级

新版安装包直接覆盖安装，配置保留，运行中会自动提示关闭。

### 开发者发布

推送 `v*` 格式的 tag 即触发 GitHub Actions 并行构建自动发布：

```bash
git tag v1.0.5 && git push origin v1.0.5
```

两个构建任务（含/不含 .NET 运行时）并行执行，完成后统一发布。

