# 返利台（Fanlitai）官方免费发布页

> **重要声明（防倒卖）**
> 本工具由作者**完全免费发布**，唯一官方获取渠道为本仓库 [Releases](https://github.com/GGlBond0/fanlitai-release/releases)。
> 如你在闲鱼、淘宝、微信群或任何第三方渠道付费购买（含所谓“内部版/独家包/代装源码”），均属倒卖，**请立即申请退款并举报卖家**。
> 第三方付费渠道购得产生的任何问题，本仓库一律不予解答。

## 为什么做「返利台」？

日常点外卖吃返利，最烦的是四件事：多个返利渠道来回切看不全、好活动一上架就被抢光、满减叠加红包再叠返利靠心算总多花冤枉钱、低价大额返利里混着大量劣质纯外卖黑店。

**返利台（Fanlitai）** 是一个专为**个人单用户自托管**打造的外卖返利聚合与决策工作台——**单 Go 静态二进制 + 内嵌 SQLite WAL + 响应式 Web 界面**，零外部数据库依赖（不用装 MySQL/Redis），常驻内存仅约 **40 MB**，1 核 512 MB 低配 VPS、家用 NAS 或树莓派都能 24 小时稳跑。

> 本仓库仅用于发布构建产物、部署文档与收集 Issues 反馈，不含业务源码。

---

## 核心功能介绍

### 1. 多源聚合大盘与智能监控
- **三源活动同屏比价**：把多个外卖返利渠道的活动统一拉平展示，按实付成本、返利额度与距离排序，一眼找出当下最划算的店。
- **自定义监控规则与防重**：按时段、地址、门槛、返利比例与门店关键词配置监控任务，支持定时与自适应巡检，自带门店级去重冷却，避免消息轰炸。
- **抢单与定时预约**：支持手动直抢、定时狙击与周期预约，底层内置提交防重与异常订单自动对账，降低重复下单与状态错乱风险。

### 2. 双返利配对与新品上架发现
- **跨渠道双返利自动匹配**：自动识别同一家门店在不同返利渠道的叠加机会，帮你算清合并后的真实净付。
- **上架发现与历史轨迹**：持续沉淀周边活跃门店的历史返利记录，快速发现新上架高返门店。
- **五桶食类降噪过滤**：自动识别正餐、饮品、零食、超市便利、医药等品类，一键全局或分模块屏蔽非目标品类，不再被超市/药店刷屏。

### 3. 凑单优选（算清每一分钱）
- **纯被动入数 + 菜单快拉**：支持导入抓包文件（HAR）、实时被动推包及本地只读网关补全菜单与真实打包费。
- **整数分精确凑单引擎**：自动计算「商品价 + 打包费 - 满减 - 店铺券 - 神券 - 返利」全局最优解，同屏给出 **「券后最省」** 与 **「返利后净付最低」** 多套方案对比（常常多凑 1～2 元跨过更高返利门槛，净付反而再省十几块）。
- **灵活控单**：支持锁定必点菜品、选择套餐搭配、勾选自定义返利规则与一键查看差一点凑齐的提示。

### 4. 店铺质量鉴真与 AI 口味推荐
- **多维店铺鉴真（A / B / C / D 四级）**：综合地图/商铺评分、差评率、营业与食安信号，可选接入视觉模型分析门头实景，自动识别高风险纯外卖店——**D 级拦截、C 级降权**，并支持随时人工覆写黑白名单或触发单店重评。
- **个性化 AI 口味推荐**：结合你的历史点单偏好、餐段（早/午/晚/夜宵）与当下在售活动，在通知里直接给出值得吃的精选推荐。

### 5. 双通道通知与远程交互
- **WxPusher + Telegram 双通道**：支持按地址、按事件类型灵活分流推送，配置免打扰时段与每日上限；Telegram 通道支持消息内联按钮直接远程交互。
- **凭据全链路写只写脱敏**：页面保存的推送凭据仅写不回显（接口仅返回脱敏提示与配置状态），大幅降低浏览器侧泄露风险。

### 6. 风控隔离、安全加固与极简运维
- **多层风控保护**：内置多池代理隔离、慢节点驱逐、熔断退避与防重放保护；支持定时热备（`VACUUM INTO` + 流式 gzip，不锁库不卡服务）与异地备份同步。
- **公网自托管安全基线**：强制登录访问码、防爆破限流、反 CSRF 请求头校验、仅信回环反代 `X-Real-IP`、对外健康检查最小载荷、支持 `UMask=0077` 私有数据权限。
- **面向 AI 的 `doctor` 一键自检**：内置只读 `doctor` 子命令，输出结构化 JSON 诊断报告，方便你或你的 AI 助手 3 分钟闭环验收。

---

---

## 首次上手必配清单 & 快速入门

部署启动后，登录网页只需完成 **4 项必配**（约 5 分钟）即可跑通完整闭环，详见完整图文步骤 👉 **[5 分钟快速入门教程（QUICKSTART.md）](./QUICKSTART.md)**：

| 类别 | 配置项 | 位置 / 方式 | 说明 |
|---|---|---|---|
| **必配 1** | 个人访问码 | `FANLITAI_INIT_CODE` 或 `fanlitai auth set` | 首次启动前设置高强度访问码（用完删除明文环境变量） |
| **必配 2** | 收货定位地址 | 网页 → 设置 → 地址管理 | 至少配 1 个常用坐标，用于拉取周边活动与计算距离 |
| **必配 3** | 返利渠道账号 | 网页 → 设置 → 账号管理 | 填入至少 1 个渠道凭据（配多渠道自动解锁双返利配对） |
| **必配 4** | 推送通知通道 | 网页 → 设置 → 推送配置 | WxPusher（写只写脱敏）或 Telegram Bot 二选一/双开 |
| **选配** | 代理池 / 凑单 / 质量鉴真 / AI 推荐 / 食类过滤 | 网页 → 对应设置分区 | 按需开启，不配不影响大盘与基础监控 |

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
