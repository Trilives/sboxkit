# 已完成

## 2026-12-15：v0.4.2 稳定版

- 经用户确认发布正式版。系统包与用户模式包随附的 sing-box 从 v1.14.4 升至
  [v1.14.9](https://github.com/SagerNet/sing-box/releases/tag/v1.14.9)。
  [上游变更](https://github.com/SagerNet/sing-box/compare/v1.14.4...v1.14.9)涉及 TUN 收包与回程路由、
  DNS 并发、FakeIP 和规则集更新。已有部署仍需在「工具 → 更新 → 内核」单独升级现用内核。
- v1.14.9 校验旧 DNS 夹具时先报缺少解析器。对照 v0.3.1 的 `sections.go` 补回精简夹具漏掉的
  DIRECT 和路由默认解析器，保留旧地址过滤规则与原断言。真实内核拒绝旧配置、切换失败保持原状、
  重建后通过校验。未改生成器。用隔离的模拟服务状态在 tmux 复核 README 中的四个菜单画面，内容一致，沿用截图。
- 指定主机上通过格式检查、全量测试、竞态检测、vet、20 组真实内核配置校验、安装脚本测试、
  GoReleaser 配置检查与三架构快照构建。主机无法直连 GitHub API，下载的官方资产和 API 响应经 SSH
  传入隔离目录。首次推送时全局 Git 钩子还自动在本机运行了一次 Go 测试。
- [CI](https://github.com/Trilives/sboxkit/actions/runs/49548947275) 与
  [发布工作流](https://github.com/Trilives/sboxkit/actions/runs/49548948261) 成功。稳定与预览渠道均指向
  [v0.4.2](https://github.com/Trilives/sboxkit/releases/tag/v0.4.2)，说明与标签一致，仅有 main 分支，无预览标签或发行版。
- 全部 11 项 GitHub 摘要与校验清单中的 10 项均通过。逐一解包 amd64、arm64、armv7 的 deb 与用户模式包，
  六份内核与校验过 SHA-256 的上游对应二进制逐字节一致。amd64 在临时 HOME 用发布脚本离线回放安装，
  版本、烟雾测试及使用发布内核与规则集的配置测试均通过。未启动服务或切换实机流量，ARM 仅查包。

## 2026-10-25：v0.4.1 稳定版

- 非 root 的 sing-box 由 sboxkit 代为登记 TUN 系统 DNS（系统模式钩子 + 用户模式系统单元）、watchdog 核对
  TUN DNS、root 单元只认 root 独占的 sboxkit 路径、默认不按进程直连、字段标签英文等，验收记录见以下几节
  （含已撤回的 v0.4.1-beta.1）。
- 预览测试：经用户同意，以 ares 上的实机切换（下一节）作为本轮预览版测试；提交的代码与 ares 上运行、并在
  `machine.md` 主机通过门禁的 0.4.1-beta.2 源码逐文件一致，此后只改了记录与 `VERSION`。
- 发布门禁：`gofmt`、`go vet`、`go test ./...`、`go test -race ./...`、带 sing-box v1.14.4 的真实内核用例、
  安装脚本测试、i18n 覆盖检查（missing=0）在 `machine.md` 主机通过；自 v0.4.0 起 `.goreleaser.yaml` 与依赖未变，
  工作流与安装脚本的改动已随 v0.4.1-beta.1 的发布实际运行过。
- 发布验证：推送 `v0.4.1` 标签后 release 与 CI 工作流成功；10 个资产均与 `checksums.txt` 一致；发布说明为附注
  标签内容；`/releases/latest` 与预览渠道（`/releases` 首项）都指向 v0.4.1（非预发布），远端与本地均无预览版
  标签和发行版，远端只剩 `main` 分支，`releases/latest/download/install.sh` 可取用。在 `machine.md` 主机用发布的
  脚本 `install.sh --user --version 0.4.1` 装到临时目录：SHA-256 校验通过，`sboxkit version` 为 0.4.1、随包内核
  v1.14.4 与规则集；解包（未安装）发布的 amd64 deb：版本 0.4.1、数据段为 `data.tar.gz`、二进制含
  `LoadCredential` 单元模板、`tun-dns --dev` 钩子与 `ConditionPathExists=/sys/class/net/` 条件，随包 sing-box
  1.14.4。临时目录、`~/.local/bin` 链接与 tmux 会话已清理，主机现场与本轮开始前一致。
- README 截图沿用（见下一节，与新截取的逐像素一致）。

## 2026-10-25：ares 切换到内置的 TUN DNS 登记（原 P1，作为本轮预览版的实机测试）

- 经用户同意直接在 ares 上验收，并约定这次实机测试即算预览版已测试。ares 原为 0.4.0（旧版自更新的版本库布局：
  `/usr/bin/sboxkit` → `sboxkit-versions/current`，dpkg 仍记录 0.2.3），sing-box 以 `DynamicUser` 运行，靠用户
  手工加的 `sing-box.service.d/60-resolved-tun-dns.conf` 与 `/usr/local/libexec/sboxkit-resolved-tun-dns` 登记
  TUN DNS。
- 做法：ares 的 TUN 承载本会话自身的 DNS，出问题时无法交互修复，因此改动以独立的 systemd 临时单元执行。动手前
  把版本指针、四个 sing-box 单元、drop-in、手工钩子、NetworkManager 钩子、运行时目录与 `runtime.version` 备份到
  root 独占的 `/var/backups/sboxkit-p1-20261025/`（0700，状态目录另存一份 tar 备查），并先挂上 20 分钟的 dead-man
  定时器：到时整体恢复，只有从仍能联网的会话手动停掉它才保留改动。分三步，每步核对，失败即恢复：
  1. 放入与测试主机门禁同一份源码（逐文件一致）构建的 0.4.1-beta.2，切换版本指针，以 root、空 stdin 打开一次
     `sboxkit` 触发版本变化后的全量同步：单元带 `ExecStartPost=+"/usr/bin/sboxkit" tun-dns --dev singbox --dns
     172.19.0.2`，sing-box 仍以 `sing-box` 动态用户运行，没有记下退回 root；
  2. 删除手工 drop-in 与钩子后重启：`DropInPaths` 为空，只靠内置钩子登记；
  3. `resolvectl revert singbox` 后触发 watchdog：记录 `classification=tun_dns link=singbox action=reregistered`。
  每步都核对链路 DNS 172.19.0.2 / `~.` / 默认路由、`resolvectl query` 经 `singbox` 应答、`api.anthropic.com` 与
  `api.openai.com` 解析 `NOERROR`，以及不设代理变量时 Google 204、Anthropic 405、OpenAI 401。三步全部通过
  （17:14:24–17:14:59），本会话全程经该 TUN 正常运行；之后 sing-box `NRestarts=0`、journal 无告警，停掉 dead-man
  定时器保留改动。备份留到稳定版在 ares 上运行一段时间后再删。
- README 截图：在 ares 上以中文界面按原截图的顺序（主菜单 → 运行时管理 → 主菜单 → 工具）重新截取并渲染，与仓库中的
  `docs/Pictures/sboxkit.png` 逐像素一致（本轮未改菜单），无需替换。

## 2026-10-25：用户模式 TUN 的系统 DNS、watchdog 核对 TUN DNS、root 单元只认 root 独占路径、字段标签英文

- 用户模式 TUN 的系统 DNS（原 P2）：带文件能力的 sing-box 同样无权登记链路 DNS。启用 TUN 时经与 `setcap`
  同一次 sudo 为每个 TUN 链路装系统单元 `sboxkit-tun-dns-<uid>-<链路>.service`（`WantedBy` / `BindsTo`
  链路的设备单元，oneshot 执行三条 `resolvectl`），链路每次出现由 systemd 触发；内容未变不再提权，卸载用户
  服务时移除。没采用 polkit 规则：单元只以 root 对固定链路执行这三条命令，不向该用户开放任何权限。
- watchdog 核对 TUN DNS（原 P3）：系统模式 watchdog 每轮先核对各 TUN 链路的 DNS、路由域 `~.` 与默认路由，
  缺失时补登记，不重启 sing-box；日志 `classification=tun_dns link=<链路> action=reregistered`。
- root 单元的 sboxkit 路径（原 P3）：bootstrap relay、watchdog、周更定时器与 TUN DNS 钩子只写入 root 独占的
  路径（路径、链接目标及各级上级目录归 root 且组和其他人不可写），否则拒绝并提示改用 deb 或
  `/usr/local/bin`。检查在服务部署的前置阶段完成：首轮演练中它放在同步中途，事务回退后又重同步失败，提示
  「回退有 1 项失败，请手动检查」（实际什么都没改）；移到前置阶段后只还原状态文件、报一次错。README 的
  源码构建一节补充了 `sudo install` 步骤。
- 配置字段标签（原 P3）：补齐 13 条英文翻译；新增单元测试遍历 `ListFields` / `BoolFields` / `ScalarFields`，
  任何标签在英文界面查不到翻译即失败。
- 验证（`machine.md` 主机，源码与本地一致）：`gofmt`、`go vet`、`go test ./...`、`go test -race ./...`、
  带 sing-box v1.14.4 的真实内核用例、安装脚本测试、i18n 覆盖检查（missing=0）通过。实地演练（TUN 开启，
  Clash 夹具，Proxy 组切到 DIRECT）：
  - 系统模式（v0.4.0 deb + 新版二进制，直接初始化）：非特权单元带钩子，解析经 `singbox`（回归）；部署设置与
    分流增强两屏标签全部为英文；`resolvectl revert singbox` 后解析改经 `wlp8s0`，手动触发一轮 watchdog 即记录
    `action=reregistered`，解析回到 `singbox`，sing-box 的 PID 与 `NRestarts=0` 不变；链路已登记时 watchdog
    不记任何 `tun_dns` 日志；
  - 以 `sudo /tmp/…/sboxkit` 启动：网络自愈修复被拒并提示（主服务不受影响），「重新生成配置」在前置阶段被拒，
    单元哈希、sing-box PID 与链路 DNS 均不变；
  - 用户模式（按 user-mode 包布局组装，`sudo -k` 后初始化）：一次 sudo 完成 `setcap` 与 DNS 单元，单元已启用并在
    链路出现时执行成功，解析经 `singbox`；`systemctl --user restart` 与 `kill -9`（自动重启）后单元各再执行一次，
    新链路照常登记；`sudo -k` 后「重新生成配置」不再请求 sudo；卸载时请求一次 sudo 移除单元及设备单元的
    `.wants` 链接。演练中 `systemctl enable` 对尚不存在的设备单元打印警告，已改为 `--quiet`（在主机上用临时
    单元确认该选项会屏蔽这条警告）。
  - 演练后两种模式均已卸载清除，现场与演练前一致（见下）。
- 复核（独立安全评审）后修正：
  - 原生订阅关闭「按 sboxkit 规则重建」时原样信任其 TUN 入站，`interface_name` 可以写成 `eth0` 等已有网卡，
    用户模式的 root 单元会随该网卡每次出现改写系统 DNS（系统模式的钩子与 watchdog 同理）。现在只登记内核
    导出 `tun_flags` 的 TUN 设备：钩子与 watchdog 在 Go 中检查，用户模式单元带
    `ConditionPathExists=/sys/class/net/<链路>/tun_flags`。
  - 用户模式单元在 systemd 244+ 加 `Restart=on-failure`（设备单元可能先于 systemd-resolved 认出链路）；更早的
    版本拒绝加载带 `Restart=` 的 oneshot，不加。
  - 关闭 TUN 或改了接口名后，同步时移除本用户不再需要的单元。
  - 含多个 TUN 入站时改用 root：每个钩子依次各等至多 1 分钟，合计可能超出启动时限而被误判为非 root 起不来。
  - 未改：`trustedExecutable` 不检查符号链接链中间一跳所在的目录（需要 root 先建出指向用户目录的链接，评审
    定为低）；钩子与 watchdog 仍可能登记同名的其他 TUN（如 `tailscale0`），只在原生订阅被原样信任时才会出现。
  - 修改后重跑全部门禁（通过）并第二轮演练：系统模式钩子照常登记、watchdog 补登记照常；`sboxkit tun-dns`
    对已启用的 dummy 链路等满 60 秒后以 1 退出、未写入任何 DNS；用户模式单元带新条件与重试、照常登记；停掉
    sing-box 后建一个名为 `singbox` 的 dummy 链路，单元因条件不满足被跳过、链路无 DNS；把 `resolvectl` 临时绑定为
    `/bin/false` 时单元重试 9 次后停在 failed，恢复后登记成功；关闭 TUN 后重新生成配置，请求一次 sudo 移除了单元与
    `.wants` 链接，随后卸载不再请求 sudo。主机再次卸载清除，现场与演练前一致。
- 未覆盖：用户模式 watchdog 不核对 TUN DNS（不是 root，无权登记；由设备单元在链路出现时登记）；链路名含 `-`
  的用户模式 TUN 只提示不装单元（单元名需转义）；systemd 早于 244 的主机（单元不带重试，单元测试覆盖）；
  开机自启时序（未重启主机）。
- 另见：初始化在服务启动后已自动装好网络自愈，随后仍询问「是否安装网络自愈」（用户模式可见，旧行为，未改）。

## 2026-10-25：撤回 v0.4.1-beta.1，非 root 的 TUN 代为登记系统 DNS

- 事故：v0.4.1-beta.1 发布后按用户要求清空 ares 的 tailscale 绕过进程名（直接在 ares 上操作，没有先在测试主机
  以同一模式演练），sing-box 随即从 root 切换为 `DynamicUser`，ares 系统解析约 25 分钟不可用，用户重启服务并
  手工修正后恢复。原因：sing-box 以 root 运行时经 D-Bus 为 TUN 链路登记 DNS（resolved 日志
  `singbox: Bus client set DNS server list to: 172.19.0.2`、路由域 `~.`、默认 DNS 路由）；非 root 时
  systemd-resolved 拒绝这些调用，sing-box 不报错、单元保持 active，身份切换检查与 watchdog 都看不出异常，
  系统解析却仍走 Wi-Fi 路由器。v0.4.0 中没有进程规则的 TUN 部署同样受影响；此前默认的 tailscale 进程规则使
  多数部署仍以 root 运行，掩盖了问题。用户在 ares 上加了 `ExecStartPost=+` 的临时钩子（仍在，见 Todo）。
- 处理：按用户要求撤回 v0.4.1-beta.1（删除 Release 与标签；`/releases` 首项与 `/releases/latest` 均回到
  v0.4.0，旧资产链接 404）。保留非 root 运行，非特权单元为每个 TUN 入站加
  `ExecStartPost=+/usr/bin/sboxkit tun-dns --dev <链路> --dns <地址>`，由 sboxkit 以 root 代为登记，与 sing-box
  以 root 运行时的登记一致（设计见 `docs/ARCHITECTURE.md`）。无法确定 TUN 链路名或 DNS 地址时改用 root；
  同步时非特权单元内容有变即复核运行身份，钩子失败会退回 root。
- 验证（`machine.md` 主机，systemd 255、resolved stub 模式，与 ares 相同）：`gofmt`、`go vet`、`go test ./...`、
  `go test -race ./...`、带 sing-box v1.14.4 与 ares 现用规则集的真实内核用例、安装脚本测试、i18n 覆盖检查通过；
  新包 `internal/tundns` 覆盖率 77%（未覆盖的是调用 systemctl / resolvectl 的薄封装，由实地演练覆盖）。以发布的 v0.4.0 deb 开启 TUN 实地演练（Clash 夹具经回环 http.server 提供，Proxy 组经
  Clash API 切到 DIRECT），以 `resolvectl query` 显示的应答链路判断解析路径：
  - v0.4.0、root（默认 tailscale 进程规则）：链路 DNS 172.19.0.2 / `~.` / 默认路由，经 `singbox` 应答；
  - v0.4.0 清空进程名后（非 root）：链路无 DNS，解析经 `wlp8s0` 应答，复现 ares 事故；
  - 换上新版本后打开管理界面（版本变化触发全量同步）：单元带钩子，sing-box 以 `sing-box` 动态用户运行，
    resolved 记录三条 `Bus client set …`，解析经 `singbox`，未退回 root；
  - `systemctl restart` 与 `kill -9`（自动重启，`NRestarts=1`）后钩子均重新登记（新 ifindex）；
  - 加入进程名 → root 单元（无钩子，sing-box 自行登记）→ 清空 → 非特权单元带钩子、解析经 `singbox`，即 ares
    出事的路径；
  - 链路不存在时 `tun-dns` 重试后以 1 退出，非法链路名以 2 退出，对现有链路重复执行无副作用。
- 复核（独立评审）后补充：`systemctl restart` 会等 `ExecStartPost` 结束，钩子失败表现为重启命令报错，原先在
  `verifyIdentitySwitch` 之前就返回、不会退回 root；改为把重启报错交给它按「没能启动」处理。链路等待由 10 秒
  放宽到 1 分钟（sing-box 先初始化出站与规则集才启动 TUN），按截止时间计算并给每次调用限时 10 秒；
  systemd-resolved 处于启动中也照常登记。修改后在同一主机重跑全部门禁（通过）并第二轮演练：新版本直接初始化
  （`Install` 路径，表单默认不填进程名）即为带钩子的非特权单元、解析经 `singbox`；把 `resolvectl` 临时绑定为
  `/bin/false` 后清空进程名触发 root → 非 root：钩子重试 60 秒后失败，`systemctl restart` 报错，随即改回 root 并
  记下本版本（`runtime.identity-fallback` 为 `0.4.1-beta.2`），同步照常完成；解除绑定后 root 自行登记、解析经
  `singbox`。两轮后主机均已卸载清除，现场与演练前一致。
- 演练中 NetworkManager 的连通性检查经 TUN 失败（夹具节点为占位地址、远程 DNS 直连不可用），Wi-Fi 默认路由
  metric 被加罚到 20600；卸载后强制复查恢复为 600。
- 未覆盖：开机自启时的时序（未重启主机；systemd-resolved 排在 `network.target` 之前，主服务排在
  `network-online.target` 之后）；systemd-resolved 未运行的主机（单元测试覆盖）；用户模式 TUN（同样受影响，
  记入 Todo）。

## 2026-10-25：清理 ares 临时修正、默认不按进程直连与 v0.4.0 后的小问题（v0.4.1-beta.1，已撤回）

- ares 临时修正（原 P0 两项）：ares 已升级到 0.4.0，生成的中继单元自带 `AF_NETLINK`，订阅配置的
  `dns-proxy` 自带 `detour=Proxy`。以独立的 systemd 临时单元执行（失败自动恢复）：备份后删除
  `sing-box-bootstrap-dns.service.d/override.conf`、`sing-box.service.d/50-remote-dns-detour.conf` 与
  `/usr/local/libexec/sboxkit-remote-dns-detour`，`daemon-reload` + `reset-failed` 后重启。复验全部通过、
  未触发恢复：两个单元 active、`NRestarts=0`、无 drop-in；中继生效的 `RestrictAddressFamilies` 含
  `AF_NETLINK`，经中继解析节点域名 `NOERROR`；不设代理变量时 TUN 下 `api.anthropic.com`、
  `api.openai.com` 解析 `NOERROR`，Google 204、Anthropic 405、OpenAI 401；本次 Claude Code 会话即经该 TUN
  运行。备份在确认稳定后删除。
- 默认不按进程直连（原 P2）：`bypass_process_names` 默认改为空，启用 TUN 的默认部署不再需要 root。依据：
  ares 上 Tailscale 在线（6 个节点在线）时，其策略路由（fwmark `0x80000`，优先级 5210–5270）先于
  sing-box 自 9000 起的规则，Clash API 连接列表中没有任何 Tailscale 连接，tailnet 网段也已在
  `route_exclude_address` 中排除。旧部署保存的旧默认值升级不改写，在「配置变更 → 部署设置」清空即可；
  初始化表单的示例改为非 Tailscale 进程。
- 残留 `SUDO_UID` 误判（原 P3）：防循环提权改为看 `SUDO_COMMAND` 是否正是 sboxkit（`execx.reexecutedBySudo`）；
  从 sudo 打开的 root shell 里 `su` 回普通用户时照常提权，sudo 仍未给 root 时照旧报错不循环。
- 订阅地址自动识别本地路径（原 P3）：初始化表单与「添加订阅」中，不带 scheme 的输入不论所选类型都按本地
  文件导入（本地导入按内容识别 Clash / sing-box / base64，选 sing-box 时仍按「是否重建」处理，不经代理拉取）；
  初始化表单当场拒绝非 http(s) 地址与不存在的路径并提示 http(s)；选「本地文件」却填远程地址时报错。
- 预览版切回稳定版的提示（原 P3）：稳定渠道版本低于当前版本时提示「稳定版 %s 早于当前版本 %s，切换到稳定版？」；
  版本比较改为数值相同时正式版高于其预发布版本（0.4.1 高于 0.4.1-beta.1），回退缓存选择同样受益。
- 发布预览版前发现：nfpm 按 Debian 习惯把预发布后缀写成 `~`（deb 控制字段为 `0.4.1~beta.1`，资产名仍是
  `sboxkit_0.4.1-beta.1_linux_<arch>.deb`，已在 goreleaser 二进制内的模板中确认）。从预览版更新失败时，
  撤销会按 `v0.4.1~beta.1` 查找发行版而失败。读取 dpkg 版本时换回 `-`；安装脚本判断「已安装」时反向换算
  （原先总是重装，无害）。
- 按用户要求去掉管理界面以当前用户打开时的「以当前用户浏览：…」提示及其翻译（README 的权限表已说明）。
- 验证（`machine.md` 主机）：`gofmt`、`go vet`、`go test ./...`、`go test -race ./...`、带 sing-box v1.14.4 与
  ares 现用规则集的真实内核用例、安装脚本测试、i18n 覆盖检查通过。以 `0.4.1-beta.1` 版本号构建、
  `SBOXKIT_HOME` 指向临时目录，在 `sudo -s` 后 `su ordin` 的 shell（残留 `SUDO_UID=1000`、
  `SUDO_COMMAND=/bin/bash`）中：TTY 与非 TTY 均经 sudo 提权成功；Clash 类型填本地路径时读取本地文件生成
  订阅（列表显示 `local`）；稳定渠道显示新提示；初始化表单 TTY 与非 TTY 均拒绝 `example.com/sub`、
  `ftp://…` 并接受文件路径，TUN 直连进程名默认为空；取消初始化后主机没有 sing-box 单元。
- 未覆盖：sudoers `runas_default` 指向他人的真实循环场景（单元测试覆盖）；Codex 本身的交互（只验证了 API
  可达）；订阅刷新的联网拉取（需用户开放拉取，生成部分与重建同一路径）。ares 的 dpkg 仍记录 0.2.3、
  `/usr/bin/sboxkit` 仍是旧版自更新的符号链接，下次自更新经 dpkg 安装后自动归位。

## 2026-10-25：v0.4.0 稳定版

- 按需提权、dpkg 自更新、下载摘要校验、sing-box 非 root 运行与一键安装脚本，验收记录见下一节。
- 发布门禁：`gofmt`、`go vet`、`go test ./...`、`go test -race ./...`、带 sing-box v1.14.4 的真实内核用例、
  安装脚本测试、i18n 覆盖检查在 `machine.md` 主机通过，`goreleaser check` 与快照构建通过；提交的代码与主机上
  验证的 0.4.0-rc4 源码逐文件一致（此后只改了文档、记录与 `VERSION`）。
- 发布验证：推送 `v0.4.0` 标签后 release 与 CI 工作流成功；10 个资产（新增 `install.sh`）均与 `checksums.txt`
  一致；`/releases/latest` 与预览渠道（`/releases` 首项）都指向 v0.4.0，`releases/latest/download/install.sh`
  可取用。在 `machine.md` 主机用发布的脚本 `install.sh --user --version 0.4.0` 装到临时目录：SHA-256 校验通过，
  `sboxkit version` 为 0.4.0、随包内核 v1.14.4；解包（未安装）发布的 amd64 deb：摘要一致、数据段为
  `data.tar.gz`、版本 0.4.0、二进制含 `LoadCredential` 单元模板。临时目录与 `~/.local/bin` 链接已清理。
- 发布说明：release 工作流写入的是提交信息而不是标签说明——actions/checkout 最后以
  `+<sha>:refs/tags/<tag>` 取回触发的标签，附注标签被换成轻量标签（在主机上按任务日志中的 git 命令复现）。
  v0.4.0 的发布说明已改为标签内容；工作流改为先强制取回标签对象。v0.3.1–v0.3.3 的发布说明同样受影响，未改动。

## 2026-10-25：按需提权、dpkg 自更新、下载摘要校验、sing-box 非 root 运行与一键安装脚本（v0.4.0）

- 按需提权（用户选定「Only when changing」）：系统模式下交互菜单先以当前用户打开，查看状态、信息、日志、
  诊断、网络测试与实时切换节点无需密码；第一次选择改动操作时先 `sudo -v`，再以
  `sudo -- /usr/bin/sboxkit --resume=<入口>` 重新执行并直接进入该操作，此后整个会话保持 root；授权失败或
  取消时留在原菜单。状态缺失、不归 root、不可读、服务未安装、版本变化需同步运行时资源或自愈需修复时，启动即
  提权并说明原因。改动状态的子命令启动即提权，`nettest` / `diagnose` / `version` 以当前用户运行。状态目录
  归 `root:<管理员组>`（sudo / wheel / admin），目录 setgid，凭据文件 0640、目录 0750，TUI 日志裁剪后保持
  0640；状态目录没能收归 root 时 `healthcheck` 直接失败退出，不以 root 读取其中文件；系统模式下拒绝以 root
  使用指向普通用户属主目录的非默认 `SBOXKIT_HOME`。
- dpkg 自更新（`internal/selfupdate/debpkg.go`）：dpkg 安装的 `/usr/bin/sboxkit` 不再改写成指向版本库的
  符号链接。下载同版本 .deb 并按 API 摘要校验，以纯 Go 的 ar + data.tar.gz 解析解出包内二进制（体积上限
  256 MiB）试跑并做兼容自检，再 `dpkg -i`（dpkg 锁被占用时重试）；撤销更新与回退稳定版即重新安装缓存的
  .deb，缓存每次使用前重新比对 API 摘要，不符即删除并重新下载；清理时按语义版本保留当前、上一个与
  `last-stable`。旧版自更新留下的符号链接与版本库在第一次经 dpkg 安装后清理。apt 仓库经评估暂不提供
  （理由见 `docs/ARCHITECTURE.md` §8）。
- 下载摘要校验（`internal/kernel/integrity.go`）：内核与 sboxkit 发行包比对 release API 的 `digest`，
  geo 规则集比对 contents API 的 git blob 对象名；期望摘要只向 `api.github.com` 查询、从不经镜像。缓存同样
  校验；拿不到摘要时经镜像下载直接拒绝，直连只依赖 TLS。强制更新遇到与摘要相符的缓存直接复用（此前会
  重新下载且误报「丢弃无效缓存」）。
- sing-box 非 root 运行（`internal/sysd/identity.go`）：系统单元默认 `DynamicUser=yes`，配置经
  `LoadCredential` 交付，`ProtectSystem=strict`，唯一可写目录为 `StateDirectory=sboxkit-cache`，只保留
  `CAP_NET_ADMIN` / `CAP_NET_BIND_SERVICE` / `CAP_NET_RAW`；系统模式丢弃 `log.output`。配置含按进程分流、
  systemd 早于 247，或非 root 身份起不来而 root 可以时保留 root 并说明原因（后者在
  `state/runtime.identity-fallback` 记下版本）；两种身份都起不来时报错并回退到原配置。生成器只在启用 TUN
  时生成按进程直连规则（此前默认配置因 tailscale 规则总是以 root 运行）。sboxkit 重启主服务前先对主服务与
  relay `reset-failed`。
- 一键安装脚本 `scripts/install.sh`（随发行版发布并列入 `checksums.txt`）：检测架构、按 API 摘要校验（只在
  直连时退回 `checksums.txt`），把 .deb 复制到 root 独占的临时目录再次校验后交给 `dpkg -i`；`--user` 解压到
  `~/.local/share/sboxkit` 并在 `~/.local/bin` 建链接；支持 `--version`、`--mirror`（仅 https）、`--dir`、
  `SBOXKIT_MIRROR`，`GITHUB_TOKEN` 只发给 `api.github.com`；下载中断续传。CI 运行 `scripts/test-install.sh`。
- 清理：删除 31 条代码中已不存在的翻译条目；`.gitignore` 去掉 Python 时代的条目；README 预览图按当前中文
  界面重新截取（运行时管理不再含「更新」，工具新增故障诊断与更新）。
- 测试：新增 `selfupdate/debpkg_test.go`、`kernel/integrity_test.go`、`sysd/identity_test.go`、
  `flows/elevation_test.go`、`converter` 进程直连用例、`execx/log_test.go` 权限用例、`scripts/test-install.sh`
  等；`gofmt`、`go vet`、`go test ./...`、`go test -race ./...`、带 sing-box 1.14.4 的真实内核用例、安装脚本
  测试、i18n 覆盖（缺失 0、无效条目 0）在 `machine.md` 主机通过（源码与本机工作区逐文件哈希一致）；
  `goreleaser check` 与快照构建通过，`install.sh` 列入 `checksums.txt`，deb 的数据段为 `data.tar.gz`。
  主机未安装 shellcheck。
- 远程验收（`machine.md` 主机，系统模式，0.4.0 快照 deb）：
  - 安装脚本：系统模式装 v0.3.3 成功；sudo 等待密码期间替换下载文件被拒绝（「验证后包被改动，未安装」），无
    残留。`--user` 经主机代理 51 秒装好并校验 SHA-256，重复执行拒绝覆盖，随后移除。
  - 从 v0.3.3 升级：旧的用户属主状态由 root watchdog 收归为 `root:sudo`（setgid，凭据 0640）。首次运行说明
    「sboxkit 版本已变化」后提权并同步；再次运行免密进入浏览模式，普通用户实时切换节点成功。「固定节点」连续
    输错 3 次密码留在原菜单，输对后以 `--resume=runtime/pin` 直接进入固定节点。
  - 重新生成订阅后按进程规则消失，单元改为 `DynamicUser`（uid 61915，配置来自
    `/run/credentials/sing-box.service/config.json`），NRestarts 0，面板 200，节点选择保留，缓存迁到
    `/var/lib/private/sboxkit-cache`。
  - 摘要校验：直连 `assets-update` 26 分钟后摘要一致；本地真实镜像成功；镜像篡改内核被拒绝（期望与实际摘要
    均列出），只篡改 geosite 同样被拒绝，两次运行时内核与规则集都未改变、服务保持运行。
  - dpkg 自更新：按旧版自更新布局（`/usr/bin/sboxkit` → 版本库）从「工具 → 更新」进入（提权后直达
    `tools/update`），稳定渠道下载 v0.3.3 .deb 并校验 SHA-256、兼容自检后经 dpkg 安装；`/usr/bin/sboxkit`
    恢复为普通文件，版本库删除，.deb 缓存于 `downloads/packages/`，`last-stable` 为 0.3.3。重装快照后「回退
    到稳定版」直接使用校验通过的缓存；篡改缓存后改为重新下载（确认后中止：快照版保持、篡改的缓存已删除）。
  - TUN 非 root：原生配置直通（含 `log.output`）以动态用户运行，进程能力仅上述三项，`sbktest0`、策略路由与
    2022 路由表生效，访问 198.18.250.10 经 `inbound/tun` 进入，mixed 端口 204；`log.output` 被丢弃并提示，
    未创建日志文件。含 `process_name` 的配置保持 root 并说明原因。
  - 验收中发现并修复：systemd 255 在服务等待自动重启时 `systemctl restart` 不清零 `NRestarts`（实测 17 次后
    重启仍为 17），旧的健康判断要求为 0，使 root 回退被误判为同样失败；两种身份都失败时仍提示同步成功；连续
    重启使 relay 触发 `start-limit-hit`，回退后的同步报「A dependency job failed」。修复后复验：mixed 监听
    已被 sshd 占用的 22 端口（两种身份都失败）→ 报错并整体回退到原配置，主服务与 relay 运行、不记录回退；规则集
    只有 root 可读 → 非 root 失败、root 成功并记下 `0.4.0-rc4`；有记录时切换保持 root 并说明；删除记录后
    重新以动态用户运行，NRestarts 0。
  - 普通用户（清空 sudo 缓存）：信息、日志（journal 与 0640 的 TUI 日志）、故障诊断、网络测试、
    `diagnose --json` 均无需密码。非 TTY：管道浏览正常；管道选择改动操作时 sudo 无终端可读密码，留在菜单并正常
    退出；`sboxkit pause` 无终端时退出码 1、服务不变。
  - 卸载（全选）后 purge：状态、运行时、缓存目录（含 `/var/lib/private` 下的实体）、单元与 NM 钩子均删除，
    TUN 消失；仅 tmpfs 上的 `/run/sboxkit` 残留（与 v0.3.3 观察一致），手动删除。
  - 恢复：停止 tmux 与回环 HTTP 服务，删除测试目录、root 下的测试规则集与 Go 遥测目录；与验证前快照比对一致。
  - 未覆盖：篡改缓存后重新下载的完整过程（经验证的下载与 dpkg 安装已由首次自更新覆盖）；arm64 / armv7
    仅构建；用户模式服务本身（本轮只验证安装脚本的 `--user` 安装）。
- 已知限制：启用 TUN 且保留默认 `bypass_process_names`（tailscale）时仍以 root 运行；从 sudo 打开的 root
  shell 里 `su` 回普通用户时残留的 `SUDO_UID` 会干扰按需提权。见 [`Todo.md`](Todo.md)。

## 2026-10-24：系统模式特权边界收口——root 只执行、只信任 root 属主的文件（v0.4.0）

- 问题：`/var/lib/sboxkit` 经 sudo 创建后交回调用者属主，而 root 运行的 watchdog（每 2 分钟）与周更定时器
  执行经其中版本库解析的 `/usr/bin/sboxkit`、读取其中的设置并写日志（不带 `O_NOFOLLOW`）；该用户身份下的
  任意进程都能免密拿到 root。订阅原文与生成配置以 0644 存于 0755 目录，其他本地用户可读节点凭据。
- 方案（用户选定「启动时整体提权」）：系统模式下交互菜单与读写状态的子命令启动时经
  `sudo [SBOXKIT_*=…] -- <调用路径> 参数…` 以 root 重新执行（`cmd/sboxkit/privilege.go`、
  `execx.ReexecAsRoot`）；`version` / `help` / `diagnose` 保持普通用户，后者只读 `/run/sboxkit`，
  语言仅取 `SBOXKIT_LANG`。状态目录只归 root（0755；订阅 0700，生效配置 / `customize.json` / 日志 0600）。
- 迁移：每个 root 入口（含 watchdog 的 `healthcheck`）在读取状态前调用 `paths.SecureTree`：目录先改属主再列
  内容；非 root 属主、组/其他可写或多硬链接的文件以新 inode 重建（旧写句柄失效）；指向树外的符号链接与
  FIFO 等删除；已合规时只做一遍 lstat。收归失败的那次运行不读 `customize.json`、不写日志。日志以
  `O_NOFOLLOW` 打开、裁剪经临时文件改名。root 代 `SUDO_USER` 改写 `~/.bashrc` 时拒绝符号链接、硬链接与
  非本人文件（`proxyenv.writeOwnedFile`），`~/` 展开指向 `SUDO_USER`。移除「也可以直接用 sudo 启动」提示。
- 测试：新增 27 个用例（`paths/secure_test.go`、`execx/elevate_test.go`、`execx/log_test.go`、
  `proxyenv`、`flows/system_state_test.go`、`cmd/sboxkit/privilege_test.go`）；`gofmt`、`go vet`、
  `go test ./...`、`go test -race ./...`、带 sing-box 1.14.4 的真实内核用例、i18n 覆盖检查（缺失 0）在
  `machine.md` 主机通过（源码与本机工作区逐文件哈希一致）；本机只做编译与 `git diff --check`。
- 远程验收（`machine.md` 主机，系统模式，TUN 关闭，本地 Clash 订阅文件）：
  - v0.3.3 复现（发布 deb）：普通用户开启 `enable_file_log` 并把 `sboxkit.log` 换成指向 `/etc` 下新文件的链接，
    同一次 watchdog 运行由 root 在 `/etc` 创建该文件并写入日志；按自更新布局让 `/usr/bin/sboxkit` 解析进版本库
    （`ln` 一步按旧版自更新经 sudo 执行）后替换版本库二进制，watchdog 以 `uid=0(root)` 执行了用户的脚本。
  - 自更新升级路径：普通用户按旧版自更新写入新构建并切换 `current`，并预埋日志链接、FIFO 与持有
    `config.json` 写句柄的进程；新二进制的首次 watchdog 运行即把整棵树收归 root，链接与 FIFO 删除、
    `/etc` 目标未创建，`config.json` 换为新 inode（旧句柄写入落在 `(deleted)` 孤立 inode，生效配置不含注入
    内容）。此后普通用户改日志 / `current` / 版本库二进制 / `customize.json`、读订阅与配置、建 FIFO 均被拒绝。
  - `.deb` 升级路径：状态改回用户属主并预埋日志链接后 `dpkg -i` 快照包，下一次 watchdog 完成同样的收归。
  - 交互：tmux 真实 TTY 下普通用户运行 `sboxkit` 提示后请求一次 sudo，菜单以 root 运行，版本变化同步、
    工具 → 信息正常；管道非 TTY 运行正常退出；`NO_COLOR=1 SBOXKIT_LANG=zh` 经 sudo 透传（首轮把变量放在
    `--` 之后导致 sudo 将其当作命令，已修正并复验）；全新安装创建 `root:root` 状态目录。
  - 恢复：卸载（全选）并 purge，删除状态 / 运行时 / `/run/sboxkit`、测试目录、复现产物、tmux 会话与 Go 遥测
    目录，与验证前快照逐项比对一致。
- 已知限制（当时）：自更新升级窗口、收归前已被篡改的内容会被保留、内核下载未校验——均在同一版本中处理，
  见上一节。发布前又按用户选择改为「按需提权」，状态目录改为 root 属主、管理员组可读（0640 / 0750），
  本节的「启动时整体提权」与 0600 / 0700 权限已被取代。

## 2026-10-24：v0.3.3 稳定版

- sboxkit 版本变化（自更新、回退、apt 升级或换包）后首次交互运行，整体同步一次全部运行时资源（服务单元、
  bootstrap DNS relay、Web 面板、内核与规则集、运行时配置）；版本未变时不读 root 专属运行时目录、不请求
  授权，修复系统模式下每次运行都提示「检测到内置 Web 面板有更新」并要求 sudo。验收记录见下一节。
- 发布门禁：`gofmt`、`go vet`、`go test ./...`、`go test -race ./...`、带 sing-box v1.14.4 的真实内核用例、
  `git diff --check`、i18n 覆盖检查在 `machine.md` 主机通过；自 v0.3.2 起 `.goreleaser.yaml`、工作流、打包脚本
  与依赖未变，构建由 release 工作流完成。
- 发布验证：推送 `v0.3.3` 标签后 release 与 CI 工作流成功（CI 随包 sing-box v1.14.4，带真实内核跑全部测试）；
  9 个资产均与 `checksums.txt` 一致；`/releases/latest` 与预览渠道（`/releases` 首项）都指向 v0.3.3。在
  `machine.md` 主机解包（未安装）发布的 amd64 deb：`sboxkit version` 为 0.3.3、随包内核 1.14.4，二进制含版本
  变化同步提示、不再含旧的面板过期提示；临时目录已清理。

## 2026-10-24：版本变化后整体同步运行时资源（修复每次运行都提示更新 Web 面板）

- 根因：系统模式运行时目录 `/var/lib/sboxkit-runtime` 为 `root:root 0700`，交互启动时以普通用户比对
  `ui/` 内容必然读取失败，面板每次都被判为过期，于是每次运行都请求 sudo 并重写面板。
- 修复（`internal/sysd/runtime_version.go`）：`SyncAndRestart` / `Install` 成功后把当前 sboxkit 版本记入
  `state/runtime.version`（0644）；交互启动的 `sysd.ReconcileRuntime` 只比较该记录与当前版本，不同时整体
  同步一次（服务单元、bootstrap DNS relay、Web 面板、内核与规则集、运行时配置），相同则不读运行时目录、
  不请求授权。服务未安装或已暂停时不同步；同步失败不记版本，下次启动重试。移除面板专用的
  `RefreshPanelIfStale`；自更新 / 回退成功提示补充「下次运行自动同步运行时资源」。
- 测试：新增 `runtime_version_test.go`（升级后同步一次、无记录的旧部署、同版本不动、未安装 / 暂停跳过、
  失败重试、记录可读）；`gofmt`、`go vet`、`go test ./...`、`go test -race ./...`、带 sing-box 1.14.4 的真实
  内核用例、`git diff --check`、i18n 覆盖检查通过（本机与 `machine.md` 主机各跑一遍）。
- 远程验收（`machine.md` 主机，系统模式，v0.3.2 deb，TUN 关闭、合成订阅经本机回环 HTTP 提供）：
  - v0.3.2 复现：连续三次运行都提示「检测到内置 Web 面板有更新」并请求 sudo，`ui/index.html` 每次被重写；
    普通用户对 `/var/lib/sboxkit-runtime/ui` 为 `Permission denied`。
  - 换入新构建（0.3.3-dev，模拟 apt 升级）：首次运行提示「sboxkit 版本已变化（? → 0.3.3-dev）」，授权一次后
    单元、运行时配置、bootstrap DNS、面板、内核与规则集全部重新部署，主服务与 relay 重启，记录写为
    0.3.3-dev；此后两次运行（清空 sudo 缓存）直接进菜单，无提示、无授权、文件与服务启动时间不变。
  - 暂停服务后换入 0.3.3-dev2：运行不同步、服务保持停止；恢复后再运行同步一次（0.3.3-dev → 0.3.3-dev2）。
    同步时拒绝授权则记录不变，下次启动重试成功。root 写入的记录（模拟周更定时器）可被普通用户的同步替换。
  - 恢复：经 sboxkit 卸载（全选）后 purge deb，清除空状态目录、`/run/sboxkit`、测试目录、回环 HTTP 与 Go
    遥测目录；与验证前快照比对一致（防火墙哈希仅计数器变化，无 sboxkit 规则；无残留监听端口）。
  - 观察：卸载「清理所有订阅与配置」后仍留下空的 `/var/lib/sboxkit` 与 tmpfs 上的 `/run/sboxkit`。

## 2026-10-24：v0.3.2 稳定版

- 生成的 DNS 地址过滤迁移到 sing-box 1.14 响应匹配（`evaluate` + `match_response` + `respond`），修复含 hosts
  CNAME / FakeIP + `geoip-cn` 的订阅在 1.14.x 下 `check` / 启动失败；生成器自此要求 sing-box ≥ 1.14.0。
- 导入、刷新、重建、切换订阅以及内核 / 规则集 / sboxkit 更新前，先用即将部署的内核与规则集执行 `sing-box check`；
  不兼容时说明所需版本与影响并提议同时更新相关组件，拒绝或无法升级时保持原组合运行；服务同步的校验前移到
  覆盖运行时文件、停止旧服务之前。验收记录见下方两节。
- 发布门禁：`gofmt`、`go vet`、`go test -race ./...`、带随包 sing-box v1.14.4 的 `go test ./...`（含真实内核用例）、
  脚本 `bash -n`、`goreleaser check` 与三架构快照构建（tar.gz / deb / 用户模式包）通过；快照用户模式包与 deb 的
  随包内核为 v1.14.4，包内二进制含 `compat-check`。DNS 迁移提交单独检出后 `go test ./...`（1.14.1 / 1.14.3）通过。
- 发布验证：推送 `v0.3.2` 标签后 release 工作流成功（CI 随包 sing-box v1.14.4）；9 个资产均与 `checksums.txt`
  一致；`/releases/latest` 与预览渠道（`/releases` 首项）都指向 v0.3.2。删除 18 个历史预发布及其标签，
  仓库仅保留 `main` 分支与 13 个稳定版标签。

## 2026-10-24：导入、重建和更新前校验配置与内核兼容性

- 部署前闸门（`internal/compat`、`internal/deploy`）：订阅添加 / 刷新 / 重建 / 切换与「本地文件覆盖」
  导入先在内存生成候选配置，用即将部署的内核与规则集在私有临时目录 `sing-box check`（`external_ui`、
  `cache_file` 重定向到校验目录，规则集路径换成暂存文件，相对路径先转绝对）；通过后才经
  `deploy.Apply` 一个事务写入订阅原文 / 生成配置 / meta / `config.json` / active 指针并同步服务。
  失败时提示内核版本、校验输出与处理方向（旧内核不认识新写法 → 更新内核；新内核弃用 / 要求
  `match_response` → 更新 sboxkit 后重新生成）。状态文件改为同目录临时文件 + 改名的原子写入。
- 服务注册 / 同步：前置检查 → 暂存运行时配置 → 用部署后实际运行的内核校验 → 提权，全部通过后才
  覆盖运行时文件、停止或替换旧服务；这一阶段失败以 `sysd.PrecheckError` 返回，不删除既有 unit 或
  运行时文件。运行时已被改动后的失败（如重启失败）先还原状态路径，再按还原后的状态重新同步；
  重新同步也失败时一并报告。「重新初始化」不再预先卸载服务。
- 组件更新（`internal/flows/upgrade.go`、`internal/kernel/stage.go`、`internal/selfupdate/prepare.go`）：
  内核 / 规则集先暂存到 `state/downloads/staged-*`，sboxkit 新版本先解压到独立版本目录；校验
  「生成器 + 内核 + 规则集 + 生效订阅」组合（换 sboxkit 时由旧版本调用新版本的内部子命令
  `compat-check`，以 `compat.Report` JSON 交回）以及现有生效配置在新组合下能否启动。不兼容时说明
  所需版本与影响，并按方向询问是否同时更新内核或 sboxkit、是否重新生成生效订阅；无人值守、用户
  拒绝或补充组件不可用时放弃，原组合继续运行。全部通过后在一个事务里换入组件、写入重新生成的配置
  并同步服务，失败整体回退。早于该机制、无法自检的 sboxkit 版本需用户明确同意（默认否）。
- 测试：`go test ./...`、`go test -race ./...`、`go vet`、`gofmt`、`git diff --check`、i18n 覆盖检查通过；
  真实内核用例（`SING_BOX_BIN` 指向 sing-box 1.14.1 / 1.14.3）复现 v0.3.1 Hua 配置被拒、切换被拒、
  当前生成器重建通过后才部署。
- 远程验收（`machine.md` 主机，Ubuntu 24.04 用户模式，合成 Hua 订阅：hosts CNAME + FakeIP + `geoip-cn`）：
  基线为 v0.3.1 `init`（无 TUN）+ 随包内核 1.13.21，服务运行；sing-box 1.14.3 对该配置 `check` 报
  `dns rule[1]: Response Match Fields … require match_response to be enabled`，复现失败。
  - 换入新构建（0.3.2-dev）、内核仍为 1.13.21：重建、刷新、添加（设为生效）、「本地文件覆盖」导入、
    切换到含 1.14 写法配置的订阅均被拒绝并给出 `unknown DNS rule action: evaluate` 与处理方向；主服务
    PID、运行时 / 状态配置哈希、active 指针与订阅目录哈希均不变，mixed 端口持续可用。
  - `sboxkit update`（非交互）：暂存 1.14.4 后判定现有生效配置被拒、需重新生成，放弃并退出 1，原组合
    继续运行；下载失败（GitHub EOF）同样退出 1、不改动任何文件。
  - 交互（纯文本模式）：只更新规则集时说明生成器要求 ≥ 1.14.0 并提议同时更新内核；暂存 1.14.4 后
    拒绝重新生成即放弃，内核、规则集、配置均不变；补充内核查询失败（HTTP 401）时同样放弃并说明原组合不变。
  - 交互（TTY TUI）：更新内核并同意重新生成后，1.14.4 与新配置一起换入并重启；运行时配置经 1.14.4、
    状态配置经 1.14.3 真实 `check` 通过，日志无错误。随后切换、重建与导入兼容配置均先校验再部署。
  - sboxkit 自身：从 0.3.2-dev「更新到稳定版」下载 v0.3.1 并通过 SHA-256；v0.3.1 无 `compat-check`，
    询问（默认否）后拒绝，仍为 0.3.2-dev，版本目录已清理。`compat-check` 实机：对 1.13.21 报
    `该生成器要求 sing-box ≥ 1.14.0`，对 1.14.3 为 compatible（相对路径参数同样可用）。
  - 验收中发现并修复（均先补失败用例）：真实内核输出未被归类，处理方向为空；`compat-check` 相对路径
    在校验目录下解析错位；只更新规则集时提议更新 sboxkit 而非内核；补充组件不可用时未说明原组合不变。
  - 主机网络较慢：内核与 sboxkit 发行包在本机下载、校验后上传，经测试状态内的回环 `github_mirror` 提供。
  - 现场恢复：停用并删除 sing-box / bootstrap-dns 用户单元及 wants 链接，`daemon-reload`；删除测试目录、
    `$XDG_RUNTIME_DIR/sboxkit`、回环镜像进程与 tmux 会话。`~/.bashrc`、`~/.profile` 哈希、`~/.local/bin`、
    crontab 与 linger 均与验证前一致。
- 已知限制：初始化「注册服务」若重装既有服务后校验通过、但重启失败，之前步骤已提交新状态，没有
  可恢复的旧组合，只报告失败。尚无含 `compat-check` 的稳定版发布，「新版本自检通过后切换」只由单元测试
  与 `compat-check` 实机输出覆盖；实机只验证了无法自检时的拒绝路径。

## 2026-10-24：DNS 地址过滤迁移到 sing-box 1.14 响应匹配

- 故障：ares 的 Hua 配置在 sing-box 1.14.3 下 `check` / 启动即 `FATAL initialize dns router:
  validate dns rule[7]: Legacy Address Filter Fields ...`。根因：hosts CNAME 与 FakeIP catch-all
  规则使用 `query_type`，使 1.14 关闭旧版 DNS 模式；此时 rule[7] `rule_set: geoip-cn`（纯 IP
  规则集）与 hosts 的 `ip_accept_any` 规则缺少 `match_response`，被启动校验拒绝（见 1.14.3 源码
  `dns/router.go` 的 `validateLegacyDNSModeDisabledDefaultRule`）。
- 修复：两处地址过滤改为 `evaluate`（仅 A/AAAA/HTTPS，与旧写法生效范围一致）+
  `match_response` + `respond`：命中时直接返回预查询应答，失败或不命中继续后续规则。
  行为差异（新模式固有，无法保留）：旧写法在 `dns-direct` 出错时直接返回失败；现在继续匹配，
  relay 整体不可用时未列入 geosite-cn 的国内域名改由 FakeIP / `dns-proxy` 应答。
- 发布门禁缺口：`TestGeneratedConfigsPassReleaseSingBoxCheck` 此前只在空目录生成配置，缺少
  规则集时生成器不输出 geosite/geoip 规则，FakeIP + `geoip-cn` 组合从未被真实内核检查。现每个
  用例在有、无随包规则集下各查一遍，并新增 hosts、FakeIP + hosts 用例；修复前 7 个用例在
  1.14.3 下失败，修复后 1.14.1 / 1.14.3 全部通过。
- 验证（未触及运行中的服务）：用 ares 状态副本（Hua 原文 + `customize.json` + 规则集）以新代码
  重新生成，1.14.3 `check` 通过；旁路实例（无 TUN、独立端口）实测国内 IP 域名经
  `evaluate(dns-direct)` → `respond` 返回真实地址、非国内域名落入 FakeIP、geosite-cn / AI 域名
  路由不变、TXT 查询不触发预查询、hosts IP / CNAME 命中正确，日志无弃用告警。`gofmt`、`go vet`、
  `go test ./...`、`go test -race ./...`、带 1.14.3 内核的 `go test ./...` 与 `git diff --check` 通过。
- ares 生产恢复：备份原状态后，用修复后的代码从 Hua 本地订阅原文重建配置，保留 90 个节点；
  sing-box 1.14.3 对状态配置及运行时配置的 `check` 均通过。部署本地热修版
  `0.3.1-local-dnsfix.20261024` 并重新注册系统服务；主服务、bootstrap DNS、watchdog timer
  均已运行。bootstrap DNS 与 TUN DNS 查询正常；不显式指定代理时，OpenAI / Anthropic API
  分别返回 HTTP 401 / 405，证明网络可达，尚未验证登录后的 Codex / Claude 会话。
  旧版可执行文件的符号链接及状态备份保留用于回退；正式发布仍待完成。

## 2026-10-20：v0.3.1 稳定版

- bootstrap DNS relay 的系统/用户单元放行 `AF_NETLINK`，修复启用服务后节点域名 `SERVFAIL`；远程 DoH
  `dns-proxy` 改经 `Proxy`，修复 TUN 下境外域名解析超时（订阅刷新或重新生成后生效）。
- 初始化表单新增下载代理开关、文本项直接输入改写，并修复标签对齐、提示截断与非 TTY 校验重问。
- 发布前验收不中断本机运行中的网络：新构建 relay 以生成的系统单元加固项作为临时系统单元运行，节点域名
  `NOERROR`；新构建生成的无 TUN 配置以旁路实例经 mixed 端口访问 Google/Cloudflare 204、OpenAI 401、
  Anthropic 405，境外域名经 DoH over Proxy `NOERROR`。本机 docker 桥接网络不可用，未做容器内干净安装。
- 发布门禁：`gofmt`、`go vet`、`go test -race ./...`、带随包 sing-box 的 `go test ./...`、脚本 `bash -n`、
  `goreleaser check` 与三架构快照构建（tar.gz / deb / 用户模式包）通过。
- 发布后复核：release 与 CI 工作流通过；9 个资产与 `checksums.txt` 一致，随包内核刷新为 sing-box v1.14.3；
  deb 与自更新精简包中的 `sboxkit` 完全相同，版本为 0.3.1 且两个 relay 单元均含 `AF_NETLINK`；稳定渠道
  `/releases/latest` 返回 v0.3.1。发布产物同样以临时系统单元 relay（`NOERROR`）与旁路实例（Google 204、
  OpenAI 401、Anthropic 405、DoH over Proxy `NOERROR`、1.14.3 `check` 通过）复验，未触及运行中的服务。

## 2026-10-20：初始化表单直接输入与下载代理开关

- 初始化表单新增「使用下载代理」开关：关闭时下载代理地址禁用、「使用代理拉取」不可选，提交时清空
  已保存地址；开启时地址为必填（仅在提交时检查），并由 `config.ParseDownloadProxy` 校验
  http(s) / socks5(h) 代理地址，「配置变更」编辑同一字段时同样校验，避免格式错误的代理被拉取逻辑
  静默忽略。
- 文本项无需先按 Enter：首个可打印按键或粘贴直接改写原值（订阅名称等预填示例随之消失），
  Backspace / Ctrl+U 与 Enter 原位编辑，Esc 恢复本次修改前的值；Space 仍只用于勾选。
- 修复既有问题：表单标签按显示宽度对齐（中英文混排标签此前错位）；过长的校验提示在框内换行而非
  截断；非 TTY 回退中校验失败会提示原因，并以上次通过的值作为默认值重问，不再把被拒的输入当默认值。
- 便携版附带第三方资产、订阅示例按 Enter 消失两项此前已分别由 v0.3.0 用户模式安装包与
  2026-08-11 表单优化完成，本次只复核：快照用户模式包含 `core/`、`ruleset/` 与 `licenses/`，
  解压后离线接管 3 个种子文件。
- 验证：`gofmt`、`go vet ./...`、`go test -race ./...`、带随包 sing-box 的 `go test ./...`、
  `git diff --check`、脚本 `bash -n`、`goreleaser check` 与三架构快照构建；真实 tmux TTY（80 列）
  与非 TTY 管道分别走查开关、直接改写、必填提交、Esc 恢复与校验重问。

## 2026-09-30：v0.3.0 稳定版

- 用户模式成为第二种主流用法：`sboxkit-user_*.tar.gz` 随包内核与基础规则集，服务以
  systemd 用户单元运行，仅启用 TUN 时经 sudo `setcap` 一次；原「便携版」资产与脚本随之更名。
- 更新路径把新内核与 geo 规则部署进运行中的服务（两种模式）；用户模式卸载撤销 sboxkit 开启的
  linger，并补齐 root 误用拦截、状态目录 0700、系统服务运行时拒绝注册等防护。
- 发布门禁：`gofmt`、`go vet`、`go test -race ./...`、脚本 `bash -n`、`goreleaser check` 与三架构
  快照构建（tar.gz / deb / 用户模式包，含各架构内核）通过。

## 2026-09-30：用户模式全面复查

- 拒绝以 root 操作他人的用户模式安装包（sudo/su 启动会写入 root 属主文件并连到 root 的用户
  实例）；用户模式不再提示「直接用 sudo 启动」。
- 用户模式状态目录收紧为 0700（订阅原文与生成配置含节点凭据，旧安装在下次启动时收紧）。
- 系统模式 `sing-box.service` 运行中时拒绝注册用户服务（否则端口冲突导致用户服务反复重启），
  仅安装未运行时维持提示；本机（系统服务运行中）实测注册被拒、未写入任何用户单元、系统服务不受影响。
- 用户级各项服务操作（暂停/启动/重启/删除/定时器/自愈）先确认 systemd 用户实例可达，给出明确
  提示而不是裸露的 bus 错误。
- 措辞：卸载清单在用户模式显示「网络自愈（watchdog）」、结束后提示删除安装包目录；暂停提示区分
  linger；安装失败回退时不再误报「服务已删除」。
- 未改（记录）：日志为易失存储（无 `/var/log/journal`）时 `journalctl --user` 读不到用户服务
  日志；系统模式注册时不检测该用户的用户模式服务；系统模式状态目录与订阅文件仍为 0755/0644。

## 2026-09-30：用户模式（第二种主流用法）与随包内核

- 原「便携版」更名为**用户模式**，与 .deb 的系统模式并列为两种主流用法：安装包
  `sboxkit-user_*.tar.gz`、标记 `sboxkit.user-mode`、环境变量 `SBOXKIT_USER_MODE=1|0`、
  脚本 `scripts/user-{update,test}.sh`；`portable-update` 子命令更名 `assets-update`，旧名保留兼容。
- `paths.Detect` 沿 `os.Args[0]` 符号链接链查找标记（自更新后仍能找回包目录），状态默认落在
  包目录 `.sboxkit/`，运行时在 `<state>/runtime`；`sysd.unitScope` 统一系统/用户两种模式：
  用户模式下主服务、bootstrap DNS relay、watchdog 与每周更新写入 `~/.config/systemd/user`
  并经 `systemctl --user` 管理，单元显式写入 `SBOXKIT_USER_MODE=1` / `SBOXKIT_HOME`，
  watchdog 状态在 `$XDG_RUNTIME_DIR/sboxkit`，注册服务时尽力开启 linger；仅当 linger 由 sboxkit
  开启时在状态目录记标记，卸载服务时据此 `loginctl disable-linger`。
- 用户模式只在需要网络管理能力时提权：运行时配置含 `tun` 入站或 `routing_mark` /
  `default_mark` 且运行时内核缺少能力时，经 sudo `setcap cap_net_admin,cap_net_bind_service,
  cap_net_raw+ep`；内容未变的内核不再重新复制以保留能力，nosuid 挂载或缺少 setcap 时明确报错。
  其余操作（含自更新、状态目录创建）不回退 sudo；防火墙与 NM 钩子跳过，检测到系统模式同名
  服务时提示端口冲突。系统模式行为与命令保持不变。
- GoReleaser 新增用户模式安装包：随包 `core/sing-box`、版本文件、`ruleset/*.srs` 与
  `licenses/`，与 deb 共用 `fetch-deb-deps.sh` 预下载资产；初始化从包内种子离线接管并跳过初始化后
  的自动下载。精简 `sboxkit_*.tar.gz` 只含二进制，继续作为自更新资产。
- 每周更新定时器的 `ExecStart` 与 watchdog 一致改用稳定调用路径（系统模式同样生效），避免自更新
  清理旧版本后指向失效的版本目录。
- 验证：`gofmt`、`go test ./...`、`go vet ./...`、`git diff --check`、脚本 `bash -n`、
  `goreleaser check` 与三架构快照构建及包结构检查。systemd 容器（sudo 记录日志）中以普通用户：
  TUN 关闭时初始化、运行、pause/resume/重启全程零 sudo；开启 TUN 后「重载服务」恰好一次 sudo
  `setcap`，sing-box 以 UID 1001、CapEff=0x3400 运行并创建 singbox 设备与策略路由，随后重装/重启
  不再提权。上一轮另以 root 回归 deb 系统模式 init。容器无外网，未验证真实节点联网与 linger 自动开启。
- 修复既有问题：更新路径（`sboxkit update` / 每周定时器 / 工具→更新 / `user-update.sh`）的
  `SyncAndRestart` 原先不把新内核与 geo 复制到运行时，需下次重载服务才生效（两种模式相同）。现与
  安装共用 `deployRuntimeAssets`；用户模式 + TUN 下新内核以 `.new` 暂存并 setcap 后原子替换，
  无人值守无法 sudo 时保留旧内核、仍更新规则与配置，日志与下次进入菜单时提示「重载服务」。
  卸载「systemd 服务」时撤销 linger：`ensureLinger` 仅在由 sboxkit 开启时于状态目录记
  `linger-enabled-by-sboxkit`，卸载据此 `loginctl disable-linger <user>`；启停均显式带用户名，
  不在登录会话内调用（ENXIO）也能成功。
- 复验（systemd 容器，polkit 放行 set-self-linger，linger 初始为关）：TUN 初始化一次 sudo
  `setcap`（作用于 `sing-box.new`）；重载服务开启 linger 并写标记；state 内核变化后在无终端且 sudo
  需密码时同步，保留带能力的旧内核、服务与 TUN 正常，并在菜单提示；sudo 可用时同步恰好一次
  `setcap`，运行中进程即新内核（CapEff=0x3400），提示消失；内核未变的同步零 sudo；卸载后
  Linger=no、标记删除。系统模式（root）同步同样把新内核部署进 `/var/lib/sboxkit-runtime` 并重启。

## 2026-09-15：v0.2.5 稳定版

- 发布 bootstrap DNS 双上游故障转移、五层健康分类、watchdog 持久熔断与只读故障诊断。
- 修复 DNS 错误响应阻断 fallback、未使用节点误触发健康检查、并发探测排队，以及诊断快照
  在恢复/崩溃边界沿用旧证据的问题。
- 发布门禁覆盖竞态测试、vet、真实 sing-box 配置检查、A/B harness 安全自测和独立安全/
  代码复审。用户决定停止版本 A/B 与特权故障矩阵，相关事项从 Todo 关闭；这表示范围取消，
  不表示已经取得内核版本差异或真实故障注入证据。
- 发布依赖刷新到 sing-box v1.14.1；三架构 tar.gz/deb 快照构建及包结构校验通过。

## 2026-09-14：复发 bootstrap DNS 软故障的软件侧加固（后续 A/B 已取消）

- healthcheck 改为物理上行 → bootstrap DNS → 节点域名解析 → mixed 端口 → 端到端代理的
  短路分层探测，日志与诊断使用稳定故障分类；物理/bootstrap 套接字不走业务代理并绑定
  非 TUN 默认接口。
- 新增每 incident 一次的脱敏有界快照和 `sboxkit diagnose [--json]` 只读入口；采集固定
  白名单的接口、规则/路由、resolver、systemd 生命周期、socket、conntrack 与探针结果。
- watchdog 状态持久化到 `/run/sboxkit`，默认 10 分钟最多重启 2 次、指数退避、物理断网
  不重启、连续两轮健康才清状态；状态损坏时保守熔断，NetworkManager 事件复用同一限流器。
- 新增只监听 loopback 的 bootstrap DNS relay，支持 UDP/TCP/DoH 有序上游、逐次超时、
  冷却与半开恢复；默认使用不同运营方和传输，主 systemd unit 显式依赖 relay。
- relay 包测试覆盖率达到 80.8%；TUN × FakeIP 四组合通过 sing-box 1.13.18 与随包
  1.13.19 的真实
  `check`。1.13.18/1.13.19 × 四故障 × TUN/FakeIP 的 32 项隔离 netns harness 与证据模板
  已完成安全自测；特权矩阵未执行，并于 2026-09-15 按用户决定取消，不再保留为 Todo。
  RED/GREEN、覆盖率和验收边界见
  [`../docs/testing/bootstrap-dns-resilience-2026-09-14.tdd.md`](../docs/testing/bootstrap-dns-resilience-2026-09-14.tdd.md)。

## 2026-08-22：v0.2.4 稳定版收口

- 将 `v0.2.4-beta.1` 至 `v0.2.4-beta.3` 的 DNS bootstrap、网络自愈、Web 面板权限修复，以及本次主选择组限定功能收口为 `v0.2.4` 稳定版。
- 正式版节点切换只操作识别出的主 selector；外部配置可补充有序识别关键词，未识别时不再猜测其它 selector。
- 官方最新稳定 sing-box 标签核对为 `v1.13.19`；重新下载 amd64、arm64、armv7 资产后，模块版本与现有打包缓存逐架构一致。
- 发布门禁通过：带真实 sing-box 的 `go test ./...`、`go vet ./...`、静态版本构建、脚本语法、GoReleaser 配置检查，以及三架构 `tar.gz` / `.deb` 快照构建。
- 真实故障未再出现而无法执行的隔离网络/systemd 验收，以及本次未实现的诊断增强，按下节边界关闭归档，不计为稳定版验收通过。

## 2026-08-22：故障观察与诊断增强归档（非验收通过）

本节按发布决定关闭，不表示真实故障注入已经通过，也不把未复现的问题归因为 sing-box。
若同类故障再次出现，应重新建项并采集当次证据。

- **bootstrap DNS 故障注入**：代码侧已在 `v0.2.4-beta.2` 完成直连 TCP/DoH/DHCP bootstrap、删除未使用的 `dns-dnspod`、旧配置兼容、输入校验、依赖测试与真实内核 `check`；因故障未再出现，未执行真实隔离网络 UDP/TCP/DoH 黑洞 A/B，本项按未验收归档。
- **网络自愈真实 systemd 故障验收**：安装状态模型、幂等 reconcile、显式禁用持久化、稳定执行路径、状态展示与回滚测试已经完成；因现场软故障未再出现，未完成真实主机的单次恢复和防重启风暴故障注入，本项按未验收归档。
- **sing-box 1.13.18 UDP DNS 长连接失效复现**：现有证据只能证明当时 `dns-direct` 超时且重启后恢复，没有故障前物理网卡抓包、socket/conntrack 与版本 A/B；问题未能复现，不作上游回归结论，按证据不足归档。
- **DNS 软故障可观测性与诊断增强**：原计划包含 healthcheck 分类、DNS 超时限频汇总和只读诊断入口；这些增强未在本次稳定版实现，按本次范围决定取消并归档，后续只有在重新建项后才实施。

## 2026-08-21：节点切换限定主选择组

- “节点切换”与“固定节点”只展示识别出的主 selector 分组成员，不再在主组缺失时静默退化为成员最多的其它 selector。
- `customize.json` 新增有序的 `main_group_keywords`；优先精确匹配 `default_outbound`，再按关键词识别外部配置中的主选择组。
- 未识别到主组时列出现有 selector，并允许直接输入识别关键词；留空或输入不能匹配当前 selector 时不改配置，随后明确提示“未识别到主选择组，无法切换节点”。
- 新增精确主组、关键词识别、不猜测其它分组、直接输入持久化、无效输入不写盘，以及只收集主组成员的测试。
- 验证通过：TTY 与非 TTY 直接输入、`gofmt`、`go test ./...`、`go vet ./...`、`git diff --check`；TDD 记录见 [`../docs/testing/node-main-group-selection-2026-08-21.tdd.md`](../docs/testing/node-main-group-selection-2026-08-21.tdd.md)。

## 2026-08-21：v0.2.4-beta.3 Web 面板权限修复

- 本机验收定位到 root 周更会重建 `/var/lib/sboxkit/ui` 并把其属主变成 `root:root`，导致普通用户刷新或重建订阅时报 `unlinkat ... permission denied`。
- 面板运行来源改为二进制内嵌资源直接暂存到 `/var/lib/sboxkit-runtime/ui`；服务同步和订阅转换均不再改写共享的 `state/ui`，旧 root-owned 目录可原样保留且不影响运行。
- 新增缺失/只读 state UI、提权替换失败和访问提示测试；变更函数 `syncUIRuntimeWith` 的定向语句覆盖率为 90.9%。
- 本机 `Hua` 订阅已在无提权模式成功重建，生成配置默认使用直连 TCP bootstrap，移除了 `dns-dnspod`，并通过已部署 sing-box v1.13.18 的真实 `check`；运行时同步仍需交互式 sudo 后完成。

## 2026-08-21：DNS 与网络自愈 v0.2.4-beta.2 预览版加固

- bootstrap DNS 默认从 UDP 改为直连 TCP，并支持 UDP、TCP、直连 DoH 与 DHCP；DoH 只接受 IP 地址、始终走 `DIRECT`，不会通过 `Proxy` 或反向依赖业务 DNS，旧 `customize.json` 会安全补齐或修复新增字段。
- 删除从未被引用的 `dns-dnspod`；节点域名、直连域名、代理 DoH 与 bootstrap 的依赖关系新增测试，TCP、DoH、DHCP、默认 TUN 与 FakeIP 代表配置均通过随包 sing-box v1.13.19 的真实 `check`。
- 网络自愈新增 dispatcher/service/timer 的完整、陈旧、enabled/active 状态模型；初始化、启动、重载、更新会幂等修复缺失或过期组件，同时持久尊重用户明确禁用，并保留自定义探测间隔。
- watchdog 使用稳定的调用路径，避免自更新清理旧版本后留下失效 `ExecStart`；systemd unit 参数经过校验和引用，暂停主服务不会在后台重新拉起 watchdog，失败的安装/卸载会回滚用户偏好。
- 信息页展示三项自愈组件状态；切换/固定节点前优先读取 Clash API 的当前节点，API 不可用时以持久化 selector 首项作为明确标注的本地兜底。
- TDD 的 RED/GREEN 证据、覆盖率和未完成的真实主机验收记录于 [`../docs/testing/network-resilience-preview-2026-08-20.tdd.md`](../docs/testing/network-resilience-preview-2026-08-20.tdd.md)。

## 2026-08-11：初始化表单优化与稳定版内核兼容门禁

- 初始化表单进入空值文本字段时立即隐藏示例提示；编辑态按上/下方向键会校验并直接退出编辑、同步移动焦点，无需额外按一次 Enter。
- 超过 32 个字符的文本在浏览态仅显示前 12 个、六个星号和后 8 个字符；编辑与最终提交始终保留完整原值。
- 发布依赖脚本改为每次强制下载 amd64、arm64、armv7 的最新稳定 sing-box，并通过 Go 构建信息跨架构核对模块版本；deb 携带准确的 `sing-box.version`，首次接管不再只记录 `bundled`。
- 发布流水线在创建 Release 前，使用刚下载的 amd64 内核对默认 TUN 与 FakeIP 代表配置执行真实 `sing-box check`，并运行 `go test ./...`、`go vet ./...`，发现破坏性配置变更时直接阻止发布。
- 实测三个架构均重新下载 sing-box v1.13.18；完整 Go 测试、vet、真实 tmux TTY、脚本语法、GoReleaser 配置检查和三架构快照构建通过；amd64 deb 内核、版本文件与 sboxkit 可执行文件复核一致。

## 2026-08-11：订阅本地重建入口与 Hua 节点解析修复

- 订阅管理新增“重新生成配置”：可选择任意已有订阅，直接从保存的 `raw.*` 重新生成 sing-box 配置，不重新拉取订阅链接，用于应用新版转换规则。
- 定位 Hua 全部节点超时的根因：90 个节点依赖源 `hosts` 的三条域名别名，但节点显式 `domain_resolver` 会绕过 DNS rules，导致已生成的 `predefined` CNAME 无法参与节点自身解析，三个原始别名均错误落到同一入口地址。
- Clash 节点服务器命中源 `hosts` 域名别名时，生成 outbound 前应用别名链，再通过直连引导 DNS 解析；TLS 节点没有显式 SNI 时保留原始域名为 `server_name`。
- 无 TUN A/B 验证：香港、日本、摩尔多瓦三组代表节点使用原始别名均在 15–20 秒内超时，应用订阅映射后均立即请求成功；新版转换器生成的 Hua 90 个节点全部命中正确目标。
- 本机订阅、生效和运行时配置已更新并保留 `.pre-host-alias-fix` 备份；服务保持停止，未创建 TUN 或修改路由。
- 验证通过：真实 tmux TTY 完成“订阅管理 → 重新生成配置 → Hua”，随包 sing-box 1.13.18 `check`、`gofmt`、`go test ./...`、`go vet ./...`、`git diff --check`。

## 2026-08-11：初始化交互与 FakeIP 保留合并

- 单页表单改为浏览/文本编辑双状态：浏览态输入不会修改文本，Enter 进入并确认编辑，Esc 放弃当前字段修改；“开始初始化”成为可选中的末行，只有在该行按 Enter 才校验并提交。
- 初始化订阅类型缩短为 `Clash`、`sing-box`、`base64`、`本地文件`；界面标签与稳定的 `source_type` 值分离，添加订阅菜单继续保留长说明。
- `customize.json` 新增 `fake_ip_filter` 追加列表并接入“分流增强”；源订阅排除规则始终作为基线，用户条目按类型合并、保序去重，刷新及连续重建不会重复叠加。
- Clash 转换生成的代理节点显式使用直连引导 DNS 解析服务器域名；源 `hosts`、FakeIP 地址段和排除规则继续保留，外部 `RULE-SET` / `GEOSITE` 条目继续明确告警。
- 更新订阅保留文档，并增加表单状态机、稳定来源映射、配置往返、节点域名解析、源/用户规则合并及连续两次重建测试。
- 验证通过：tmux 真实 TTY 浏览/编辑/按钮提交、管道式非 TTY 初始化、`gofmt`、`go test ./...`、`go vet ./...`、`git diff --check`，以及随包 sing-box 1.13.14 的 `check`。

## 2026-08-09：初始化单页表单

- 在 `internal/tui` 增加可复用单页表单：文本直接输入、Space 勾选、左右键切换单值选项、Enter 校验提交、Esc 取消。
- 初始化一次收集下载代理、mixed 端口、TUN、局域网、防火墙、shell 代理、直连 UID/进程名和订阅信息，再交给原有独立事务执行。
- placeholder 只展示不写值；UID/进程、shell、防火墙和 sing-box 重建字段按其它选项动态启停。
- tmux 真实 TTY 逐键验证文本、勾选、左右选择、条件字段和提交；`NO_COLOR` 管道验证非 TTY 初始化可脚本化完成。

## 2026-08-09：重新初始化与服务重载

- 配置变更新增“重新初始化”：一次确认后只移除服务/运行时，保留状态、订阅原文和定制配置，再进入初始化表单。
- 服务设置保留普通重启，并新增“重载服务”：先从本地订阅原文重建，再由 `sysd.Install` 暂存和校验候选运行时，最后替换并启动服务。
- 转换或 `sing-box check` 失败发生在旧单元被替换前，并按“订阅生成 / 服务安装”阶段报告错误。

## 2026-08-09：订阅必要配置与 fake IP

- Clash/Mihomo 转换保留 `hosts`、fake-ip 模式、地址范围和 `fake-ip-filter` 精确/后缀/通配符语义；外部 RULE-SET/GEOSITE 条目明确警告而非静默丢弃。
- sing-box 统一重建保留现代 fakeip server、域名排除规则和 hosts predefined；passthrough 通过原始 JSON 保留未知顶层与嵌套字段。
- 刷新/重建始终从 `raw.*` 原文重新提取，连续两次重建测试确认 fake IP 语义不丢失。
- fake IP 使用 sing-box 1.12+ server 格式；生成配置通过随包 sing-box 1.13.14 的 `check`。
- 规则白名单、合并优先级和版本依据记录在 `docs/SUBSCRIPTION_PRESERVATION.md`。

## 2026-08-09：工具与便携模式

- 更新入口从运行时管理移动到工具；工具现在包含网络测试、内核/TUI 日志、文件位置、连接信息、内核/geo/sboxkit 更新和双语使用说明。
- 日志查看先选择 `journalctl` 内核日志或 `<state>/sboxkit.log`，展示后等待按键；文件位置页列出两者。
- 修复启动时读取错误日志字段的问题，文件日志现在按 `enable_file_log` 和配置的大小上限启用。
- tar.gz 便携包加入 `portable-update.sh` / `portable-test.sh`；新增不会操作 systemd 的 `portable-update` 子命令。
- 用户可写目录中的 sboxkit 自更新使用原子符号链接直接接管，无需 sudo；`/usr/bin` 等不可写安装仍安全回退 sudo。
- amd64/arm64 静态交叉构建、amd64 无 root 烟雾测试、脚本 `bash -n` 和 `goreleaser check` 均通过；README/命令参考已对齐中英文实际行为。

## 2026-08-09：mixed 代理端口单一配置源

- `customize.json` 新增 `mixed_port`，默认 `7890`，交互输入限制为 `1-65535`；旧配置缺少字段或手工写入越界值时安全回退默认值。
- converter、初始化提示、防火墙、shell 代理变量、网络测试、watchdog 默认值和访问提示统一使用该配置；修改已有端口时同步托管的 shell 代理块与局域网防火墙规则。
- “信息”工具改为读取 sing-box 的 `inbounds` 和 `experimental.clash_api`，不再误读 Clash 顶层 `mixed-port`、`tun`、`secret` 字段。
- 增加配置兼容、端口校验、converter、运行配置读取和代理环境变量测试。
- 验证通过：`gofmt`、`go test ./...`、`go vet ./...`、`git diff --check`。
