# CLI 服务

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
