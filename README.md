# dudong OTA

火虫训练营 App 的外网 OTA 通道（不升 APK 也能更新）。

- `ota/meta.json` — 最新内容版本、体积
- `ota/latest.json.gz` — 整包（gzip，内部 `{version,notes,files}`）

客户端按 jsDelivr → gh-proxy → raw.githubusercontent 顺序取；
一次请求拿完整包，避免 116 个文件逐个拉。
