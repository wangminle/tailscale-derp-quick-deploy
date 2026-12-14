# DERP 基于 IP 的自签名部署指南（用户指南 · 技术参考）

> 配置、兼容CLI、本地导入、JSON与H0～H3、证书 prepare/apply/cancel 与条件式自动维护见[维护指南](MAINTENANCE_CN.md)。

> 本文是中文的详细用户指南（技术参考）。主仓库首页 `README.md` 为精简版中文快速上手；英文用户指南见同目录的 `REFERENCE_EN.md`。

> **脚本文件**：`deploy_derper_ip_selfsigned.sh`  
> **当前版本**：0.3.3（2026-12-12）\
> **查看版本**：`bash scripts/deploy_derper_ip_selfsigned.sh --version`

![Linux](https://img.shields.io/badge/OS-Linux-blue?logo=linux&logoColor=white)
![systemd](https://img.shields.io/badge/Service-systemd-orange?logo=systemd&logoColor=white)
![Public IPv4 Required](https://img.shields.io/badge/Network-Public%20IPv4%20Required-red?logo=cloudflare&logoColor=white)
![Bash](https://img.shields.io/badge/Shell-Bash-green?logo=gnu-bash&logoColor=white)

本方案在仅有公网 IP（无域名）的 Linux 服务器上自动部署 Tailscale DERP 中继服务（`derper`），自动生成"基于 IP 的自签证书"，配置 `systemd` 服务，并输出可直接粘贴到 Tailscale 管理后台的 `derpMap` 配置片段（使用证书指纹 `CertName`，更安全可靠）。

**特性**：
- ✅ 幂等可重入，支持检查、修复、强制重装模式
- ✅ 自动探测新旧 derper 参数（`-a` vs `-https-port`）
- ✅ 默认启用 `-verify-clients` 客户端校验（安全优先）
- ✅ 内置健康检查与 Prometheus 指标导出
- ✅ 支持卸载与清理
- 🆕 **向导模式** - 交互式引导配置
- 🆕 **分级安全加固** - basic/standard/paranoid 三级可选
- 🆕 **智能账户管理** - 自动适配当前用户/专用用户/root 警告
- 🆕 **非交互模式** - CI/自动化友好

**适用场景**：测试环境、临时部署、家用小规模中继。生产环境建议使用受信任 CA 证书 + 443 端口。

📖 **详细文档**：
- 账户与安全策略详解（计划中）
- 常见故障处理（计划中）

---

## 前置条件

### 操作系统要求（必须）

> ⚠️ **重要提示**：本脚本**仅支持 Linux 系统**，不支持 macOS 和 WSL 环境

**✅ 支持的部署环境**：
- **云服务器**：阿里云、腾讯云、AWS、DigitalOcean、Vultr 等
- **VPS/专用服务器**：任何具备公网 IPv4 的 Linux 服务器
- **家用 Linux 设备**：树莓派、软路由、NAS（需配置端口转发且有公网 IP）

**❌ 不支持的环境**：
- **macOS**：桌面系统通常位于 NAT 后，缺乏公网可达性，不适合作为 24/7 在线的 DERP 中继节点
- **WSL (Windows Subsystem for Linux)**：位于双重 NAT 后，网络栈不完整，无法稳定提供公网服务
- **无公网 IP 的设备**：DERP 中继服务必须能被互联网上的其他设备访问

**本地开发测试**：
如需在 macOS/WSL 上测试 `derper` 程序本身（非生产部署），可手动前台运行：
```bash
derper -c ./derper.json -hostname 127.0.0.1 -certmode manual -certdir ./certs \
  -http-port -1 -a :30399 -stun
```
注意：此模式仅供本地功能验证，无法作为 Tailscale 网络的中继节点。

---

### 硬件与网络
- 一台具备**公网 IPv4** 的 Linux 主机（云服务器或能被公网访问的家宽设备）
- 端口可放行：`DERP_PORT/tcp`（默认 30399）、`STUN_PORT/udp`（默认 3478）
- 可选放行：`41641/udp`（tailscaled 的 WireGuard/disco 端口，不是 derper 端口）；不放行不影响中继，只在需要本机与对端直连时添加
- DERP TCP 端口可通过 `--derp-port` 改为其他空闲端口；云安全组、本机防火墙与 derpMap 的 `DERPPort` 须同步。443 对受限网络更友好，但可能与 HTTPS 服务冲突。
- 出站网络可访问 Go 模块代理（国内建议配置 `GOPROXY` 与 `GOSUMDB`）

### 权限与系统
管理使用普通OpenSSH（sshd），可经Tailnet地址连接；不依赖、不启用Tailscale SSH，脚本也不修改RunSSH或sshd配置。

操作顺序和分阶段完成条件见[安装业务闭环](INSTALL_WORKFLOW_CN.md)，Agent 的工具链校验与统一目标参数见[安装准备](AGENT_INSTALL_CN.md)。

诊断边界：`netcheck` 不是实际中继证据；`debug derp` 的随机临时身份可能被默认开启的 `verify-clients` 正常拒绝。按 [H3 操作包](ACCEPTANCE_CN.md)使用独立合法客户端核对指定 Region、证书指纹、真实往返及 STUN。策略片段须合并，保留原有规则和 Regions。

- 需要 **root 权限**执行脚本（或使用 `sudo`）
- 推荐使用 **systemd** 作为服务管理器（脚本会自动检测并在不兼容时提供手动运行示例）

### 安全设置（重要）
- **默认启用 `-verify-clients`**：脚本会在安装前检查本机 `tailscaled` 是否运行且已登录
  - ✅ 若未就绪，脚本会中止并提示登录方法
  - ⚠️ 若确需跳过校验，可使用 `--no-verify-clients`（**仅限测试环境**）
  - 🔒 **版本对齐（v0.2.8 / v0.2.10）**：`-verify-clients` 要求 derper 与 tailscaled 由同一 Git revision 构建。未显式指定 `--derper-version` 时，脚本优先把目标对齐到 `tailscale version` 输出的 `tailscale commit`（真正同源）；取不到 commit 时退化为版本标签并给出警告。对齐时比较已安装伪版本的末尾 12 位 revision，或用 `go list -m` 把 commit 解析为规范标签，避免每次 `--repair` 都重编译。**若已安装 derper 与目标不一致，会实际重新安装二进制**（无需额外 `--force`）。可用 `--derper-version` 覆盖。切换正式二进制前，候选模块版本与正在运行的 tailscaled daemon commit 使用同一比较；对不上或无法确认时不切换，也不升级或降级 tailscaled。
  - 📝 检测逻辑：
    - 若检测到 `tailscale` CLI，通过 `tailscale ip` 判断是否已分配 Tailnet IP
    - 若未检测到 CLI，则仅依据 `tailscaled` 运行状态判断

### 其他说明
- 自动探测公网 IP 依赖 `curl`/`dig` 等工具
- 若系统缺少这些工具，请使用 `--ip <你的公网IP>` 显式指定

---

## 快速开始

### 方式一：向导模式（推荐新手） 🆕

```bash
sudo bash scripts/deploy_derper_ip_selfsigned.sh wizard
```

向导会引导你：
1. 选择使用场景（个人/团队/生产）
2. 选择账户策略（当前用户/专用用户）
3. 选择端口和安全选项
4. 自动生成适合你的部署命令

### 方式二：命令行模式（适合熟悉用户）

1) 登陆服务器，拉起 `tailscaled`（推荐）

```bash
sudo systemctl enable --now tailscaled
sudo tailscale up            # 首次会输出一个授权链接，浏览器登录后返回
# 或使用预生成 key：
# sudo tailscale up --authkey tskey-xxxx
```

2) 预检（仅检查，不更改系统）

```bash
sudo bash scripts/deploy_derper_ip_selfsigned.sh --ip <你的公网IP> --check
```

说明：预检不会写入系统或打开端口，只输出当前环境与参数检查结果、建议的下一步动作。若提示 tailscaled 未登录、端口冲突或缺少依赖，请先按提示处理。

> 💡 **v0.2.2 改进**：即使公网 IP 探测失败，`--check` 模式也能继续输出完整诊断信息，方便排查环境问题。

3) 运行部署脚本（正式安装/修复；国内网络示例，默认开启 `-verify-clients`）

**生产环境（专用用户 + 高安全级别）** 🆕
```bash
sudo bash scripts/deploy_derper_ip_selfsigned.sh \
  --ip <你的公网IP> \
  --dedicated-user \
  --security-level paranoid \
  --derp-port 443 \
  --auto-ufw \
  --goproxy https://goproxy.cn,direct \
  --gosumdb sum.golang.google.cn
```

**默认（个人/小团队）：使用当前用户，简化部署**
```bash
sudo bash scripts/deploy_derper_ip_selfsigned.sh \
  --ip <你的公网IP> \
  --use-current-user \
  --security-level basic \
  --auto-ufw
```

**CI/自动化（非交互模式）** 🆕
```bash
sudo bash scripts/deploy_derper_ip_selfsigned.sh \
  --ip <你的公网IP> \
  --dedicated-user \
  --yes \
  --non-interactive \
  --auto-ufw
```

**进阶：指定其他用户**
```bash
# 使用已有系统用户（如 nobody、www-data）
sudo bash scripts/deploy_derper_ip_selfsigned.sh \
  --ip <你的公网IP> \
  --user nobody \
  --derp-port 30399
```

执行完成后脚本会（已做成幂等，已就绪则直接跳过；依赖“按需安装”，若都已具备则不会访问包仓库）：
- 安装依赖（`git/curl/openssl/golang/netcat` 等）
- 安装/构建 `derper`（使用 `GOTOOLCHAIN=auto` 自动获取匹配版本）
- 生成“基于 IP 的自签证书”到 `/opt/derper/certs/<公网IP>.crt` 与 `.key`（上游 derper manual 模式固定读取此命名；同时提供 `fullchain.pem`/`privkey.pem` 兼容链接）
- 写入并启动 `systemd` 服务 `/etc/systemd/system/derper.service`
- 打印端口放行提示与运行自检
- 输出带 `CertName`（证书指纹）的 `derpMap` 片段（直接粘贴到 Tailscale ACL 即可）

### 常见中止原因与处理（含登录流程示意）

```text
登录流程（示意）：
  sudo systemctl enable --now tailscaled    # 或其他服务管理器启动 tailscaled
  sudo tailscale up                         # 终端打印登录 URL
        │
        ├──> 浏览器打开 URL 完成授权
        │
        └──> tailscaled 获得登录态（连接 Tailnet）
               │
               └──> 重新运行脚本，前置校验通过（-verify-clients）
```

- 未运行/未登录 tailscaled（最常见）
  - 处理：`sudo systemctl enable --now tailscaled && sudo tailscale up`
  - 非 systemd 环境：OpenRC（`rc-service tailscaled start`）、SysV（`service tailscaled start`）。
- 无法自动探测公网 IP：
  - 处理：手动指定 `--ip <你的公网IP>`；或确认出站网络可用（curl/dig）。极简系统可能缺少 `curl/dig`，请先安装或直接显式传入 `--ip`。
- 端口被占用：
  - 处理：`ss -tulpn | grep -E ':30399|:3478'` 查占用进程，或改用其它端口。脚本在写入服务前会预检端口占用，若发现冲突将中止并提示。
- 缺少依赖/网络受限导致安装失败：
  - 处理：为 Go 配置国内镜像：`--goproxy https://goproxy.cn,direct --gosumdb sum.golang.google.cn`。
- 未检测到 systemd：
  - 处理：脚本无法写入 systemd 服务；可改用其他服务管理器或手动前台运行 `derper`。
- 权限不足：
  - 处理：使用 `sudo` 执行脚本。

提示：上述“预检”步骤也可使用 `--dry-run`，与 `--check` 等价。

---

## 预检结果解读与常见处理

预检会输出若干关键项，含义与处理建议如下（按出现顺序）：

- 公网 IP
  - 为空/不正确：使用 `--ip <你的公网IP>` 显式指定；若检测到内网地址，需为主机绑定公网 IP 或做端口映射（并确认外网可达）。
- DERP 端口 / STUN 端口
  - 端口冲突：用 `ss -tulpn | grep -E ':<DERP_PORT>|:<STUN_PORT>'` 排查占用，释放进程或改 `--derp-port/--stun-port`；同时放行云安全组/UFW/iptables。
- tailscale 状态（安装/运行/版本/是否满足门槛）
  - 安装=0：用发行版包管理器安装 tailscale（或官方一键脚本：`curl -fsSL https://tailscale.com/install.sh | sh`）。
  - 运行=0：`sudo systemctl enable --now tailscaled`。
  - 满足=false：升级到 `REQUIRED_TS_VER` 或更高版本。
  - 未登录：`sudo tailscale up` 完成登录（或使用 `--authkey`）。
- derper 组件（二进制/服务文件/运行）
  - 二进制=0：正式安装阶段会自动构建安装；预构建产物可用 `--binary FILE --binary-sha256 HEX --derper-version VER` 导入，但默认同源门禁仍可能需要联网解析映射，不能将其理解为无条件离线部署。
  - 需要构建时会实际解析目标模块并显示请求值、规范模块版本、原始 revision、最终完整源 commit 和解析状态；原始 revision 可能是 tag 对象 SHA，不能直接当成 peeled 源 commit，未确认的字段显示未知。
  - Go 构建行分别显示基础 Go、目标模块 Go 要求和实际有证据的构建工具链；Go 校验路径显示有效 GOPROXY/GOSUMDB。代理首页可达不代替目标模块与工具链验证。
  - 交互终端每秒刷新跳点和等待时间。模块解析最长 60 秒，下载和编译最长 900 秒。进度写入 stderr，重定向、`TERM=dumb` 和 JSON 模式只显示静态起止提示。构建失败时会显示错误详情。
  - 下载和编译的百分比按已用时间估算。脚本优先复用本机保存的成功构建记录：每个估算并行度分别保留最近一条，耗时须在 10 到 900 秒之间，只使用与当前并行度相同的样本。无匹配记录时按 CPU 和内存粗估。例如 2 核、2 GiB 预计 180 秒，每 18 秒前进 10%。若匹配记录为 240 秒，则每 24 秒前进 10%。运行中最多显示 90%，构建命令成功后显示 100%。
  - 缺少 Go 或基础 Go 低于 1.21 时，构建目标显示 `unavailable`：不会用旧 Go 查询 Origin，也不会仅因此使其他只读 check 失败；正式安装会先准备 Go 再解析，准备后仍失败则停止安装。
  - 服务文件=0：正式安装会自动写入 systemd；无 systemd 见下述“服务管理器”。
  - 运行=0：`journalctl -u derper -f` 看日志，多为端口冲突或证书路径/权限问题。
- 端口监听（TLS / STUN）
  - 为 0：服务未起、被防火墙/安全组拦截，或监听端口与预期不符；放行 `${DERP_PORT}/tcp` 与 `${STUN_PORT}/udp`，UFW 可执行 `ufw allow <端口>/tcp|udp`。
- 纯 IP 配置判定（基于 unit）
  - 为 0：说明当前 unit 非“纯 IP 模式”（如 HostName 非 IP）。执行 `--repair` 重写，或 `--force` 全量重装；若公网 IP 变更，请同步 `--ip`。
- 证书（存在/SAN 匹配 IP/当前已生效且未过期/私钥匹配）
  - 7/30/90 天仅为独立预警，不作为发布门槛；短期证书按当前有效性判断。任一为 0：重新运行脚本（或 `--repair`）以重签证书；若 IP 有变化需确保 `--ip` 指向新 IP；缺少 openssl 请先安装。
- 客户端校验模式
  - on：启用 `-verify-clients`，要求本机 tailscaled 已登录（推荐）。分别核对 systemd 合并配置、实际进程参数和 derper 服务用户的 LocalAPI；进程参数不可读时为未知，不误报健康。如仅测试可 `--no-verify-clients` 暂时跳过（不建议长期）。
- 运行用户（服务执行的用户与组）
  - 显示将以哪个用户/组运行 derper 服务（如 `derper（组：derper）`）
  - 默认使用当前登录用户；生产环境推荐 `--dedicated-user`（也可通过 `--user` 自定义）
  - 若用户尚未创建，组名显示为用户名占位符
- 关键可执行检查
  - 缺少项（如 curl/openssl/git/go）：正式安装会按需补齐；离线/受限网络下请先用包管理器安装。
- 服务管理器
  - 未检测到 systemd：无法写入服务。可手动前台运行（示例）：
    `derper -c /var/lib/derper/derper.json -hostname <你的公网IP> -certmode manual -certdir /opt/derper/certs -http-port -1 -a :30399 -stun -stun-port 3478 -verify-clients -socket /run/tailscale/tailscaled.sock`
    说明：老版本不支持 `-a` 时可改用 `-https-port 30399`。若不支持 `-stun-port`，只能使用默认 STUN 端口 3478；脚本会拒绝无法生效的自定义 STUN 端口。
- 非 systemd 环境将给出手动运行示例，安装流程会中止。
- 建议（建议动作汇总）
  - `<已就绪：可直接跳过>`：无需操作。
  - `安装 derper（缺少二进制）`：执行“快速开始”的正式安装命令。
  - `--repair`：仅修复配置/证书，不中断可用依赖（已部署二进制与对齐目标版本不一致时会重装）。
  - `--force`：全量重装（二进制/证书/服务）。

常见路线：
- 预检无致命问题 → 直接进入正式安装（或 `--repair`）。
- 预检提示“未登录/端口冲突/缺依赖” → 先按上面处理，再执行正式安装。

---

## 脚本参数说明

```text
--ip <IPv4>               服务器公网 IP（推荐显式传入；缺省自动探测）
--derp-port <int>         DERP TLS 端口，默认 30399/TCP
--stun-port <int>         STUN 端口，默认 3478/UDP
--cert-days <int>         自签证书有效期（天），默认 365，范围 1–365000
--auto-ufw                若检测到 UFW，自动放行端口

--goproxy <URL>           Go 模块代理，例：https://goproxy.cn,direct
                          以实际目标查询和构建判断成败，不用代理首页作硬门禁；不自动切换
--gosumdb <VALUE>         Go 校验数据库，例：sum.golang.google.cn
--gotoolchain <MODE>      go 工具链策略，默认 auto（按目标模块要求获取工具链）
                          基础 Go 缺失或过旧时兜底安装官方 Go 1.27.5（固定 SHA-256）
                          后续 sudo 调用会主动发现 /usr/local/go/bin/go，不重复下载或覆盖合格版本

--no-verify-clients       关闭客户端校验（默认不开启此项；仅测试）
--force-verify-clients    强制开启客户端校验（默认行为）
--region-id               ACL derpMap 的 RegionID（默认 900）
--region-code             ACL derpMap 的 RegionCode（默认 my-derp）
--region-name             ACL derpMap 的 RegionName（默认 "My IP DERP"）
--allow-region-id-conflict
                          显式允许共用/替换已占用 RegionID；默认阻断其他节点冲突
                          部署/check 用 tailscale debug derp-map + python3 只读预检
                          同一唯一目标允许幂等；多节点策略须人工合并并保留 Nodes
--user <username>         指定运行 derper 的用户（默认：当前登录用户）
                          可指定现有用户（如 nobody、www-data 等）
--use-current-user        使用当前登录用户运行 derper（sudo 下为 $SUDO_USER，否则为当前用户；默认行为）
                          显式指定后不会被非交互 root 默认覆盖
--dedicated-user          强制创建专用 derper 系统账户（生产推荐）
--security-level LEVEL    安全加固级别：basic|standard|paranoid（默认 standard）
--accept-cert-rotation    确认已有证书换指纹及 ACL 更新窗口（--yes 不代替此确认）
prepare | apply | cancel | maintain
                          候选证书准备/确认切换/丢弃/同机维护；详见维护指南
--enable-auto-maintain    写授权与 Tailnet 目标就绪时登记本节点自动换证并安装独立 timer
--disable-auto-maintain   关闭自动换证、改回人工并删除维护 timer
--lead-days <int>         到期前提前天数，默认有效期 10%（至少 1 天、最多 30 天），显式值须在有效期内；按实际剩余秒数判断，启用自动维护时须小于有效期（1 天证书不支持自动维护）
--policy-credential FILE  独立 root 凭据文件，默认 /etc/derper/policy-api.env
--tailnet NAME            目标 Tailnet，自动维护必填；本机登录不能当成写授权
--relax-socket-perms      临时放宽 tailscaled socket 到 0666（不推荐，仅紧急情况；脚本退出时恢复）
--tls-connlimit N         单 IP 并发 DERP TLS 连接上限（nft 同时覆盖 IPv4/IPv6；iptables 回退仅覆盖 IPv4）
                          显式传 0 移除已装规则；省略该选项则不改动已有规则
                          规则安装失败时保留原有规则并返回非 0；显式 0 移除失败或有残留同样返回非 0
                          不能与 --health-check/--check/--dry-run 同用
--install-healthcheck-cron  安装每 5 分钟的健康检查。有 systemd 时写 oneshot timer 并去掉旧 cron；否则用显式 bash 调用稳定副本写入 cron
                          任一步失败回滚到原有调度并返回非 0；可在部署或 --repair 时附带，也可对已部署服务单独执行（幂等）
                          不能与 --uninstall/--health-check/--check/--dry-run 同用
--yes, --non-interactive  非交互模式；不能代替证书指纹轮换确认
--derper-version VER      指定 derper 版本（默认 latest），也接受 Git commit
-V, --version             打印脚本版本并退出
-h, --help                显示帮助并退出
--check / --dry-run       仅进行状态与参数检查，不执行安装/写服务/放行等
                          （同时打印目标运行用户与已部署 User=）
--repair                  仅修复/重写配置（systemd/证书等），默认不重装 derper
                          （已部署二进制与对齐目标版本不一致时会重装；
                          未指定用户时继承已部署 unit 的 User=）
--force                   强制全量重装（重装 derper、重签证书、重写服务）
                          替换已有证书时，非交互必须加 --accept-cert-rotation
--allow-non-global-ip     允许私有/保留/文档等非公网 IP（仅内网测试；
                          正式部署默认拒绝非全局可路由地址）

# 运行与维护
--health-check            仅输出健康检查摘要（不更改系统，可用于 cron/监控）
                          退出码：0 健康，1 已确认故障；2 保留给未知且不会被当成健康。任意非 0 都表示未通过
                          --metrics-textfile 写入失败时仍输出摘要，但退出码为 1，旧指标文件保持不变
                          不能与 --check/--dry-run/--repair/--force/--uninstall/--recover-interrupted 同用
--metrics-textfile <P>    将健康检查导出为 Prometheus 文本指标到路径 P
                          调度安装会把指标、状态及探针的相对路径转为绝对路径；cron 中的 % 自动转义
                          （必须与 --health-check 或 --install-healthcheck-cron 一起使用；结合 node_exporter 使用）
--uninstall               停止并卸载 derper 的 systemd 服务（保留二进制与证书；同时删除健康检查 timer/cron、证书维护 service/timer 与 --tls-connlimit 规则，
                          /usr/local/lib/derper-deploy 下的健康检查稳定副本保留，可手动删除）。
                          维护 unit 文件、启用或运行状态残留时退出非零，不报告完成
--purge                   搭配 --uninstall：额外删除安装目录（/opt/derper）
--purge-all               搭配 --uninstall：在 --purge 基础上同时删除二进制、/etc/derper/derper.env、健康检查稳定程序/状态、维护脚本副本及 target.conf、脚本创建的 tailscaled socket drop-in；防火墙规则和用户/组账户需手动确认
--recover-interrupted     显式恢复未完成的升级/迁移。不会自动继续中断的步骤。
                          存在未完成标记时，普通安装/修复/轮换/卸载会被阻断；恢复集与标记位于
                          /var/lib/derper-deploy（root 管理）。不能与安装、修复、检查或卸载同时使用。
```

> 兼容性：脚本优先使用新版 `-a :<PORT>` 指定监听；若不支持则回退到旧参数 `-https-port <PORT>`。若当前 derper 不支持 `-stun-port`，脚本仅允许默认端口 3478；传入其他 STUN 端口会明确报错并中止。

> 幂等说明：若检测到本机已存在“纯 IP 模式”的 derper，且 unit 与本次目标参数一致（IP、DERP/STUN 端口、运行用户、安全级别、客户端校验）、端口监听健康、证书为上游命名且匹配 IP、未临期、在线指纹一致，并且已安装 derper 版本与目标版本一致（非 `latest` 时），默认跳过安装；否则按需修复（含必要时重装 derper）。

---

## 幂等 / 可重入与修复

- 默认行为：先做状态检测，若已满足“纯 IP 模式”要求则跳过；否则按需修复（安装缺失组件、补生成证书、重写服务）。
- 检查模式：
  - 仅检查但不动系统：`bash scripts/deploy_derper_ip_selfsigned.sh --ip <你的公网IP> --check`
  - 输出 tailscale/derper/端口/证书/配置 等状态与建议动作。
- 修复模式（不中断可用的依赖）：
  - `sudo bash scripts/deploy_derper_ip_selfsigned.sh --ip <你的公网IP> --repair`
  - 行为：必要时重签证书、重写 systemd 单元并 enable+restart。未指定 `--user`/`--use-current-user`/`--dedicated-user` 时继承已部署 `User=`。
  - 替换已有证书会先预览新指纹 ACL；交互输入 `rotate`，非交互必须加 `--accept-cert-rotation`。
- 强制重装：
  - `sudo bash scripts/deploy_derper_ip_selfsigned.sh --ip <你的公网IP> --force`
  - 行为：重新安装 derper、重签证书、重写并重启服务。非交互重签同样需要 `--accept-cert-rotation`。
- 版本门槛（可选）：
  - 通过环境变量 `REQUIRED_TS_VER` 指定 tailscale 最低版本（默认 1.66.3），检查在 `--check/--dry-run` 输出中可见。

---

## 在 Tailscale 后台配置 derpMap

脚本会自动计算证书 DER 原始字节的 SHA256，并输出如下 ACL 片段（示例，RegionID 可自定义）：

```json
{
  "derpMap": {
    "OmitDefaultRegions": false,
    "Regions": {
      "900": {
        "RegionID": 900,
        "RegionCode": "my-derp",
        "RegionName": "My IP DERP",
        "Nodes": [
          {
            "Name": "900a",
            "RegionID": 900,
            "HostName": "<你的公网IP>",
            "DERPPort": 30399,
            "CertName": "sha256-raw:<脚本输出的指纹>"
          }
        ]
      }
    }
  }
}
```

将该片段粘贴到 Tailscale 管理后台 → Access Controls（ACL）中保存，等待 10–60 秒即可下发到客户端。

> 说明：使用 `CertName` 固定证书指纹，无需 `InsecureForTests`。若端口改为 443，请把 `DERPPort` 改为 443。

### 如何再次获取证书指纹

```bash
# 从日志获取（服务启动时会打印）
journalctl -u derper --no-pager | grep sha256-raw | tail -1

# 推荐：计算 derper 实际读取的证书指纹
openssl x509 -in /opt/derper/certs/<你的公网IP>.crt -outform DER | sha256sum | awk '{print $1}'

# 兼容链接（指向上述 .crt）
openssl x509 -in /opt/derper/certs/fullchain.pem -outform DER | sha256sum | awk '{print $1}'
```

> 自动重签会改变 `CertName`。脚本会在替换前打印待启用的新 ACL，但不会替你更新 Tailscale 后台。请安排变更窗口：先更新 ACL 再重启服务，或接受短暂中断后粘贴新指纹。非交互重签必须加 `--accept-cert-rotation`（`--yes` 不代替）。幂等修复在仅命名迁移时会尽量保留原证书，避免无谓指纹变化。
---

## 安全最佳实践

脚本默认实施了多项安全加固措施：

### 灵活的用户配置

**你可以选择谁来运行 derper** - 脚本支持三种模式：

1. **当前用户（默认，简单）**
   - 部署更简单，无需创建用户
   - 适合测试或个人/小团队服务器
   - 仍然通过 systemd 加固保持安全（见下文）

2. **专用 `derper` 用户（`--dedicated-user`）**（生产推荐）
   - 自动创建系统用户，无登录 shell，无家目录
   - 最小权限，与其他系统活动隔离
   - 生产环境最佳实践

3. **指定用户（`--user <username>`）**
   - 使用已有系统用户，如 `nobody`、`www-data` 等
   - 灵活集成到现有环境

**技术细节：**
- **端口 ≥ 1024（默认 30399）**：任何非 root 用户都可以运行 derper，无需特殊能力
- **端口 < 1024（如 443）**：脚本自动通过 systemd 授予 `CAP_NET_BIND_SERVICE` 能力，无论选择哪个用户
- **跨发行版兼容**：自动检测 `nologin` 路径（RHEL/CentOS 使用 `/sbin/nologin`，Debian/Ubuntu 使用 `/usr/sbin/nologin`，兜底使用 `/bin/false`）
- **健壮的用户创建**：创建前后强校验用户/组是否存在，失败时给出明确错误信息
- **非交互 root 默认**：当以 root 且非交互运行（无 `SUDO_USER`）且**未**显式传入 `--user`/`--use-current-user`/`--dedicated-user` 时，首次部署默认等同 `--dedicated-user`。已有部署会继承 unit 里的 `User=`，避免 `--repair` 静默改属主。

### systemd 安全加固

以下是默认节点状态目录、`standard` 安全级别的 `[Service]` 加固片段。完整服务还包含运行用户、`ExecStart` 等设置：

```ini
[Service]
# 防止权限提升
NoNewPrivileges=true

# 文件系统默认只读；隐藏用户主目录，隔离临时目录
ProtectSystem=strict
ProtectHome=true
PrivateTmp=true

# systemd 管理可写节点状态目录；安装树与证书保持只读
StateDirectory=derper
StateDirectoryMode=0700
ReadWritePaths=/var/lib/derper

# AF_UNIX 用于访问 tailscaled 的本地认证 socket
RestrictAddressFamilies=AF_UNIX AF_INET AF_INET6

# 仅允许服务所需的系统调用；拒绝时返回 EPERM
SystemCallFilter=@system-service
SystemCallErrorNumber=EPERM
```

默认 unit 用 `-c /var/lib/derper/derper.json` 保存节点身份；自定义 `NODE_STATE_DIR` 时以实际生成的 `ReadWritePaths` 和 `-c` 路径为准。`-verify-clients -socket /run/tailscale/tailscaled.sock` 需要 `AF_UNIX`。

旧安装迁移后，`/opt/derper/derper.json` 可能仍保留为节点私钥副本。先核对当前 unit 的 `-c`、运行用户可读性及服务健康，再按备份策略人工归档或清理旧文件；不能仅因旧路径存在就直接删除。

### 证书安全

- **私钥保护**：密钥文件权限 `640`（root + 服务组可读）
- **目录隔离**：证书目录（`/opt/derper/certs`）权限 `750`，所有权为 `root:<服务组>`（服务账户只读）
- **SHA256 校验**：Go 工具链下载前进行完整性检查

### 网络安全

- **客户端验证**：默认启用 `-verify-clients`（需要本地 tailscaled 认证）
- **防火墙指导**：脚本提供 UFW、firewalld 和 iptables 的配置说明
- **端口限制**：仅开放必要端口（DERP TLS + STUN UDP）

### 额外建议

生产环境部署建议：

1. **使用受信任的 CA 证书**而非自签证书（通过 Let's Encrypt/ACME 或组织 CA）
2. **部署在 443 端口**以获得更好的防火墙穿透性：`--derp-port 443`
3. **启用自动更新**：derper 二进制和系统包
4. **使用 Prometheus 监控**：使用 `--health-check --metrics-textfile` 进行告警
5. **定期证书轮换**：默认有效期 365 天；计划换证用 prepare/apply/cancel，详见维护指南。隔离 Tailnet 真写仍待办。

---

## 常用验证命令

```bash
# 服务状态与日志
systemctl status derper
journalctl -u derper -f

# 端口监听（TCP 30399、UDP 3478）
ss -tulpn | grep -E ':30399|:3478'

# TLS 握手（自签会提示不受信，属正常）
openssl s_client -connect <你的公网IP>:30399 -servername <你的公网IP>

# STUN 端口可达性（客户端/外部主机）
nc -zvu <你的公网IP> 3478

# 客户端观察 DERP：
tailscale netcheck

# 观察是否“经由 DERP(my-derp)”
tailscale ping -c 5 <对端 Tailscale IP>
```

---

## 防火墙配置（多平台支持）

脚本会自动检测并提供适合你的防火墙解决方案的指令：

### UFW (Ubuntu/Debian)

```bash
# 手动执行
ufw allow 30399/tcp
ufw allow 3478/udp

# 或使用 --auto-ufw 参数自动配置
sudo bash scripts/deploy_derper_ip_selfsigned.sh --ip <你的公网IP> --auto-ufw
```

### firewalld (RHEL/CentOS/Fedora)

```bash
firewall-cmd --permanent --add-port=30399/tcp
firewall-cmd --permanent --add-port=3478/udp
firewall-cmd --reload
```

### iptables (直接规则)

```bash
# 添加规则
iptables -I INPUT -p tcp --dport 30399 -j ACCEPT
iptables -I INPUT -p udp --dport 3478 -j ACCEPT

# 保存规则（Debian/Ubuntu 使用 netfilter-persistent）
netfilter-persistent save

# 或保存规则（RHEL/CentOS 使用 iptables-services）
service iptables save
```

**注意**：别忘了同时在云服务商的安全组中开放这些端口（阿里云、腾讯云、AWS 等）。

### 第三个端口：41641/udp（可选，默认不放行）

`41641` 是 tailscaled 的默认端口（`--port` 可改），承载 WireGuard 数据面与 disco 探测；**它不是 derper 的端口**，所以上面的 DERP/STUN 规则里没有它。默认启用 `-verify-clients` 时部署机上一定有本机 tailscaled，通常也就能看到这个 UDP 监听。

- 不放行：DERP TCP 中继仍可使用；本机与对端仍可能通过 NAT 穿透和出站 UDP 建立直连，实际路径以 `tailscale status` 为准。
- 放行：可提高对端与该服务器建立直连的成功率，代价是多一个对公网应答的 UDP 入口。STUN/UDP 探测受阻不等于 DERP/TCP 中继不可用。
- 脚本与 `--auto-ufw` 都不会添加该规则；需要时手动执行，并在云安全组入方向追加 `UDP 41641`：

```bash
# UFW
ufw allow 41641/udp

# firewalld
firewall-cmd --permanent --add-port=41641/udp && firewall-cmd --reload

# iptables
iptables -I INPUT -p udp --dport 41641 -j ACCEPT
```

---

## 排障

### 获取证书指纹（日志/在线握手速查）

当需要在 ACL 中填写 `CertName`（sha256-raw:<hex>）或怀疑证书不一致时，可用下列两种方式快速获取当前指纹：

1) 从 systemd 日志提取（服务启动时 derper 会打印）

```bash
journalctl -u derper --no-pager | grep -oE 'sha256-raw:[0-9a-f]+' | tail -1
```

2) 在线 TLS 握手抓取当前证书并计算（无需登录服务器文件系统）

Linux（使用 sha256sum）：

```bash
openssl s_client -connect <你的公网IP>:<DERP_PORT> -servername <你的公网IP> -showcerts </dev/null \
  | sed -n '/-----BEGIN CERTIFICATE-----/,/-----END CERTIFICATE-----/p' \
  | openssl x509 -outform DER \
  | sha256sum | awk '{print $1}'
```

macOS（使用 shasum）：

```bash
openssl s_client -connect <你的公网IP>:<DERP_PORT> -servername <你的公网IP> -showcerts </dev/null \
  | sed -n '/-----BEGIN CERTIFICATE-----/,/-----END CERTIFICATE-----/p' \
  | openssl x509 -outform DER \
  | shasum -a 256 | awk '{print $1}'
```

补充：若已在本机上生成证书文件，也可以直接对文件求指纹（与“如何再次获取证书指纹”一致）：

```bash
openssl x509 -in /opt/derper/certs/<你的公网IP>.crt -outform DER | sha256sum | awk '{print $1}'
# 或兼容链接
openssl x509 -in /opt/derper/certs/fullchain.pem -outform DER | sha256sum | awk '{print $1}'
```

提示：将 `<DERP_PORT>` 替换为实际端口（默认为 30399）。若握手失败，请检查云安全组/本机防火墙放行、`derper` 运行状态以及端口占用情况。

---

## 监控与告警（健康检查 + Prometheus）

### 健康检查（适合 cron/timer 周期执行）

```bash
# 仅输出健康摘要（不更改系统）
sudo bash scripts/deploy_derper_ip_selfsigned.sh --ip <你的公网IP> --health-check

# 同时导出 Prometheus 文本指标（供 node_exporter textfile collector 抓取）
sudo bash scripts/deploy_derper_ip_selfsigned.sh \
  --ip <你的公网IP> \
  --health-check \
  --metrics-textfile /var/lib/node_exporter/textfile_collector/derper.prom
```

退出码语义（可用于 shell/监控判定）：

```text
0  关键健康项全部正常（服务、端口、目标配置和证书均正常，在线证书与磁盘证书一致；启用 -verify-clients 时 tailscaled 运行，且以 derper 服务用户身份实际请求 LocalAPI 成功）
1  至少一项关键健康检查已确认失败，或 --metrics-textfile 写入失败
2  结果未知：当前身份无权限读取证书目录，或无法以 derper 服务用户身份实际请求 tailscaled LocalAPI 进行确认；未知不会被当成健康
```

任意非 0 都表示未通过，旧的 `if ! --health-check` 写法无需修改。

> 💡 **v0.2.2 改进**：`--metrics-textfile` 写入失败时不再导致脚本中止，会输出警告并继续执行。
>
> 💡 **v0.2.5 改进**：健康检查会实际连接 DERP TLS 端口，对比在线证书与磁盘证书指纹，避免续签后服务仍提供旧证书时误报健康。
>
> 💡 **v0.2.14 改进**：退出码区分已确认故障（1）与未知（2）；启用 `-verify-clients` 时把 tailscaled 运行状态与 LocalAPI 鉴权纳入判定；证书与私钥错配会被识别并阻止重启；新增 `derper_check_unknown` 与 `derper_metrics_unixtime` 指标。

示例（仅在异常时报警）：

```bash
if ! sudo bash scripts/deploy_derper_ip_selfsigned.sh --ip <你的公网IP> --health-check >/tmp/derper_health.txt 2>&1; then
  echo "[ALERT] DERP 健康检查失败" >&2
  tail -n +1 /tmp/derper_health.txt >&2
fi
```

示例输出（节选）：

```text
✅ 服务：derper 处于运行中
✅ 端口：TLS 30399/tcp 正在监听
✅ 端口：STUN 3478/udp 正在监听
✅ 配置：当前 unit 为纯 IP 模式
✅ 配置：当前 unit 与本次目标参数一致
✅ 证书：在线服务与磁盘证书一致
✅ 证书：命名兼容 derper manual（<hostname>.crt/.key）
✅ 客户端校验运行参数：已确认启用 -verify-clients
✅ LocalAPI：已确认 derper 服务用户可访问
✅ 证书：有效期剩余 287 天
ℹ️  资源：derper 内存 RSS 约 3 MiB
```

未知结果会以 ⚠️ 行提示（例如"证书：无权限确认"或"客户端校验运行参数：无法读取实际进程参数，状态未知"），并返回退出码 2。脚本在调用者（常为 root）请求成功后，会切换为 unit 中的 `User=` 实际请求 LocalAPI；socket 属主/权限位以及调用者自身能访问都只能作为线索，不能代替该请求。无法切换身份时结果为未知。

Prometheus 指标样例（文本文件内容）：

```text
derper_up 1
derper_healthy 1
derper_tls_listen 1
derper_stun_listen 1
derper_cert_days_remaining 287
derper_verify_clients 1
derper_pure_ip_config_ok 1
derper_desired_config_ok 1
derper_cert_live_match 1
derper_metrics_unixtime 1792540800
derper_check_unknown 0
derper_process_rss_bytes 3145728
```

说明：
- 本脚本内置的是"textfile 导出"方式，推荐与 `node_exporter` 的 `--collector.textfile` 配合；
- 若你已部署 `node_exporter`（默认监听 9100），Prometheus 直接抓取其 9100 端口，同时开启 textfile 收集上述文件；
- 如需更换文件路径，请对应调整 `node_exporter` 的 `--collector.textfile.directory` 参数；
- `derper_healthy` 在任一检查失败或结果未知时为 0；`derper_check_unknown` 为 1 表示结果未知而非已确认故障；`derper_metrics_unixtime` 长期不变说明调度没有在跑。

无人值守调度（推荐）：

```bash
# 部署或 --repair 时附带安装；对已部署且健康的服务器单独执行也只会更新调度（幂等）
sudo bash scripts/deploy_derper_ip_selfsigned.sh --ip <你的公网IP> --install-healthcheck-cron \
  --metrics-textfile /var/lib/node_exporter/textfile_collector/derper.prom
```

- 有 systemd 时写入 `derper-healthcheck.timer` + `derper-healthcheck.service`（每 5 分钟），并删除旧的 `/etc/cron.d/derper-healthcheck`；没有 systemd 时写入该 cron 文件。
- 调度以 `bash` 显式调用 root 管理的稳定副本（默认 `/usr/local/lib/derper-deploy/deploy_derper_ip_selfsigned.sh`），源脚本没有可执行位或之后被移走都不影响；重复执行只更新这一套调度，不会出现 cron 与 timer 并存。
- 安装或迁移任一步失败都会回滚到原有调度并返回非 0；原本停止或禁用的 timer 不会被拉起。
- 查看：`systemctl list-timers derper-healthcheck.timer`、`journalctl -u derper-healthcheck.service`。

手工 crontab 示例（每 1 分钟刷新指标）：

```cron
* * * * * root bash /路径/scripts/deploy_derper_ip_selfsigned.sh --ip <你的公网IP> --health-check --metrics-textfile /var/lib/node_exporter/textfile_collector/derper.prom >/var/log/derper_health.log 2>&1
```

---

## 运行中的 `tailscaled`（用于客户端校验）

若脚本/服务启用 `-verify-clients`，本机需有 `tailscaled` 在运行并登录 Tailnet：

```bash
sudo systemctl enable --now tailscaled
sudo tailscale up
# 或：sudo tailscale up --authkey tskey-xxxx
```

如暂时无法登录，可在运行脚本时追加 `--no-verify-clients`（仅测试）。

---

## 卸载

```bash
# 停止并卸载 systemd 服务（保留二进制与证书；同时删除健康检查 timer/cron、证书维护 service/timer 与 --tls-connlimit 规则）
sudo bash scripts/deploy_derper_ip_selfsigned.sh --uninstall

# 卸载并清理安装目录（证书等）
sudo bash scripts/deploy_derper_ip_selfsigned.sh --uninstall --purge

# 完全清理（包含二进制、/etc/derper/derper.env 和脚本创建的 tailscaled socket drop-in；不自动删除防火墙规则和用户/组账户）
sudo bash scripts/deploy_derper_ip_selfsigned.sh --uninstall --purge-all
```

注意：卸载不影响 Tailscale 本体（tailscaled、客户端等）。若需一起移除，请按发行版常规方式操作。普通卸载和 `--purge` 保留健康检查稳定副本及维护脚本副本；`--purge-all` 删除稳定程序和 status（默认目录 `/usr/local/lib/derper-deploy/`，并兼顾 cron 回退目录），以及维护脚本副本和 `target.conf`，空目录一并移除。目录内其他用户文件保留；副本目录为符号链接或删除失败时返回非零。健康检查调度、维护 service/timer、限流规则、主 unit、二进制或受管目录的删除失败都会聚合报告；其余清理仍继续，但最终退出非零且不报告“完成”。

---

## 常见问题与排错

- Go 代理超时：
  - 使用国内代理与校验镜像，例如：
    ```bash
    --goproxy https://goproxy.cn,direct --gosumdb sum.golang.google.cn
    ```
- Go 模块代理解析 commit/revision 失败（报错含 `invalid version`，且 direct 源码访问出现 `git ls-remote` 或 `git fetch` 的 `exit status 128`）：
  - 原因：启用 `-verify-clients` 且未指定 `--derper-version` 时，脚本先把 tailscaled 报告的 revision 解析为规范模块版本，成功后按该模块版本安装；代理若暂时无法完成解析，Go 会按 `GOPROXY` 列表回退 `direct` 直连 GitHub，大陆网络通常被阻断。
  - 处理：先原样重试，代理侧解析失败多为瞬时；持续失败时改用支持 revision 查询的代理，例如 `--goproxy https://proxy.golang.com.cn,direct --gosumdb sum.golang.google.cn`。不要为绕过该失败关闭 `-verify-clients` 或校验数据库。
  - 影响范围：失败发生在候选二进制发布之前，现有 derper 不会被替换。
- Go 版本与工具链：
  - 基础 Go ≥1.21 只负责启动自动工具链机制，不等于满足目标 derper 的编译要求。脚本通过实际目标模块查询显示模块 Go 要求，并默认用 `--gotoolchain auto` 经当前 GOPROXY/GOSUMDB 下载和校验所需工具链。
  - 基础 Go 已满足启动门槛时，go.dev 不可达不妨碍经模块代理获取工具链；只有仍需下载基础 Go 官方包时才检查 go.dev。目标查询或校验失败会非零退出，不关闭校验或发布未确认候选。
  - GOSUMDB 查询出现瞬时 `unexpected EOF` 或 TLS handshake timeout 时，可原样重试并利用已校验缓存；不得用 `--gosumdb off`、关闭校验或改用未知来源来绕过。
  - root 构建的 `GOPATH`、`GOMODCACHE`、`GOCACHE` 持久保存在 `/var/cache/derper-deploy/go-build`，跨运行复用，退出时不删除；可通过 `DERPER_GO_BUILD_CACHE_DIR` 指定满足属主和路径要求的缓存目录。非 root 的独立查询/测试缓存使用本次安全临时目录。查询与构建的 `GOTMPDIR`、`TMPDIR` 使用经空间预检的临时目录并在退出时清理；不写入或删除调用者已有的 `~/go`。详见[Go 构建缓存与磁盘空间](MAINTENANCE_CN.md#go-构建缓存与磁盘空间)。
- `derper --version` 显示 `ERR-BuildInfo`：
  - 这是 `go install tailscale.com/cmd/derper@版本` 未注入上游 release 版本戳的显示问题，不代表模块版本或服务异常。用 `go version -m /usr/local/bin/derper` 或脚本 `status` 核对实际模块版本；无 Go 时脚本也从二进制模块信息兜底解析。
- derper 参数不兼容：
  - 新版移除 `-https-port`，使用 `-a :<PORT>`。脚本已自动适配，无需手工更改。
- `-verify-clients` 失败：
  - 确认 `tailscaled` 正常，并以实际 derper 服务用户请求 LocalAPI。不要为使诊断通过而关闭客户端校验；`--no-verify-clients` 仅用于明确隔离的测试环境。
- IPv6 健康告警（`ip6tables MARK`）：
  - 尝试：`sudo modprobe xt_mark && sudo systemctl restart tailscaled`
  - 或切换到 legacy 后端：
    ```bash
    sudo update-alternatives --set iptables /usr/sbin/iptables-legacy
    sudo update-alternatives --set ip6tables /usr/sbin/ip6tables-legacy
    sudo systemctl restart tailscaled
    ```
- 端口被拦截：
  - 确认“云安全组 + 本机防火墙（如 UFW）”已放行 `DERP_PORT/tcp` 与 `3478/udp`。

---

## 变更端口到 443（可选）

部分网络更友好于 `443/tcp`：

1) 修改服务监听端口：运行脚本时 `--derp-port 443`。
2) 在 ACL 中把 `DERPPort` 改为 `443`。
3) 放行云安全组/本地防火墙的 `443/tcp`。

> 说明：仍然使用“基于 IP 的自签证书 + CertName 指纹”来校验。

---

## 维护与升级

```bash
# 查看/重启服务
systemctl status derper
systemctl restart derper

# 升级 derper 二进制（保留现有服务与证书）
GOTOOLCHAIN=auto go install tailscale.com/cmd/derper@latest
systemctl restart derper

# 备份证书（指纹变化会导致 ACL 需更新）
tar -C /opt/derper -czf derper-certs-backup.tgz certs/
```

卸载（慎用）：

```bash
sudo systemctl disable --now derper
sudo rm -f /etc/systemd/system/derper.service
sudo systemctl daemon-reload
sudo rm -rf /opt/derper
sudo rm -f /usr/local/bin/derper
```

---

## 待办清单（Checklist）

- 服务器放行 `DERP_PORT/tcp` 与 `3478/udp`（云安全组 + 本机防火墙）。
- 运行脚本并记录输出的 `CertName` 指纹。
- 将本节点 `derpMap` 片段合并到最新策略，保留 grants、ssh、其他规则和 Regions，使用 `CertName` 并核对客户端实际下发。
- 在客户端运行 `tailscale netcheck`、`tailscale ping` 验证 “via DERP(my-derp)”。
- 备份 `/opt/derper/certs/`，以防证书变化导致指纹变更。
