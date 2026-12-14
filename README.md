# Tailscale DERP Quick Deploy

[English](#english) · [中文](#中文) · v0.3.3 · [MIT](LICENSE)

## English

**Run a Tailscale relay on a Linux server with a public IPv4 address.** You can skip buying a domain, setting up DNS and requesting a public certificate. Devices can use the relay when they cannot connect directly.

The script installs Go as needed, builds `derper` to match the local Tailscale version, issues a self-signed certificate and starts a systemd service. It enables client verification by default and generates a `derpMap` entry with the certificate fingerprint.

### 1. Prepare the server

You need sudo access and permission to edit the tailnet policy. Allow **30399/TCP** (DERP) and **3478/UDP** (STUN) in both the cloud security group and the host firewall. Forward both ports if the server sits behind a router.

Use a server with systemd, Tailscale and Git installed. Skip the first two commands if the server already belongs to the target tailnet.

```bash
sudo systemctl enable --now tailscaled
sudo tailscale up
tailscale status

git clone https://github.com/wangminle/tailscale-derp-quick-deploy.git
cd tailscale-derp-quick-deploy
```

### 2. Check and deploy

Replace `YOUR_PUBLIC_IPV4` with the server’s public IPv4 address. Run the following commands from the repository root in the same terminal.

```bash
IP=YOUR_PUBLIC_IPV4
SCRIPT=scripts/deploy_derper_ip_selfsigned.sh
sudo bash "$SCRIPT" check --ip "$IP" --dedicated-user
```

Once the checks pass, confirm that the Region ID (default `900`) is available. Then deploy with a dedicated service account. If the host uses UFW, append `--auto-ufw` to the `deploy` command to allow both ports.

```bash
sudo bash "$SCRIPT" deploy --ip "$IP" --dedicated-user
sudo bash "$SCRIPT" status --ip "$IP"
```

The first download and build can take a while. The terminal shows an estimated duration. Progress stays at or below 90% until the build command succeeds, then reaches 100%.

### 3. Add the relay to your tailnet and verify it

1. Open **Access Controls** in the Tailscale admin console. If your policy has no `derpMap`, add that field from the deployment output. Otherwise, merge just the new region into `derpMap.Regions`. Keep the existing regions and access rules.
2. Save the policy. On **another device in the same tailnet**, check the new region’s IP, ports, `CertName` fingerprint and latency.

```bash
tailscale debug derp-map
tailscale netcheck
```

A latency result shows that the client can probe the relay. Follow the [end-to-end checks](docs/ACCEPTANCE_EN.md) to confirm that traffic uses it.

### Common commands

Run these on the server. In a new terminal, return to the repository and set `IP` and `SCRIPT` again.

| Task | Command |
| --- | --- |
| Generate a deployment command interactively | `sudo bash "$SCRIPT" wizard` |
| Print this node’s Regions fragment again | `sudo bash "$SCRIPT" derpmap --ip "$IP"` |
| Check health as JSON | `sudo bash "$SCRIPT" status --ip "$IP" --format json` |
| Follow service logs | `sudo journalctl -u derper -f` |
| Repair the service configuration | `sudo bash "$SCRIPT" repair --ip "$IP" --dedicated-user` |
| Remove the service but keep the binary and current certificate | `sudo bash "$SCRIPT" uninstall` |
| List all options | `bash "$SCRIPT" --help` |

Add `--install-healthcheck-cron` during deployment to check health every five minutes. **Automatic certificate rotation requires separate authorization and setup.** Use `--cert-days` to set certificate lifetime and `--derper-version` to pin the build version. Reuse any custom port or region options in later commands.

[Installation](docs/INSTALL_WORKFLOW_EN.md) · [Options and troubleshooting](docs/REFERENCE_EN.md) · [Maintenance](docs/MAINTENANCE_EN.md) · [Automatic rotation](docs/AUTO_MAINTENANCE_EN.md) · [Changelog](docs/CHANGELOG_EN.md)

---

## 中文

**用一台有公网 IPv4 的 Linux 服务器搭建自己的 Tailscale 中继。** 无需购买域名、配置 DNS 或申请公网证书。设备无法直连时，可以通过这个节点转发流量。

脚本会按需安装 Go、构建与本机 Tailscale 版本匹配的 `derper`，签发自签证书，配置并启动 systemd 服务。默认开启客户端校验，并生成带证书指纹的 `derpMap` 片段，省去手写服务文件和提取指纹的步骤。

### 1. 准备服务器

准备好 sudo 权限和 Tailnet 策略编辑权限。在云安全组和主机防火墙放行 **30399/TCP**（DERP）和 **3478/UDP**（STUN）。服务器在路由器后面时，还要转发这两个端口。

服务器需使用 systemd，并已安装 Tailscale 和 Git。若已登录目标 Tailnet，可跳过前两条命令。

```bash
sudo systemctl enable --now tailscaled
sudo tailscale up
tailscale status

git clone https://github.com/wangminle/tailscale-derp-quick-deploy.git
cd tailscale-derp-quick-deploy
```

### 2. 预检并部署

将 `YOUR_PUBLIC_IPV4` 换成服务器的公网 IPv4。以下命令在仓库根目录、同一个终端中运行。

```bash
IP=YOUR_PUBLIC_IPV4
SCRIPT=scripts/deploy_derper_ip_selfsigned.sh
sudo bash "$SCRIPT" check --ip "$IP" --dedicated-user
```

预检通过后，确认 Region ID（默认 `900`）未被其他节点占用，再用专用账户部署。主机使用 UFW 时，可在 `deploy` 命令末尾加 `--auto-ufw` 放行这两个端口。

```bash
sudo bash "$SCRIPT" deploy --ip "$IP" --dedicated-user
sudo bash "$SCRIPT" status --ip "$IP"
```

下载和编译时，终端会显示预估耗时。运行中最多显示 90%，构建命令成功后显示 100%。

### 3. 将中继加入策略并验证

1. 在 Tailscale 管理后台打开 **Access Controls**。若策略中还没有 `derpMap`，添加脚本输出的同名字段。已有配置时，只把新区域合并到 `derpMap.Regions`，保留其他区域和访问规则。
2. 保存后，在**同一 Tailnet 的另一台设备**上运行下列命令，核对新区域的 IP、端口、`CertName` 指纹及延迟。

```bash
tailscale debug derp-map
tailscale netcheck
```

看到区域和延迟说明客户端能探测到节点。要确认流量实际经过该中继，按[跨节点验收指南](docs/ACCEPTANCE_CN.md)验证。

### 常用操作

在服务器上执行。若换了终端，请先回到仓库目录并重新设置 `IP` 和 `SCRIPT`。

| 需要做什么 | 命令 |
| --- | --- |
| 用交互向导生成部署命令 | `sudo bash "$SCRIPT" wizard` |
| 重新获取本节点的 Regions 片段 | `sudo bash "$SCRIPT" derpmap --ip "$IP"` |
| 查看健康状态（JSON） | `sudo bash "$SCRIPT" status --ip "$IP" --format json` |
| 跟踪服务日志 | `sudo journalctl -u derper -f` |
| 修复服务配置 | `sudo bash "$SCRIPT" repair --ip "$IP" --dedicated-user` |
| 卸载服务，保留二进制和当前证书 | `sudo bash "$SCRIPT" uninstall` |
| 查看全部选项 | `bash "$SCRIPT" --help` |

部署时可加 `--install-healthcheck-cron` 每 5 分钟检查一次。**自动换证需单独授权和启用。** 用 `--cert-days` 设置证书有效期，`--derper-version` 指定构建版本。自定义端口或区域时，请在后续命令中沿用相同参数。

[安装流程](docs/INSTALL_WORKFLOW_CN.md) · [参数与排障](docs/REFERENCE_CN.md) · [维护与换证](docs/MAINTENANCE_CN.md) · [自动换证](docs/AUTO_MAINTENANCE_CN.md) · [更新日志](docs/CHANGELOG_CN.md)
