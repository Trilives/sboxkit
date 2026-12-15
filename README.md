# sboxkit

在 Linux 上交互式部署 / 管理 **sing-box** 的终端应用。单个静态二进制，
全流程交互完成：**初始化 / 更改配置 / 暂停启动 / 网络测试 / 卸载**。
> 如果想体验mihomo内核，可以参考[clashdock](https://github.com/Trilives/clashdock)
- **机场订阅三选一**：Clash 订阅（经 `internal/converter` 转换为 sing-box 配置，
  含 AI / 流媒体 / 地区自动测速分组现场生成）、sing-box 原生订阅（可选择直接信任
  或按同一套规则重建）、通用 base64 节点链接（经 subconverter 或本地解析）。
- **两种主流用法**：系统模式（.deb，系统级 systemd 服务）与用户模式（tar.gz，
  systemd 用户服务，数据留在解压目录，仅启用 TUN 时请求一次 sudo）。
- **开箱即用**：两种安装包都内置 sing-box 内核与基础 geo 规则集
  （`geosite-cn.srs` + `geoip-cn.srs`），安装/解压后**离线即可启动**；可稍后在线更新到最新版本。
  sboxkit v0.4.2 随包提供 [sing-box v1.14.9](https://github.com/SagerNet/sing-box/releases/tag/v1.14.9)。
  已初始化的部署会保留现用内核，可在「工具 → 更新 → 内核」单独升级。
- **单文件零依赖**：Go 编译的静态二进制，不需要 python3 / curl / 任何运行时；
  内置 Web 面板资源直接 go:embed 进二进制，也不需要联网下载。
- **自更新**：「工具 → 更新」一键把 sboxkit 自身更新到最新发行版：下载内容与 GitHub API
  给出的 SHA-256 比对（镜像只负责传输）、试跑通过才切换、失败自动回滚；系统模式经 dpkg
  安装同版本 .deb，包管理器的记录始终与实际文件一致。稳定版 / 预览版双渠道可选，
  切到预览版后可一键回退到上一个稳定版。
- **TUI 交互**：方向键导航、反显高亮、长提示语自动换行；非 TTY（管道/脚本）
  自动回退编号菜单。
- **随时可中止可回退**：配置类改动包在事务里，**esc 保存退出、^R 回退退出**，
  已应用的改动自动回滚。
- **权限收口**：系统模式由 root 管理，但不必每次输密码——查看状态、切换节点、网络测试、
  诊断与日志以当前用户进行，第一次改动配置或服务时才经 `sudo` 提权（本次会话随后保持 root）。
  数据目录只有 root 可写、管理员组可读；sing-box 以 systemd 动态分配的非特权用户运行，只保留
  TUN 所需的网络能力。用户模式全程以普通用户运行。

## 安装

### 一键安装

```bash
# 系统模式（.deb，只在 dpkg 安装那一步请求 sudo）
curl -fsSL https://github.com/Trilives/sboxkit/releases/latest/download/install.sh | bash
# 用户模式（装到 ~/.local/share/sboxkit，链接 ~/.local/bin/sboxkit，全程不用 sudo）
curl -fsSL https://github.com/Trilives/sboxkit/releases/latest/download/install.sh | bash -s -- --user
```

脚本识别架构（amd64 / arm64 / armv7），下载对应发行包并与 GitHub API 给出的 SHA-256
比对后才安装，不做任何配置——装好后运行 `sboxkit`。`--version X.Y.Z` 安装指定版本；
GitHub 下载慢时可加 `--mirror https://<镜像>`：镜像只负责传输，摘要仍直接向
`api.github.com` 查询，被篡改的内容会被拒绝。注意：经镜像取得的**脚本本身**无法这样校验，
等于信任该镜像；介意时先直连下载脚本、阅读后再执行。

两种主流用法按需二选一（以下为手动安装）：

| | 系统模式（.deb） | 用户模式（tar.gz） |
|---|---|---|
| 服务 | `/etc/systemd/system` 系统服务 | `systemctl --user` 用户服务 |
| 数据 | `/var/lib/sboxkit` | 解压目录 `.sboxkit/` |
| sudo | 改动配置 / 服务时（每次会话一次）；浏览、切节点、测速无需密码 | 仅启用 TUN 时（`setcap` 与系统 DNS 登记单元） |
| TUN / 防火墙 / NM 钩子 | 全部支持 | TUN 支持；防火墙与 NM 钩子不处理 |

### 方式一：系统模式（.deb）

从 [Releases](https://github.com/Trilives/sboxkit/releases) 下载对应架构的包：

```bash
sudo dpkg -i sboxkit_*_linux_amd64.deb   # 或 arm64 / armv7
sboxkit
```

.deb 内含：`/usr/bin/sboxkit`、sing-box 内核（`/usr/libexec/sboxkit/sing-box`）、
基础 geo 规则集种子（`/usr/share/sboxkit/ruleset/`）。首次初始化会自动接管这些种子，
无需联网即可注册并启动服务。第三方资产的许可与归属见
`/usr/share/doc/sboxkit/copyright`。

### 方式二：用户模式（tar.gz）

下载 `sboxkit-user_*_linux_<arch>.tar.gz`（内置 sing-box 内核与基础规则集）：

```bash
tar -xzf sboxkit-user_*_linux_amd64.tar.gz
cd sboxkit-user_*_linux_amd64
./sboxkit                  # 初始化后服务以 systemctl --user 在后台运行
./scripts/user-update.sh   # 更新内核 / geo，部署进运行时并重启用户服务
./scripts/user-test.sh     # 无 root 烟雾测试
```

包内 `sboxkit.user-mode` 标记让 sboxkit 以用户模式运行：状态默认放在包目录的
`.sboxkit/`，单元装到 `~/.config/systemd/user/`，并尝试 `loginctl enable-linger`
使服务在注销后继续运行、随开机启动（由 sboxkit 开启的 linger 会在卸载服务时关闭）。启用 TUN 时会请求一次 sudo，用 `setcap` 为
运行时 sing-box 授予网络管理能力（需 `setcap`，且解压目录不能在 nosuid 挂载上）；
同一次授权还会装一个系统单元 `sboxkit-tun-dns-<uid>-<链路>.service`，每当 TUN 链路出现即向
systemd-resolved 登记系统 DNS（普通用户的 sing-box 无权自行登记；没有这一步，系统解析不经过 TUN），
关闭 TUN 或卸载服务时移除；
此后重启无需再次授权；只有新内核进入运行时（更新或重载服务且内核有变化）才会再请求一次，
每周定时更新无法授权时保留旧内核并提示稍后「重载服务」。用户模式不修改防火墙、不安装 NetworkManager
钩子（由 watchdog 定时器兜底）。请以普通用户运行（sudo 启动会被拒绝），系统模式服务
运行时需先暂停它。仅含二进制的 `sboxkit_*_linux_<arch>.tar.gz`
是自更新使用的精简包。

### 方式三：源码构建

```bash
git clone https://github.com/Trilives/sboxkit.git && cd sboxkit
make build && ./sboxkit
```

系统模式下 root 运行的 watchdog、DNS 中继等单元会执行 sboxkit 自身，因此要求它所在路径归 root 且
他人不可写；源码构建后先 `sudo install -m 0755 sboxkit /usr/local/bin/` 再运行 `sboxkit`，
直接 `sudo ./sboxkit` 会被拒绝。

## 使用

**推荐方式：直接运行 `sboxkit` 进入交互式终端**——这正是本项目的特点：
部署、订阅、切节点、服务管理全部在方向键菜单里完成，esc 保存返回、^R 回退返回，
无需记忆任何命令。

```bash
sboxkit
```

系统模式下 `sboxkit` 以当前用户打开菜单：查看状态与连接信息、节点热切换、网络测试、诊断与
日志都不需要密码。第一次选择会改动系统的操作（订阅与设置、固定节点、服务重启 / 重载、
网络自愈、定时器、更新、语言、暂停启动、卸载）时，sboxkit 先请求 `sudo` 授权，再以 root
重新启动并直接进入该操作；本次会话之后不再询问。授权失败或取消时留在原菜单。首次使用、
服务未安装、升级后需要同步运行时资源或当前用户不在管理员组时，启动即提权。脚本化 /
无人值守场景另有一组子命令（`init` / `modify` / `pause` / `resume` / `update` /
`uninstall` 等，系统模式下启动即提权），详见 [docs/COMMANDS.md](docs/COMMANDS.md)。

## 预览

首次运行（或检测到服务尚未注册）会先询问界面语言，再询问是否现在进行初始化；
主菜单默认英文启动，可在「Language / 语言」里切成中文（部分终端无法正常显示中文字符）。

<img src="docs/Pictures/sboxkit.png" width="500" alt="主菜单、运行时管理与工具菜单，内核更新入口位于工具 → 更新">

「配置变更」子菜单包含订阅管理（增/删/改名/切换/刷新，且切换/刷新会自动同步并重启服务）、
部署设置（TUN / 面板 / 下载）与分流增强（AI / 流媒体 / 地区自动测速组）——两个定制层字段
分组直接是本菜单下的平级项，不再经过多余的中间层；「运行时管理」里的操作均为即时生效的
系统操作，各自按需处理重启（无需你事后再单独重启一次）。「工具」聚合网络测试、只读故障诊断、
内核/TUI 日志、主要文件位置、连接信息、全部更新入口与使用说明。菜单选项按常用
程度排列（日常操作在前，卸载这类低频/破坏性操作放最后）。

方向键上下移动、⏎ 确认、esc 保存返回、^R 回退返回；每层菜单重入时光标停在上次选中项；
长提示语按终端宽度自动换行。非 TTY（管道/重定向）下自动回退为编号列表 + 文本输入。

## 功能一览

| 功能 | 说明 |
|---|---|
| 订阅管理 | 多订阅增/删/改名/切换/刷新；添加订阅支持 clash / sing-box 原生 / base64（经 subconverter 或本地解析）/ 本地文件四种来源，填写的不是 http(s) 地址而是文件路径时按本地文件导入；另有「本地文件覆盖」直接改写当前生效配置（不建订阅条目） |
| 定制层 | 拆成「部署设置」与「分流增强」两个分组：TUN / 局域网代理 / 面板对外监听 / 下载代理（主要用于订阅按需拉取）/ GitHub 镜像与 Token / 默认出站（节点切换目标分组）等 |
| 节点切换 | 运行时管理提供「节点切换」与「固定节点」两个独立操作：前者仅 Clash API 热切换不写盘，后者写入配置并可选重启；均支持两级菜单（地区→节点）+ 并发实测延迟 |
| 地区自动测速组 | 可选生成 SG-Auto / HK-Auto url-test 组，由 converter 现场生成并插入主选择组直接选用 |
| AI / 流媒体分流 | AI / 流媒体域名后缀分流组由 converter 每次现场生成（不再是可选叠加层） |
| sboxkit 自更新 | 稳定版 / 预览版双渠道；下载发行版并比对 GitHub API 给出的 SHA-256，试跑校验后切换（系统模式经 dpkg 安装 .deb），失败自动回滚；切到预览版后可一键回退到上一个稳定版 |
| systemd 集成 | 主服务 + 网络自愈 watchdog + 每周更新定时器，统一暂停/启动；Web 控制台走 sing-box 内置的 `:9090/ui/` 路径，支持分组三列视图、折叠、按组测速与节点热切换 |
| 网络自愈 | NetworkManager 钩子 + watchdog：断网/漫游后自动恢复，防重启风暴 |
| 工具 | 网络测试、内核/TUI 日志、主要文件位置、连接信息、内核/geo/sboxkit 更新和双语使用说明 |
| 日志 | 可选写入 `<state>/sboxkit.log`，超过体量上限自动裁剪保留最新内容 |
| 中英双语 | 默认英文启动（部分终端无法正常显示中文），检测到服务未注册时会先触发一次语言选择，主菜单「Language / 语言」随时可再切换，持久化到 `customize.json`；`SBOXKIT_LANG=en\|zh` 可覆盖 |

## 数据目录

（用户模式例外：状态在包目录 `.sboxkit/`，运行时在 `.sboxkit/runtime/`，单元为
`~/.config/systemd/user/` 下的同名用户单元。）

运行期所有数据使用**固定工作目录 `/var/lib/sboxkit`**（不随用户 / HOME 变化，
root 运行的定时器与管理会话看到同一份数据）。该目录归 root、属组为管理员组（`sudo` /
`wheel` / `admin` 中第一个存在的组）：只有 root 可写；订阅、生效配置、`customize.json`
与日志为 0640，管理员组成员（本来就能 sudo）不经 sudo 即可浏览，其他用户无权读取。旧版本
交给普通用户的目录会在升级后首次以 root 运行时（交互启动、watchdog 或定时更新）自动收归 root。
环境变量 `SBOXKIT_HOME` 可覆盖（主要用于测试）。运行时自包含暂存于
`/var/lib/sboxkit-runtime`（生效配置 0600），sing-box 的缓存在 systemd 管理的
`/var/lib/sboxkit-cache`，systemd 单元名为 `sing-box.service` /
`sing-box-watchdog.timer` / `sing-box-update.timer`。

sing-box 默认以 systemd `DynamicUser` 运行：配置经 `LoadCredential` 由 systemd 交付，
文件系统整体只读，可写的只有缓存目录，只保留 `CAP_NET_ADMIN` / `CAP_NET_BIND_SERVICE` /
`CAP_NET_RAW`。非 root 的 sing-box 无权向 systemd-resolved 登记 TUN 的 DNS，单元启动后由
sboxkit 以 root 代为登记（`resolvectl status singbox` 可查看），系统解析照常进入 TUN；watchdog
每轮核对这项登记，丢失时补上。配置按
进程名 / 路径分流（需要读取其他用户的进程信息）、systemd 早于 247，或非 root 身份起不来而
root 可以时，自动改回 root 运行并说明原因。默认不按进程分流；
v0.4.0 及更早部署保存了 tailscale 进程直连，在「配置变更 → 部署设置」清空「绕过进程名」后
即以非 root 运行（Tailscale 自身流量由其策略路由绕开 TUN，不依赖这条规则）。

## 目录结构

```
sboxkit/
├── cmd/sboxkit/          # 入口：子命令分发 + TUI 主菜单
├── internal/
│   ├── tui/                # Bubble Tea 交互组件（select/multiselect/ask/confirm）
│   ├── flows/              # 初始化 / 配置变更 / 运行时管理 / 网络测试 / 卸载 / 节点切换 等流程
│   ├── i18n/               # 中英文界面文案（默认英文，源码中文原文即翻译表 key）
│   ├── converter/          # Clash / sing-box 原生 / base64 → sing-box 配置的核心转换器
│   ├── subscription/       # 订阅：拉取 / 识别（三态）/ 分享链接解析 / manager
│   ├── kernel/  fetchx/    # sing-box 内核·geo 规则集下载（直连优先→代理兜底）与 deb 种子接管
│   ├── uiassets/           # 内置 Web 面板静态资源（go:embed）
│   ├── selfupdate/         # sboxkit 自更新：系统模式经 dpkg 安装 .deb，其余为版本化目录 + 原子符号链接
│   ├── sysd/               # systemd 三组单元（服务/自愈/定时器，模板内嵌）
│   ├── config/  txn/  …    # 定制层存取、事务回滚、路径、防火墙、代理环境变量
├── scripts/install.sh      # 一键安装（随发行版发布，校验 API 摘要）
├── scripts/fetch-deb-deps.sh  # 打包前强制刷新并校验 sing-box 内核与 geo 规则集种子
├── packaging/copyright     # .deb 第三方资产许可与归属
└── .goreleaser.yaml        # tar.gz + .deb（amd64/arm64/armv7）发布流水线
```

架构与设计细节见 [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)；后续改动需遵守
[docs/MODULARITY.md](docs/MODULARITY.md)，避免单个文件持续膨胀。

## 许可

sboxkit 以 [MIT](LICENSE) 发布。随 .deb 与用户模式安装包分发的第三方资产：
sing-box（GPL-3.0，SagerNet/sing-box）、geosite-cn.srs / geoip-cn.srs
（SagerNet/sing-geosite、SagerNet/sing-geoip）。详见 `packaging/copyright`。
