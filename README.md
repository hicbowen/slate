# Slate

Slate（墨笺）是一个面向 400 × 300 黑白和四色墨水屏的开源相框、信息看板和语音玩具。

照片、实时资讯和自定义仪表板推送到墨水屏，按键翻页，翻到时自动朗读。仓库包含设备固件、Go 后端和 Web 管理端，可以完全自托管。

![Slate 软件管理、设备同步和墨水屏内容形态总览](readme-hero.png)

## 功能

内容按「内容组」组织。一组里可以混放静态图片和动态内容，设备上按键翻页轮播。

### 静态图片

在浏览器里裁剪并预览 Note4 黑白、Note4 16 灰或 Note4C 黑白红黄效果。保存时生成三种帧。Note4 的上屏方式按图片设置，16 灰适合照片，需要完整刷新。黑白模式可选以下抖动算法：

| 算法 | 适合 |
| --- | --- |
| `floyd` | 照片（推荐） |
| `atkinson` | 高对比 |
| `sierra` | 柔和 |
| `bayer4` / `bayer8` | 粗 / 细网点 |
| `threshold` | 线稿 |

### 动态内容

后端拉取数据渲染成帧，到点自动刷新。

| 类型 | 说明 | 可配置项 |
| --- | --- | --- |
| 日历 | 农历、公历、节日，分日历和月历 | — |
| 倒数日 / 正数日 | 显示剩余天数或从起始日期算起的第几天 | 目标或事件、日期、版式、里程碑 |
| 家庭留言板 | 大字便签，过期后切换为备用文案 | 正文、落款、可选的过期时间和备用文案 |
| 天气 | 和风天气实况与预报 | 城市 |
| 历史上的今天 | 每日历史事件 | 数据源：Wikipedia 或百度百科 |
| 气象预警 | 官方气象预警 | 省份或全国 |
| 地震速报 | 全国最新地震 | — |
| 热榜 | 86 个榜单源，分 5 类 | 榜单源 |
| 信息仪表板 | 外部程序推送数据，按模板渲染 | 模板或自定义布局 |
| 字体测试 | 26 种点阵字体上屏预览 | 字体、反色 |

倒数日和正数日随当地日期刷新。家庭留言板在保存或到期时更新，字体测试为静态画面。其他动态类型按各自的刷新策略更新。

### 音频

图片和大部分动态内容可以挂一段音频，翻到该帧时播放。

- **上传**：wav、mp3、aac、m4a、ogg、opus、flac、wma，超过 60 秒的部分截掉。
- **TTS**：给图片填写朗读文案，用 OpenAI 兼容接口合成。
- **自动朗读**：日历、天气、历史上的今天、气象预警、地震速报的朗读文案随数据自动生成。

### 信息仪表板

用 JSON 描述区块布局：文本、指标、进度条、趋势线、矩形、直线。

外部程序向 `POST /api/contents/{id}/data` 推送数据即可上屏，适合 CI 状态、家庭传感器、AI 用量等。内置「AI 限额监控」和「AI 使用统计」模板，自定义区块可设置 Note4C 的四色样式。

### 语音对话

固件集成小智（xiaozhi）协议。在卡片页或卡片目录双击确认键进入小智，短按确认开始聊天，双击返回。

小智支持语音选卡和写留言。说「打开正数日」，播报后自动打开。说「写一条留言，然后打开留言板」，新画面同步后就会显示。两个工具都在当前内容组内操作，同名卡片需要指定位置。Web 内容组里的家庭留言板也有「写留言」快捷入口。

### 设备

- **配网**：首次开机开启热点和配网页，填写 Wi-Fi 与服务端地址。
- **Wi-Fi 管理**：设备设置支持关闭 Wi-Fi 后离线看缓存，也可开启配网热点，管理最多 5 组网络。
- **绑定**：屏幕显示 6 位配对码，在 Web 端输入即可绑定。
- **同步**：图片和音频按 sha256 增量同步，缓存在本地。
- **省电**：闲置自动深睡；动态帧按服务端给的刷新时间定时唤醒。
- **插电轮播**：在内容组中设置 15、30 或 60 分钟间隔。设备使用已下载的内容静音轮播，拔线后停止自动翻页。

## 仓库结构

| 目录 | 内容 |
| --- | --- |
| [`backend/`](backend/README.md) | Go 服务：Web API、设备协议、动态内容渲染、音频转码与 TTS，同时托管前端 |
| [`frontend/`](frontend/README.md) | React 19 + Vite + Tailwind v4 的 Web 管理端 |
| [`firmware/`](firmware/README.md) | ESP-IDF 5.5 固件，目标板 ZecTrix Note4 和 Note4C（ESP32-S3 + 4.2" EPD） |
| `scripts/` | 提交前检查 `check.sh`（CI 也跑它）和字体生成脚本 |

根目录的 `Dockerfile` 构建包含前后端的单一镜像，`compose.yml` 是自托管样例。

---

## 部署

Note4C 需要包含四色支持的服务端。正式版发布前，使用本仓库的 `compose.yml`，执行 `docker build -t slate:note4c-v2 .`，并在同目录的 `.env` 中加入 `SLATE_IMAGE=slate:note4c-v2`。

正式版发布后，从本仓库的 Release 下载 `compose.yml`，生成密钥并启动：

```bash
curl -fLO https://github.com/hicbowen/slate/releases/latest/download/compose.yml
cat > .env <<EOF
POSTGRES_PASSWORD=$(openssl rand -hex 32)
JWT_SECRET=$(openssl rand -hex 64)
EOF
mkdir -p slate postgres
sudo chown -R 1000:1000 slate   # 容器以 uid 1000 运行
docker compose up -d
```

打开 `http://<主机>:9494/register` 注册第一个账号。

天气、AI、TTS 等可选配置加到 `.env`，变量见 [backend/README.md](backend/README.md#配置)。

**升级**：`docker compose pull && docker compose up -d`，启动时自动迁移数据库。

### 离线部署

在能访问镜像仓库的电脑上运行（以下以固定提交和 AMD64 服务器为例）：

```bash
scripts/slate-offline-package.sh ghcr.io/hicbowen/slate:83f225c slate-linux-amd64.tar.gz linux/amd64
```

把压缩包传到服务器，在独立目录解包并核对校验值。包内含 Slate、PostgreSQL、Compose 样例和 Slate 镜像标签。

```bash
tar -xzf slate-linux-amd64.tar.gz
sha256sum -c SHA256SUMS
docker load -i images.tar
```

把 `slate-image.env` 中的 `SLATE_IMAGE` 填进部署目录的 `.env`，按上文准备目录和密钥后，在部署目录运行 `docker compose up -d --pull never`。

### 备份和恢复

以下命令在标准 Compose 部署目录运行，脚本可从仓库复制到服务器。

- 备份用 `slate-compose-data.sh backup /绝对路径/备份目录`。脚本短暂停止 Slate，配套保存 PostgreSQL 和图片、音频文件，再恢复原先运行的 Slate。把部署的 `.env` 单独安全保存，恢复时需要其中的配置及 JWT 密钥。
- 恢复需要新部署目录。准备匹配版本的镜像、Compose、`.env` 和数据目录，先运行 `docker compose up -d --wait --pull never postgres`。确认目标库为空，再运行 `slate-compose-data.sh restore /绝对路径/备份目录`，最后启动 Slate。

**镜像 tag**：

| tag | 含义 |
| --- | --- |
| `latest`、`vX.Y.Z`、`vX.Y` | 稳定版 |
| `master` | 主干最新构建 |
| 7 位 commit SHA | 固定到某次提交 |

### 从 v0.1.x 升级

v0.1.x 用 MySQL，当前版本用 PostgreSQL，数据用一次性的 `slate import` 搬过去。

账号、设备（含配对关系）、内容组、内容、图片和音频会迁移。旧 fork 的 `.bwry`、`.gray` 帧、`.source.png` 可编辑源图、图片优化风格和有效的 Note4 显示模式也会导入。仅有黑白帧的图片继续以黑白显示。设备需要刷入匹配型号的 v2 固件。

在原来的部署目录里执行：

```bash
docker compose down
cp -a slate slate.bak && cp -a mysql mysql.bak            # 先备份
mv compose.yml compose.v0.1.yml
curl -fLO https://github.com/hicbowen/slate/releases/latest/download/compose.yml
echo "POSTGRES_PASSWORD=$(openssl rand -hex 32)" >> .env  # .env 里原有的 JWT_SECRET 继续用
mkdir -p postgres

docker compose -f compose.v0.1.yml up -d mysql            # 只启动旧 MySQL 作为数据源
docker compose up -d postgres
docker compose run --rm slate import "mysql://slate:<MYSQL_PASSWORD>@mysql:3306/slate"
docker compose -f compose.v0.1.yml rm -sf mysql
docker compose up -d
```

导入要求目标库里还没有账号。所有数据在一个事务里写入，失败不会留下半份数据。

确认无误后，可以删掉 `compose.v0.1.yml`、`./mysql`、备份，以及 `./slate/blobs` 下除 `sha256/` 之外的旧文件。

---

## 本地开发

需要：

- Go，版本见 `backend/go.mod`
- Bun，版本见 `frontend/package.json`
- PostgreSQL 18 和 ffmpeg
- 构建固件另需 ESP-IDF 5.5

```bash
docker run -d --name slate-postgres -p 5432:5432 \
  -e POSTGRES_DB=slate -e POSTGRES_USER=slate -e POSTGRES_PASSWORD=slate \
  postgres:18-alpine

cp backend/.env.example backend/.env
(cd backend && go run ./cmd/slate)           # http://localhost:9494
(cd frontend && bun install && bun run dev)  # http://localhost:5173，/api 代理到 9494
```

打开 `http://localhost:5173/register` 注册账号。提交前运行 `scripts/check.sh`。

固件的构建和烧录见 [firmware/README.md](firmware/README.md)。

## 贡献与发布

开发约定、提交前检查和发版流程见 [CONTRIBUTING.md](CONTRIBUTING.md)。
