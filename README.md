# 返利台（Fanlitai）官方免费发布页

> **重要声明（防倒卖）**
> 本工具由作者**完全免费发布**，唯一官方获取渠道为本仓库 [Releases](https://github.com/GGlBond0/fanlitai-release/releases)。
> 如你在闲鱼、淘宝、微信群或任何第三方渠道付费购买（含所谓“内部版/独家包/代装源码”），均属倒卖，**请立即申请退款并举报卖家**。
> 第三方付费渠道购得产生的任何问题，本仓库一律不予解答。

## 项目简介

单 Go 静态二进制自托管工作台（内置 SQLite WAL 与 React 前端，零外部数据库依赖，低内存常驻）：
- 多源聚合比价、双返利配对与风控健康看板
- 凑单优选与店铺质量鉴真
- 推送双通道（写只写脱敏）与交互通知
- 完整登录防爆破、反 CSRF 校验与面向 AI 部署的只读 `doctor` 自检

> 本仓库仅用于发布构建产物、部署文档与收集 Issues 反馈，不含业务源码。

---

## 一、给 AI 助手的一键部署契约（推荐，3 分钟全自动）

如果你使用 Claude Code / Cursor / Codex / Antigravity 等 AI 助手帮你部署到 Linux 服务器，**直接把下面这段指令和本仓库链接发给你的 AI**：

```text
请帮我在目标 Linux 服务器部署 https://github.com/GGlBond0/fanlitai-release 最新 Release：
1. 根据服务器架构（uname -m）从 Releases 下载对应二进制与 SHA256SUMS，必须校验 sha256sum 一致后再安装到 /opt/fanlitai/fanlitai（chmod 0755）。
2. 创建专用非特权系统用户 fanlitai；数据目录 /opt/fanlitai/data 权限设为 0700（属主 fanlitai:fanlitai）。
3. 参照 deploy/fanlitai.service.example 与 deploy/.env.example 配置 systemd 服务（必须保留 UMask=0077、仅监听 127.0.0.1:18080）。
4. 首次初始化访问码：通过环境变量 FANLITAI_INIT_CODE（至少 12 位随机高强度口令，不要写死弱密码）或交互执行 ./fanlitai auth set 初始化，初始化后删除明文环境变量。
5. 如需公网访问，参照 deploy/nginx.conf.example 配置 Nginx（必须设置 X-Real-IP $remote_addr、/api/auth/login 限流、/api/events 关闭 proxy_buffering、上传限制 35m）。
6. 启动服务后执行 `/opt/fanlitai/fanlitai doctor -json -db /opt/fanlitai/data/fanlitai.db -url http://127.0.0.1:18080`，确认无 FAIL 项且退出码为 0 后再向我汇报访问地址。
```

### 给 AI 的机器可读关键约束

| 项目 | 规范值 | 说明 |
|---|---|---|
| 默认监听 | `127.0.0.1:18080`（`FANLITAI_ADDR`） | 禁止直接裸露到 `0.0.0.0` 公网，请经 Nginx/Caddy 反代并启用 HTTPS |
| 数据库路径 | `./data/fanlitai.db`（`FANLITAI_DB`） | 单文件 SQLite WAL；目录必须 `0700`，库文件 `0600` |
| 首次访问码 | `FANLITAI_INIT_CODE` 或 `auth set` | 空库首次 `serve` 自动写入哈希并忽略后续明文；不回显明文 |
| 反代必填头 | `X-Real-IP $remote_addr` | 服务端仅在 loopback 连接时采信 `X-Real-IP`，永久忽略 `X-Forwarded-For` |
| 自检命令 | `fanlitai doctor -json` | 只读检查目录权限、数据库、访问码、服务健康与安全建议（退出码 0=通过，1=存在失败项） |
| 备份命令 | `fanlitai backup /path/bak.db.gz` | 低内存热备（`VACUUM INTO` + 流式 gzip），无需停机 |

---

## 二、手动 3 分钟快速部署

### 方式 A：Linux 单二进制（systemd，推荐低配 VPS）

```bash
# 1. 从 Releases 下载对应架构二进制与 SHA256SUMS 并校验
sha256sum -c SHA256SUMS --ignore-missing

# 2. 创建用户与目录
sudo useradd -r -s /usr/sbin/nologin fanlitai || true
sudo mkdir -p /opt/fanlitai/data /etc/fanlitai
sudo install -o fanlitai -g fanlitai -m 0755 ./fanlitai /opt/fanlitai/fanlitai
sudo chown -R fanlitai:fanlitai /opt/fanlitai
sudo chmod 700 /opt/fanlitai/data

# 3. 首次设置访问码
sudo -u fanlitai /opt/fanlitai/fanlitai auth set -db /opt/fanlitai/data/fanlitai.db

# 4. 安装 systemd 服务（参考 deploy/fanlitai.service.example）并启动
sudo systemctl daemon-reload
sudo systemctl enable --now fanlitai

# 5. 一键自检
sudo -u fanlitai /opt/fanlitai/fanlitai doctor -db /opt/fanlitai/data/fanlitai.db -url http://127.0.0.1:18080
```

### 方式 B：Docker Compose

参考仓库内 [docker-compose.yml](./docker-compose.yml) 与 [deploy/nginx.conf.example](./deploy/nginx.conf.example)。

---

## 三、问题反馈与举报倒卖

- **遇到 Bug / 功能建议**：请先运行 `fanlitai doctor -json`（确保不含个人凭据）后在 [Issues](https://github.com/GGlBond0/fanlitai-release/issues) 提交。
- **发现闲鱼/淘宝/微信群倒卖**：欢迎使用「举报倒卖」Issue 模板贴出截图曝光，帮助更多用户避坑。
