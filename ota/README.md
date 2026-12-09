# 外网 OTA（jsDelivr tag 通道）

每个版本一个 tag：`v<ver>`。tag 下 `ota/pack-<ver>.json.gz` 是整包增量（gzip JSON），
`ota/meta.json` 是该版本的说明（版本号、文件数、大小、sha256 等）。

设备侧取法：
- 版本说明：`https://cdn.jsdelivr.net/gh/shanben1311/dudong-main@v<ver>/ota/meta.json`
- 包体：`https://cdn.jsdelivr.net/gh/shanben1311/dudong-main@v<ver>/ota/pack-<ver>.json.gz`

main 分支的 `ota/meta.json` 指向最新版本，给不会拼 tag 的客户端兜底。
