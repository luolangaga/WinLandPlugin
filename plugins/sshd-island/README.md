# SSH 岛 · sshd-island

给 [WinIsland](https://github.com/luolangaga/WinLand) 用的 SSH 登录提醒插件：有人通过 sshd 连进这台机器，岛上就常驻一条「SSH 连接中」；人走了，变灰显示「SSH 连接结束」，停几秒自动收起。

数据来自 Windows 事件日志里的 **sshd**（`OpenSSH/Operational`，Event ID 4），不依赖自定义脚本、不常驻后台进程。

## 长什么样

- **紧凑态**：图标 + `SSH 连接中 · <设备名>`，多路并发时显示 `+N`。
- **展开态**：来源设备、地址（IP:端口）、账号、认证方式、开始时刻、每秒刷新的已连接时长。
- **结束态**：`SSH 连接结束`，来源/地址等保留，开始–结束时间与总时长。
- 结束态停留秒数可调，到点自动收起；界面跟随灵动岛主题、明暗与字号。

## 设备名

来源 IP 认成一台设备的名字，靠三种信息，优先级从高到低：

1. **手动规则**（默认，纯本地）：每行 `设备名 = 条件, 条件…`，条件支持
   - `ip:地址`
   - `key:SHA256 指纹`（从 `Accepted publickey …` 里取，同一台机换 IP 也能认出来）
   - `user:账号`

   一行里写多个条件要同时满足；同一个设备名可以写多行（一台机多个 IP）。命中条件最多的规则优先。
2. **Tailscale**（可选，默认关闭）：调用本机 `tailscale status --json`，按 100.x 地址取 `HostName`。
3. **ZeroTier**（可选，默认关闭）：查 ZeroTier Central API 的成员列表，按成员的 IP 分配取 `name`。

都不命中就显示原始 IP。Tailscale / ZeroTier 两个开关默认关闭，只有你自己打开才会读。

## 设置项

在「设置 → 插件中心 → SSH 岛」里：

| 项 | 说明 |
|---|---|
| 显示结束态 | 断开后是否显示「SSH 连接结束」 |
| 停留秒数 | 结束态停留多久自动收起（1–10 秒） |
| 登录失败时弹提示 | 认证失败要不要推一条消息 |
| 用设备名显示来源 | 关掉就只显示 IP |
| 设备名规则 | 多行文本，保存后即时生效 |
| 自动读取 Tailscale 设备名 | 默认关；可指定 `tailscale.exe` 路径，留空自动查找 |
| 自动读取 ZeroTier 设备名 | 默认关；需要 Central API Token，网络 ID 留空则自动用本机已加入的网络 |

排序不在这里设：常驻态与展开态的优先级在「设置 → 插件中心 → 插件管理」里。

## 安装

**插件市场**：设置 → 插件中心 → 市场，搜「SSH 岛」。

**手动**：解压 `.lwp`（就是 zip）到 `%LOCALAPPDATA%\Programs\WinIsland\plugins\sshd-island\`，重启 WinIsland。插件改动不会热加载，禁用再启用或重启宿主才会生效。

## 权限与数据

- 需要读 `OpenSSH/Operational` 事件日志（当前用户即可，不需要管理员）。
- 不需要管理员权限，不写任何文件，不装服务，不下载任何东西。
- 默认完全不联网；只有你打开 ZeroTier 开关时才会带你的 Token 去问 `api.zerotier.com`。Token 存在宿主插件设置里（明文）。

## 环境要求

- Windows 10 1809 及以上（读事件日志用 `wevtapi`）
- 本机已启用 OpenSSH Server，且 `OpenSSH/Operational` 日志有记录（`sshd` 服务在跑，登录成功即产生 Event ID 4）
- WinIsland 1.2.x / SDK `api_version = 2`
- `min_host_version = 2.3.0`：这是 **WinIsland.Core 版本**门槛（本插件用 `IIslandTheme` 跟随主题），不是应用版本号。WinIsland 1.2.2 自带 Core 2.7.0，可直接安装。

## 构建

```powershell
dotnet build .\sshd-island.csproj -c Release
```

产物自动拷到 `$(WinIslandPluginsDir)\sshd-island`，默认 `$(WinIslandPluginsDir)` 是 `D:\projects\WinIsland\plugins`，可用 `-p:WinIslandPluginsDir=<路径>` 覆盖。

打包成市场用的 `.lwp`：用 WinLand 仓库的 `tools/pack-plugin.ps1`。

## 许可

[MIT](LICENSE) © 2027 Sisyphe42
