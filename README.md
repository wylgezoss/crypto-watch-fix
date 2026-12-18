# 合约看盘

源码 v2.6（单文件 HTML，被封装进安卓 WebView 的 APK）。包名 com.cryptowatch.app。

支持币安合约 / OKX 合约 / Hyperliquid。API Key 由用户自己填写，只存本机。

## v2.6 修复内容（基于 v2.53 最小修复）

- OKX REST 域名改为 **www.okx.com 优先、openapi.okx.com 备用**（原 aws.okx.com 已停服）。
- OKX REST 遇到 **HTTP 429 时冷却 30 秒**，不再无退避换域名重试，避免触发限流雪崩。
- OKX WebSocket 改用 **ws.okx.com**（原 wsaws.okx.com 已停服），去掉 :8443 端口。
- WebSocket 断开重连间隔 3 秒改为 5 秒，避免频繁重连。
