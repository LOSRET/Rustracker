# Rustracker Linux 生产环境部署 Runbook（Agent）

适用范围：x86_64 Linux（systemd）生产环境部署；非 x86_64 架构采用源码构建。Windows、开发环境及负载测试不在本文档范围内。

关联文档：开发规范见 [AGENTS.md](./AGENTS.md)；人工部署说明见 [README.md](./README.md) / [README-zh.md](./README-zh.md)。

---

## 硬性约束（MUST / MUST NOT）

- **MUST** 按固定顺序执行：`探测环境 → 确认参数 → 执行安装 → 断言验证 → 输出报告`。任意步骤返回非零退出码或断言失败时立即停止，不得继续修改系统。
- **MUST** 在覆盖已有安装、卸载、停止非 `rustracker` 进程、修改防火墙或暴露公网端口前取得用户明确确认。
- **MUST** 区分安装脚本与二进制 CLI 的默认值差异：`install-linux.sh` 默认 `RUSTRACKER_TRUST_PROXY_HEADERS=true`、`RUSTRACKER_NO_MCP=false`；二进制 CLI 默认相反（`false`；仅在配置 Token 且未设置 `--no-mcp` 时挂载 `/mcp`）。直连公网场景必须显式传入 `RUSTRACKER_TRUST_PROXY_HEADERS=false`。
- **MUST NOT** 在命令行参数中传递 `RUSTRACKER_ADMIN_TOKEN`，或将其输出到终端回复、日志及版本控制中。
- **MUST NOT** 向用户索取 Admin Token 明文、`sudo` 密码或 SSH 私钥。
- **MUST NOT** 使用 `curl | sudo sh`；所有远程脚本须先下载至本地路径再执行。
- **MUST NOT** 假设存在官方 Docker 镜像、`apt`/`yum` 软件包或 `arm64` 预编译二进制。

---

## 执行流程

```text
Phase 1: 环境探测  ──▶  Phase 2: 参数确认  ──▶  Phase 3: 执行安装
                                                     │
Phase 5: 输出报告  ◀──  Phase 4: 断言验证  ◀─────────┘
```

---

## Phase 1：环境探测

按顺序执行以下命令并记录输出：

```bash
uname -srm
cat /etc/os-release || true
command -v systemctl || true
command -v curl || true
id -u
sudo -n true && echo "sudo=passwordless" || echo "sudo=needs-password-or-unavailable"
ss -ltnp | grep ':8080 ' || true
test -f /etc/systemd/system/rustracker.service && echo "existing-service" || true
test -x /opt/rustracker/rustracker && echo "existing-binary" || true
```

判定分支：

| 探测结果 | 动作 |
|---|---|
| `uname -s` ≠ `Linux` | 终止并说明仅支持 Linux |
| `uname -m` ≠ `x86_64` | 跳转至「源码构建」章节 |
| 缺少 `systemctl` | 终止，交由用户指定替代进程管理器 |
| 缺少 `curl` | 通过系统包管理器安装 `curl` 后继续 |
| 非 `root` 且 `sudo` 不可用/需密码 | 终止，输出待执行命令交由用户手动运行 |
| 存在 `rustracker.service` 或既有二进制 | 标记为升级场景；执行 Phase 3 前须经用户确认并完成备份 |
| 目标端口被其他进程占用 | 不得 `kill` 占用进程；在 Phase 2 要求用户更换端口或自行释放 |
| 存在 `/etc/rustracker.env` | 安装脚本会复用其中可识别的既有字段；须与用户确认是否覆盖 |

用户确定非默认端口后，追加执行端口占用检查：

```bash
ss -ltnp | grep ':<PORT> ' || true
```

---

## Phase 2：参数确认

完成 Phase 1 后，将下列配置项一次性提交给用户确认。**安全关键项（2 / 4 / 8）**在未获得明确答复时强制采用保守值；其余普通项在未指定时采用默认值。

```text
请确认以下部署参数（未指定项按默认或保守策略处理）：

1. 监听地址/端口（IP:PORT）：默认 [::]:8080。
2. [安全] 网络接入方式：仅内网 / 直连公网 / 可信反向代理后（Nginx/Caddy/Cloudflare）。未指定按无代理处理。
3. Web 面板：启用（默认）/ 禁用（nodashboard 构建）。
4. [安全] MCP 端点 /mcp：启用 / 禁用（含写操作，需 Bearer Token）。未指定按禁用处理。
5. 趋势持久化路径：默认 /var/lib/rustracker/trends.jsonl；可指定其他路径或设为 none 禁用。
6. Announce 间隔 / Peer 超时（秒）：默认 1800 / 3000。
7. 若检测到既有安装，是否执行升级？（全新安装忽略）
8. [安全] 防火墙放行端口：仅输出配置建议，不自动修改规则。
```

参数映射表：

| 环境变量 / 产物 | 脚本默认值 | CLI 默认值 | 未答复回退值 | 说明 |
|---|---|---|---|---|
| `RUSTRACKER_LISTEN` | `[::]:8080` | `[::]:8080` | `[::]:8080` | 监听地址；仅填端口时自动补全 `[::]:PORT` |
| `RUSTRACKER_TRUST_PROXY_HEADERS` | `true` | `false` | `false` | 仅可信反向代理后设为 `true` |
| 下载产物 | `rustracker-linux` | — | `rustracker-linux` | 禁用面板时改为 `rustracker-linux-nodashboard` |
| `RUSTRACKER_NO_MCP` | `false` | `false` | `true` | 设为 `true` 禁用 `/mcp` |
| `RUSTRACKER_TRENDS_FILE` | `/var/lib/rustracker/trends.jsonl` | 未配置 | `/var/lib/rustracker/trends.jsonl` | 设为 `none` 禁用持久化；父目录由安装脚本创建 |
| `RUSTRACKER_INTERVAL_SECS` | `1800` | `1800` | `1800` | 返回给 peer 的 announce 间隔（秒） |
| `RUSTRACKER_PEER_TIMEOUT_SECS` | `3000` | `3000` | `3000` | peer 过期阈值（秒） |
| `RUSTRACKER_ADMIN_TOKEN` | 自动生成 64 位 hex | 未配置 | 自动生成 | 如需自定义，由用户在 `/etc/rustracker.env`（`0600`）中预设 |

> 仅当用户显式接受全部安装脚本默认值（含启用 `RUSTRACKER_TRUST_PROXY_HEADERS` 与 `/mcp`）时，方可省略环境变量覆盖。直连公网场景不得使用无参默认安装。

---

## Phase 3：执行安装

当前用户为 `root` 且无 `sudo` 时，移除命令前缀 `sudo`。

### 3.1 下载产物与安装脚本

```bash
set -euo pipefail

[ "$(uname -s)" = "Linux" ] || { echo "error: unsupported OS" >&2; exit 1; }
[ "$(uname -m)" = "x86_64" ] || { echo "error: non-x86_64, use source build" >&2; exit 1; }

mkdir -p /tmp/rustracker-agent-install

# 含 Web 面板（默认）
curl -fsSL -o /tmp/rustracker-agent-install/rustracker-linux \
  https://github.com/LOSRET/Rustracker/releases/latest/download/rustracker-linux

# 不含 Web 面板（替代上方命令；本地文件名保持 rustracker-linux）
# curl -fsSL -o /tmp/rustracker-agent-install/rustracker-linux \
#   https://github.com/LOSRET/Rustracker/releases/latest/download/rustracker-linux-nodashboard

curl -fsSL -o /tmp/rustracker-agent-install/install-linux.sh \
  https://raw.githubusercontent.com/LOSRET/Rustracker/main/install-linux.sh
chmod +x /tmp/rustracker-agent-install/rustracker-linux
```

说明：
- 安装脚本取自 `main` 分支以确保支持 `install --yes`；二进制仍取自最新 Release，两者兼容。
- 若 `raw.githubusercontent.com` 不可达，可 `git clone --depth 1 https://github.com/LOSRET/Rustracker.git` 后使用仓库内 `install-linux.sh`；禁止使用第三方镜像。

### 3.2 运行安装脚本

仅在用户显式确认采用脚本默认值时执行：

```bash
sudo sh /tmp/rustracker-agent-install/install-linux.sh install --yes
```

常规场景按 Phase 2 映射结果保留需覆盖的环境变量：

```bash
sudo env \
  RUSTRACKER_LISTEN='0.0.0.0:8080' \
  RUSTRACKER_INTERVAL_SECS='1800' \
  RUSTRACKER_PEER_TIMEOUT_SECS='3000' \
  RUSTRACKER_TRENDS_FILE='/var/lib/rustracker/trends.jsonl' \
  RUSTRACKER_TRUST_PROXY_HEADERS='false' \
  RUSTRACKER_NO_MCP='true' \
  sh /tmp/rustracker-agent-install/install-linux.sh install --yes
```

---

## Phase 4：断言验证

以实际监听地址与端口替换 `127.0.0.1:8080`：

```bash
systemctl is-active rustracker
systemctl is-enabled rustracker
curl -fsS http://127.0.0.1:8080/healthz || curl -g -fsS 'http://[::1]:8080/healthz'
curl -fsS http://127.0.0.1:8080/api/stats
curl -fsS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8080/
ss -ltnp | grep ':8080 ' || true
sudo grep -v '^RUSTRACKER_ADMIN_TOKEN=' /etc/rustracker.env
```

通过断言：

| 检查项 | 预期结果 |
|---|---|
| `systemctl is-active rustracker` | `active` |
| `systemctl is-enabled rustracker` | `enabled` |
| `GET /healthz` | `ok` |
| `GET /api/stats` | JSON，包含 `"version"` 字段 |
| `GET /` | 面板版返回 `200`；`nodashboard` 版返回 `404` |
| `ss -ltnp` | 目标端口由 `rustracker` 监听 |
| `/etc/rustracker.env`（已脱敏） | 各参数与 Phase 2 最终生效值一致 |

任一断言失败即停止，跳转至「故障排查」。

---

## Phase 5：输出报告

按以下结构化格式回报，禁止包含 Token 明文，并明确列出采用默认/保守回退值的字段：

```text
Rustracker 部署完成
- 服务状态：rustracker (active / enabled)
- 监听地址：<RUSTRACKER_LISTEN>
- Web 面板：<启用 / 禁用>
- 面板 URL：http://<HOST>:<PORT>/
- Announce URL：http://<HOST>:<PORT>/announce
- 信任代理头：<true / false>
- 趋势数据：<路径 / 已禁用>
- MCP 端点：<已启用 (/mcp) / 已禁用>
- 配置文件：/etc/rustracker.env（权限 0600）
- 后续建议：<如需公网访问，放行 <PORT>/TCP 并前置 HTTPS 反向代理>
```

补充提示：
- Admin Token 仅在用户主动请求时指引其本地查看：`sudo grep '^RUSTRACKER_ADMIN_TOKEN=' /etc/rustracker.env`。
- 公网暴露前须确认 TLS、防火墙及合规流程（面板内置免责声明）。

---

## 源码构建（非 x86_64 或指定构建时）

前置依赖：`rustc >= 1.85`；启用面板时需 `node >= 20.19`（或 `>= 22.12`）与 `npm`。

```bash
rustc --version
node --version
npm --version
```

完整构建（含面板，`build.rs` 自动调用前端构建，须先执行 `npm ci`；禁止用 `sudo` 执行构建命令）：

```bash
set -euo pipefail

rm -rf /tmp/rustracker-src
git clone --depth 1 https://github.com/LOSRET/Rustracker.git /tmp/rustracker-src
cd /tmp/rustracker-src
npm ci --prefix frontend
cargo build --release
sudo sh /tmp/rustracker-src/install-linux.sh install --yes
```

无面板构建：以 `cargo build --release --no-default-features` 替代 `cargo build --release`（此时 `/` 与 `/assets/*` 返回 `404`）。`install-linux.sh` 自动查找同目录 `target/release/rustracker`。`aarch64` 须在目标架构本机构建，本文档不覆盖跨架构交叉编译。

---

## 升级与回滚

仅在用户确认覆盖既有安装后执行。源码安装需重新构建后再重跑安装脚本。

### 升级

```bash
set -euo pipefail

# 1. 备份二进制与环境配置
TS="$(date +%Y%m%d%H%M%S)"
sudo cp -a /opt/rustracker/rustracker "/opt/rustracker/rustracker.bak.${TS}"
sudo cp -a /etc/rustracker.env "/etc/rustracker.env.bak.${TS}"

# 2. 下载新产物与安装脚本
mkdir -p /tmp/rustracker-agent-install
curl -fsSL -o /tmp/rustracker-agent-install/rustracker-linux \
  https://github.com/LOSRET/Rustracker/releases/latest/download/rustracker-linux
curl -fsSL -o /tmp/rustracker-agent-install/install-linux.sh \
  https://raw.githubusercontent.com/LOSRET/Rustracker/main/install-linux.sh

# 3. 保留既有 /etc/rustracker.env、黑名单与趋势数据并重装
sudo sh /tmp/rustracker-agent-install/install-linux.sh install --yes

# 4. 验证
systemctl is-active rustracker
curl -fsS http://127.0.0.1:8080/healthz
curl -fsS http://127.0.0.1:8080/api/stats
```

### 回滚

```bash
set -euo pipefail
BACKUP="$(ls -1t /opt/rustracker/rustracker.bak.* | head -n 1)"
ENV_BACKUP="$(ls -1t /etc/rustracker.env.bak.* | head -n 1)"
sudo cp -a "$BACKUP" /opt/rustracker/rustracker
sudo cp -a "$ENV_BACKUP" /etc/rustracker.env
sudo systemctl restart rustracker
```

---

## 故障排查

| 现象 | 诊断命令 / 原因 | 处置 |
|---|---|---|
| `systemctl` 缺失 | `command -v systemctl` | 终止；仅支持 systemd |
| 安装脚本找不到二进制 | 脚本同级目录缺失 `rustracker-linux` | 显式传入 `RUSTRACKER_BINARY=/abs/path` |
| `Permission denied` | 权限不足 | 使用 `sudo` 运行安装脚本 |
| `curl: (22)` / HTTP 404 | Release 资产名不匹配 | 核实 Release 中存在对应资产 |
| `curl: (60)` TLS 错误 | CA 证书缺失 | 安装 `ca-certificates`；禁止禁用证书校验 |
| 端口被占用 | `ss -ltnp \| grep ':<PORT> '` | 更换端口或交由用户处理，禁止 `kill` |
| 服务启动后立即退出 | `journalctl -u rustracker -n 100 --no-pager` | 排查端口冲突、权限与配置字段 |
| `Illegal instruction` | CPU 不支持 `x86-64-v2` | 改用「源码构建」章节 |
| `/healthz` 不可达 | 监听地址 / 防火墙 | 核对 `ss -ltnp` 与防火墙规则 |
| `/` 返回 `404` | 安装了 `nodashboard` 产物 | 替换为 `rustracker-linux` |
| `/mcp` 返回 `404` | 未配 Token 或 `RUSTRACKER_NO_MCP=true` | 检查 `/etc/rustracker.env` 后重启服务 |
| `/mcp` 返回 `401` | Bearer Token 不匹配 | 从 `/etc/rustracker.env` 核对，勿猜测 |
| `npm ci` 失败 | Node 版本不符或锁文件变更 | 升级 Node 至 `20.19+` / `22.12+`，勿删锁文件 |
| `cargo build` 失败 | Rust 版本或磁盘空间不足 | 升级 Rust 至 `1.85+`，检查磁盘 |

日志查看：

```bash
sudo journalctl -u rustracker -n 100 --no-pager
sudo journalctl -u rustracker -f
```

---

## 文件布局与运维命令

| 路径 | 用途 |
|---|---|
| `/opt/rustracker/rustracker` | 主二进制 |
| `/etc/rustracker.env` | 环境配置（含 Admin Token，权限 `0600`） |
| `/etc/systemd/system/rustracker.service` | systemd unit |
| `/etc/rustracker/blacklist.txt` | 种子黑名单 |
| `/etc/rustracker/blacklist.audit.jsonl` | 黑名单审计日志（首次写入时创建） |
| `/var/lib/rustracker/trends.jsonl` | 趋势持久化数据 |
| `/etc/sysctl.d/99-rustracker.conf` | 内核网络参数 |
| `/etc/security/limits.d/rustracker.conf` | 文件描述符限制 |

```bash
sudo systemctl status rustracker --no-pager
sudo systemctl restart rustracker
sudo systemctl stop rustracker
sudo journalctl -u rustracker -f
```

---

## 卸载

卸载为破坏性操作，须事先获得用户明确确认。`install-linux.sh uninstall` 为交互式流程（逐项确认是否删除程序目录、配置与黑名单），Agent 不得代为应答。

建议交由用户手动执行（路径替换为实际使用的安装脚本位置）：

```bash
sudo sh /tmp/rustracker-agent-install/install-linux.sh uninstall
```

若用户明确要求 Agent 执行，须逐项确认后再传递对应响应。完成后检查残留状态：

```bash
systemctl status rustracker --no-pager || true
test -f /etc/systemd/system/rustracker.service && echo "service-file-remains"
```
