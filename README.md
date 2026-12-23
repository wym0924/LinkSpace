# LinkSpace
一款能够支持不同设备文件互传的软件有Mac版本和Windows版本，无需登录，无需下载移动端

mac端页面事例：
<img width="1470" height="956" alt="image" src="https://github.com/user-attachments/assets/2d4812f3-e73b-4d21-9690-44ce11edfa4a" />
需要在同一局域网下进行

mac端所有相关文件存储位置：

| 数据类型 | 存储位置 |
|---|---|
| 已保存的接收文件 | `~/Downloads/LinkSpace/` |
| HTTPS 证书及私钥 | `~/.linkspace-secure/tls/` |
| 传输临时文件 | 系统临时目录下的 `LinkSpace-*` |
| 聊天消息记录 | 内存中，退出后清除 |
| 设备连接信息 | 内存中，退出后清除 |
| 导出的公开证书 | `~/Downloads/LinkSpace/` |


Windows端所有相关文件存储位置：

| 数据类型 | 存储位置 | 退出后保留 | 是否建议删除 |
|---|---|---|---|
| 手动下载文件 | `%USERPROFILE%\Downloads\LinkSpace\` | 是 | 按需删除 |
| 自动接收文件 | `%USERPROFILE%\Downloads\LinkSpace\` | 是 | 按需删除 |
| 导出的 HTTPS 证书 | `%USERPROFILE%\Downloads\LinkSpace\LinkSpace-CA-*.cer` | 是 | 可按需删除 |
| 启动日志 | `%LOCALAPPDATA%\LinkSpace\startup-v301.log` | 是 | 可以删除 |
| HTTPS 证书缓存 | `%LOCALAPPDATA%\LinkSpace\public-pair-v301.bin` | 是 | 建议保留 |
| 临时传输文件 | `%TEMP%\LinkSpace-*.tmp` | 否 | 退出后可清理残留 |
| HTTPS 私钥 | Windows 系统密钥存储区（CNG） | 是 | 建议保留 |
| 自定义设备名称 | 浏览器 LocalStorage | 是 | 可以删除 |
| 文字消息 | 运行内存 | 否 | 自动清除 |
| 传输历史记录 | 运行内存 | 否 | 自动清除 |
| 设备配对信息 | 运行内存 | 否 | 自动清除 |
| 自动接收开关状态 | 运行内存 | 否 | 自动重置 |
