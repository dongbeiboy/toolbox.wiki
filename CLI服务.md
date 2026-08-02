# CLI 服务

让 agent 工具通过本地 HTTP 接口（仅监听 **127.0.0.1**，不对外网开放）远程使用串口助手。实现基于 `TcpListener` 手写极简 HTTP 服务器，独立于界面页面的 `SerialPort` 实例（GUI 与 CLI 同时占用同一端口会返回错误）。

在设置页 → **CLI 服务** 中开启并配置端口（默认 8765），可点击 **随机** 按钮生成 1024~65535 的随机端口。

## 接口列表

| 方法 | 路径 | 说明 |
|---|---|---|
| GET | `/api/health` | 服务健康检查 |
| GET | `/api/ports` | 枚举串口列表 |
| GET | `/api/status` | 当前串口连接状态 |
| POST | `/api/open` | 打开串口 `{port, baud, dataBits, stopBits, parity}` |
| POST | `/api/close` | 关闭串口 |
| POST | `/api/send` | 发送 `{data, mode: hex\|text, encoding}` |
| GET | `/api/read?format=hex` | 读取并清空接收数据（拉模式） |
| GET | `/api/stream?format=hex` | SSE 长连接实时推送接收数据（推模式） |

## 调用示例

```bash
# 打开串口 COM3 @ 115200
curl -X POST http://127.0.0.1:8765/api/open -H "Content-Type: application/json" \
  -d '{"port":"COM3","baud":115200,"dataBits":8,"stopBits":"1","parity":"None"}'

# 发送 HEX
curl -X POST http://127.0.0.1:8765/api/send -H "Content-Type: application/json" \
  -d '{"data":"AA 55 01 FF","mode":"hex"}'

# 读取接收数据（拉模式）
curl "http://127.0.0.1:8765/api/read?format=hex"

# SSE 实时推送（推模式，Ctrl+C 断开）
curl -N "http://127.0.0.1:8765/api/stream?format=hex"
```

## 编码

`mode: text` 时通过 `encoding` 参数指定，支持：

| encoding | 说明 |
|---|---|
| `gbk` | GBK（默认） |
| `utf-8` | UTF-8 |
| `gb2312` | GB2312 |
| `ascii` | ASCII |
| `unicode` | UTF-16LE |
| `big-endian-unicode` | UTF-16BE |
| `big5` | Big5 |

## 设计要点

- 串口单客户端，请求经 `SemaphoreSlim` 串行处理，避免并发操作同一串口
- SSE 长连接**不占串行锁**，挂流不会堵死其他请求
- SSE 每 15s 发心跳注释帧保活，客户端断开自动退订清理
- `format=text` 时多字节字符跨包自动合并解码
