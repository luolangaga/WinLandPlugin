# SSH 岛

有人通过 sshd 连进这台机器，岛上就常驻一条「SSH 连接中」；人走了，变灰显示「SSH 连接结束」，停几秒自动收起。

数据来自 Windows 事件日志里的 sshd（`OpenSSH/Operational`，Event ID 4），不需要自定义脚本，也不常驻后台进程。

## 显示内容

- **紧凑态**：`SSH 连接中 · <设备名>`，多路并发时显示 `+N`
- **展开态**：设备、地址（IP:端口）、账号、认证方式、开始时刻、每秒刷新的已连接时长
- **结束态**：`SSH 连接结束` + 起止时间与总时长，停留秒数到点自动收起

## 设备名

来源 IP 认成哪台机器，按优先级依次尝试：

1. **手动规则**（默认）：每行 `设备名 = 条件, 条件…`，条件支持 `ip:地址`、`key:SHA256 指纹`、`user:账号`。一行写多个条件需同时满足；同名可写多行（一台机多个 IP）。命中条件最多的规则优先。
2. **Tailscale**（可选，默认关闭）：读本机 `tailscale status --json`，按 100.x 地址取 `HostName`。
3. **ZeroTier**（可选，默认关闭）：查 ZeroTier Central API 的成员列表，按 IP 分配取成员 `name`。

都不命中就显示原始 IP。

## 设置项

| 项 | 说明 |
|---|---|
| 显示结束态 | 断开后是否显示「SSH 连接结束」 |
| 停留秒数 | 结束态停留多久自动收起（1–10 秒） |
| 登录失败时弹提示 | 认证失败是否推一条消息 |
| 用设备名显示来源 | 关掉只显示 IP |
| 设备名规则 | 多行文本，保存即时生效 |
| 自动读取 Tailscale 设备名 | 默认关，可指定 `tailscale.exe` 路径 |
| 自动读取 ZeroTier 设备名 | 默认关，需要 Central API Token，网络 ID 可留空自动探测 |

常驻态与展开态的优先级在「插件中心 → 插件管理」里调。

## 权限与网络

- 读 `OpenSSH/Operational` 事件日志，当前用户即可，**不需要管理员**。
- 不写文件、不装服务、不下载任何东西。
- 默认完全不联网；只有打开 ZeroTier 开关才会带自己的 Token 访问 `api.zerotier.com`。

## 要求

- Windows 10 1809+，本机已启用 OpenSSH Server 且 `sshd` 服务在跑
- WinIsland 1.2.x（SDK `api_version = 2`）

## 链接

- 源码与问题反馈：<https://github.com/Sisyphe42/sshd-island>
- 许可：MIT
