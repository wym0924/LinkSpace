# LinkSpace
一款能够支持不同设备文件互传的软件有Mac版本和Windows版本，无需登录，无需下载移动端

mac端页面事例：
<img width="1470" height="956" alt="image" src="https://github.com/user-attachments/assets/2d4812f3-e73b-4d21-9690-44ce11edfa4a" />
需要在同一局域网下进行

mac端存储：

| 数据类型 | 存储位置 |
|---|---|
| 已保存的接收文件 | `~/Downloads/LinkSpace/` |
| HTTPS 证书及私钥 | `~/.linkspace-secure/tls/` |
| 传输临时文件 | 系统临时目录下的 `LinkSpace-*` |
| 聊天消息记录 | 内存中，退出后清除 |
| 设备连接信息 | 内存中，退出后清除 |
| 导出的公开证书 | `~/Downloads/LinkSpace/` |
