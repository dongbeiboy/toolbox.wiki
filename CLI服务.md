# CLI 服务与 MCP Server

## 一、串口 CLI HTTP 服务（127.0.0.1:8765）

让 agent 工具通过本地 HTTP 接口（仅监听 **127.0.0.1**，不对外网开放）远程使用串口助手。实现基于 `TcpListener` 手写极简 HTTP 服务器，独立于界面页面的 `SerialPort` 实例（GUI 与 CLI 同时占用同一端口会返回错误）。

在设置页 → **CLI 服务** 中开启并配置端口（默认 8765）。运行中端口输入框与「随机」按钮会禁用；**随机** 按钮通过回环地址临时监听探测当前空闲端口并填入。设置会随其他设置一起持久化，应用下次启动时自动尝试恢复监听。

## 接口列表

| 方法 | 路径 | 说明 |
|---|---|---|
| GET | `/api/health` | 服务健康检查 `{status, port}` |
| GET | `/api/ports` | 枚举串口列表 `{ports}` |
| GET | `/api/status` | 当前串口连接状态 |
| POST | `/api/open` | 打开串口 `{port, baud, dataBits, stopBits, parity}` |
| POST | `/api/close` | 关闭串口 |
| POST | `/api/send` | 发送 `{data, mode: hex\|text, encoding}`，返回 `{ok, bytes}` |
| GET | `/api/read?format=hex\|text&encoding=gbk` | 读取并清空接收数据（拉模式） |
| GET | `/api/stream?format=hex\|text&encoding=gbk` | SSE 长连接实时推送接收数据（推模式） |

`format=text` 时 `/api/read` 使用 `encoding`（默认 GBK）解码本次取出的全部字节；SSE 文本模式为每个连接维护独立增量解码器，跨数据包的多字节字符会合并后再推送。

## 调用示例

```bash
# 打开串口 COM3 @ 115200
curl -X POST http://127.0.0.1:8765/api/open -H "Content-Type: application/json" \
  -d '{"port":"COM3","baud":115200,"dataBits":8,"stopBits":"1","parity":"None"}'

# 发送 HEX（每两位一字节；奇数位最后一位单独成字节，"1A3" → 1A 03）
curl -X POST http://127.0.0.1:8765/api/send -H "Content-Type: application/json" \
  -d '{"data":"AA 55 01 FF","mode":"hex"}'

# 发送文本（GBK）
curl -X POST http://127.0.0.1:8765/api/send -H "Content-Type: application/json" \
  -d '{"data":"你好","mode":"text","encoding":"gbk"}'

# 读取接收数据（拉模式）
curl "http://127.0.0.1:8765/api/read?format=hex"

# SSE 实时推送（推模式，Ctrl+C 断开）
curl -N "http://127.0.0.1:8765/api/stream?format=hex"
```

`/api/read` 返回 `{data, bytes, dropped, format}`：`bytes` 为本次返回字节数，`dropped` 为自上次读取以来因接收队列溢出（上限 1 MiB，超出丢弃最旧数据）而丢弃的字节数。`/api/stream` 每 15 秒发送一次 `: ping` 注释心跳，数据事件为 `event: data`，`data` 为 JSON `{bytes, format, data}`（文本模式下未凑齐完整字符的字节会暂存，不产生空事件）。

## 编码

`mode: text` 与 `format=text` 的 `encoding` 支持（不区分大小写，默认 `gbk`；未知名称返回 400）：

| encoding | 别名 | 说明 |
|---|---|---|
| `gbk` | `gb2312`、`936`、`cp936` | GBK（默认） |
| `utf-8` | `utf8` | UTF-8 |
| `ascii` | `us-ascii` | ASCII |
| `unicode` | `utf-16le`、`utf16le`、`utf-16`、`utf16` | UTF-16LE |
| `big-endian-unicode` | `utf-16be`、`utf16be` | UTF-16BE |
| `big5` | `big-5`、`950`、`cp950` | Big5 |

HEX 解析规则在 GUI 与 CLI 中一致：忽略空白与非十六进制字符、支持 `0x` 前缀，奇数位时最后一位按单字节解析（`1A3` → `1A 03`）。

## 安全与限制

- 仅监听 `127.0.0.1`；校验 `Host` 头仅允许 `127.0.0.1` / `localhost` / `::1`（缺失 Host 的本地客户端放行），不匹配返回 403
- **不返回 CORS 响应头**，OPTIONS 预检返回 405（带 `Allow` 头），避免浏览器页面跨域调用本机串口
- 已知路径方法不符返回 405 + `Allow` 头；未知路径返回 404
- 带请求体的 POST 必须设置 `Content-Type: application/json`，否则返回 415；请求体不完整返回 400；请求体超过 1 MiB 返回 413；请求头超过 8 KiB 返回 431；重复或无效 Content-Length 等非法请求返回 400
- 请求读取阶段整体限时 10 秒，超时或客户端断开时直接关闭连接；响应写入使用取消令牌，慢客户端不会永久占用处理线程

## 设计要点

- 串口单客户端，请求经 `SemaphoreSlim` 串行处理，避免并发操作同一串口
- SSE 长连接**不占串行锁**，挂流不会堵死其他请求
- SSE 每个连接有独立订阅与有界 Channel（256，满时丢最旧）；每 15s 发心跳注释帧保活，客户端断开或服务停止自动退订清理
- 服务停止时关闭监听与所有已接受连接，并等待接受循环退出

## 二、完整 CLI（TOfont.Cli.exe）

`src/TOfont.Cli` 除保留原有 `font` / `image` / `batch` 命令与选项、退出码兼容外，新增面向嵌入式调试的完整命令集。构建产物位于 `src/TOfont.Cli/bin/Release/net9.0-windows/TOfont.Cli.exe`（也可 `dotnet run --project src/TOfont.Cli -- ...`）。

### 命令总览

| 命令 | 说明 | 常用子操作/示例 |
|---|---|---|
| `font` | 文字取模（保留原行为） | `font --text "你好" --font "Microsoft YaHei" --size 16` |
| `image` | 图片取模 | `image --input logo.png --threshold 128` |
| `batch` | PTL 字体库批量取模 | `batch --ptl chars.ptl --font "Microsoft YaHei"` |
| `crc` | CRC 计算/附加/校验/预设列表 | `crc --preset crc16-modbus --data 313233343536373839`、`crc --action list --json`、`crc --preset crc32 --action verify --data ...` |
| `data` | 校验和、位变换、进制、位域、HEX dump、C 数组 | `data checksum --algorithm lrc --data ...`、`data transform --op reverse-bytes --group 4 --data ...`、`data bitfield --action extract --width 8 --offset 0 --value 0x12` |
| `firmware` | 固件镜像转换与运算 | `firmware info --input app.hex`、`firmware convert --input app.hex --output app.bin --to bin`、`firmware merge ...`、`firmware diff --left a.hex --right b.hex` |
| `svd` | CMSIS-SVD 查询、解码与代码生成 | `svd info --input chip.svd --json`、`svd search --input chip.svd --query GPIO`、`svd decode --input chip.svd --peripheral GPIOA --register MODER --value 0x1234` |
| `mcp` | 启动 stdio MCP Server | `TOfont.Cli.exe mcp` |

通用选项：`--json`（结构化输出）、`--output <文件|->`、`--verbose`；退出码 `0` 成功、`1` 运行失败（含 `--strict` 缺字、`crc verify` 不匹配、`firmware diff` 有差异）、`2` 用法错误。完整选项请执行 `TOfont.Cli --help`。

### CRC / data 示例

```bash
# CRC-32（"123456789" 的 ASCII HEX 为 313233343536373839）→ 0xCBF43926
TOfont.Cli.exe crc --preset crc32 --data 313233343536373839

# 自定义 CRC 参数（任意 1~64 位宽）
TOfont.Cli.exe crc --width 16 --poly 0x1021 --init 0xFFFF --data 313233343536373839 --json

# CRC 附加与校验（--byte-order big|little；不匹配退出码 1）
TOfont.Cli.exe crc --preset crc16-modbus --action append --data "AA 55 01" --byte-order little

# 文本输入与 stdin
echo -n "hello" | TOfont.Cli.exe crc --preset crc32 --data - --data-format text

# Modbus LRC / 位域 / C 数组
TOfont.Cli.exe data checksum --algorithm lrc --data "01 03 00 00 00 0A"
TOfont.Cli.exe data bitfield --action extract --width 32 --offset 4 --value 0x12345678
TOfont.Cli.exe data carray --data "DE AD BE EF" --name logo
```

### firmware / SVD 示例

```bash
# 查看镜像信息 / 转换格式 / 合并两个镜像（重叠策略 error|overwrite|keep-existing）
TOfont.Cli.exe firmware info --input boot.hex --json
TOfont.Cli.exe firmware convert --input boot.hex --output boot.bin --to bin
TOfont.Cli.exe firmware merge --input a.hex --input b.bin --base-address 0x8000 --output merged.hex --to hex

# 偏移、裁剪、填充、补齐、比较；输出文件默认不覆盖（需要 --overwrite）
TOfont.Cli.exe firmware shift --input app.bin --offset -0x100 --output moved.bin --to bin
TOfont.Cli.exe firmware crop --input app.bin --start 0x0 --end 0x4000 --output part.bin --to bin
TOfont.Cli.exe firmware diff --left a.hex --right b.hex --json

# SVD 搜索 / 解码 / 生成 C 代码
TOfont.Cli.exe svd search --input chip.svd --query USART --kind register --json
TOfont.Cli.exe svd decode --input chip.svd --peripheral USART1 --register CR1 --value 0x200C
TOfont.Cli.exe svd codegen --input chip.svd --peripheral USART1 --register CR1 --kind rmw --value 0x200C
```

## 三、TOfont MCP Server

将工具箱能力反向暴露给外部 agent。提供两种传输方式，工具集相同：

1. **stdio**：`TOfont.Cli.exe mcp`，按行分隔的 JSON-RPC 2.0；stdout 只输出协议消息，日志/错误只写 stderr；同一进程维护独立串口会话。适合配置为本地 MCP 客户端命令（命令 `TOfont.Cli.exe`，参数 `mcp`）。
2. **回环 HTTP（Streamable HTTP）**：在桌面端「设置 → 关于」输入作弊码 `TOFONT-PRO` 解锁后，到「设置 → 高级功能」开启「TOfont MCP 服务」（默认关闭，端口默认 `8766`，可设置 1024~65535 或随机空闲端口）。
   - MCP 端点：`POST http://127.0.0.1:8766/mcp`（`Content-Type: application/json`，`Accept: application/json, text/event-stream`）；返回 `application/json`。
   - 健康检查：`GET http://127.0.0.1:8766/health`（返回状态、端口、工具数量）。
   - 支持 `initialize`（协议版本在 2024-11-05 / 2025-03-26 / 2025-06-18 间协商）、`notifications/initialized`、`ping`、`tools/list`、`tools/call` 以及 JSON-RPC 批量请求；通知请求返回 `202` 空 body。
   - 应用启动时若上次为开启状态会自动恢复监听，绑定失败会回退关闭并在设置页显示原因；关闭窗口自动释放端口与串口会话。

### 工具列表（26 个）

| 类别 | 工具 |
|---|---|
| 取模 | `font_extract`、`image_extract`、`batch_extract` |
| 数据/校验 | `crc_presets`、`crc_compute`、`checksum_compute`、`data_transform`、`radix_convert`、`bitfield_ops`、`hex_format` |
| 固件镜像 | `firmware_info`、`firmware_convert`、`firmware_merge`、`firmware_transform`、`firmware_diff` |
| SVD | `svd_info`、`svd_search`、`svd_decode`、`svd_codegen` |
| 串口 | `serial_list_ports`、`serial_open`、`serial_close`、`serial_status`、`serial_send`、`serial_read` |
| 动画 | `animation_export`（动画工程 JSON → Raw/RLE C 头文件） |

参数通过 `tools/list` 返回的 JSON Schema 校验：拒绝未知/重复字段，校验类型、范围、枚举、文件存在与大小；写文件默认不覆盖输入且提供覆盖保护；工具执行/参数错误以 `CallToolResult.isError=true` 返回文本，不泄漏堆栈；协议错误返回 JSON-RPC error（-32700/-32600/-32601/-32602/-32603）。

### 安全限制

- 仅监听 `127.0.0.1`（回环地址），Host 仅允许 `127.0.0.1` / `localhost` / `::1`；不输出 CORS 头，OPTIONS 返回 405。
- `POST /mcp` 必须 `application/json`（否则 415）；请求体上限 4 MiB（413）、请求头上限 16 KiB（431）、读超时 10 秒、并发上限 64；`GET /mcp` 返回 405 + `Allow: POST`。
- HTTP 传输不支持 `Transfer-Encoding: chunked`，也不提供 GET SSE 长连接/鉴权/会话；
- 串口 MCP 工具使用独立 `SerialPortCliSession`，与串口页面和 8765 端口的 CLI 服务互不共享；同一 COM 口同时打开会由底层返回冲突错误。
- 工具结果字符上限 2,000,000；内联数据 256 KiB、图片 32 MiB、固件/SVD 文件 64 MiB 等上限会在校验中给出明确错误。
- `crc_compute` 的 `action=append` 结果过大时不内联返回 `outputHex`，可用 `output` 参数写入文件（配合 `overwrite`）；`serial_read` 的 text 模式跨调用保留多字节字符解码状态，串口未打开时直接返回错误；`firmware_transform` 的 `pad` / `fill_holes` 会在分配内存前按 64 MiB 输出上限校验。
