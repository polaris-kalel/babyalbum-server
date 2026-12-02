# BabyAlbum 服务端部署指南

简体中文 | [English](README.en.md)

BabyAlbum 是一个自托管的宝宝成长记录服务：照片与视频上传、相册整理、缩略图生成、家庭成员共享，并提供内置的浏览器管理后台。服务端以 Docker 镜像形式分发，数据全部保存在你自己指定的目录里，不上传第三方云。

---

## 镜像信息

| 项目 | 值 |
|------|-----|
| 镜像 | `ghcr.io/polaris-kalel/babyalbum-server` |
| 标签 | `latest`（最新稳定版）、`1.0.0`（固定版本） |
| 架构 | `linux/amd64`、`linux/arm64` |
| 可见性 | 公开，可直接拉取，无需登录 |
| 内置组件 | Go 服务端二进制、FFmpeg、libheif、时区数据（默认 `Asia/Shanghai`） |

镜像内只包含编译好的二进制和运行时依赖，不包含源代码。

---

## 环境要求

- Docker 20.10 以上（或任意自带 Docker 的 NAS 系统）
- 建议使用 Docker Compose v2（`docker compose` 命令）
- 一个可持久化的目录，用于存放数据库、照片和日志
- 服务端口固定为 `8080`（可在宿主机映射成其他端口）

支持的平台：群晖 DSM、威联通 Container Station、Unraid、TrueNAS，以及普通 Linux / macOS。

---

## 快速开始

```bash
mkdir -p babyalbum/data
cd babyalbum

docker run -d \
  --name babyalbum-server \
  --restart unless-stopped \
  -p 8080:8080 \
  -v "$(pwd)/data:/app/data" \
  ghcr.io/polaris-kalel/babyalbum-server:latest
```

容器启动后，用浏览器打开管理后台：`http://<主机IP>:8080/admin/`

---

## 使用 Docker Compose（推荐）

在存放数据的目录下创建 `docker-compose.yml`：

```yaml
services:
  babyalbum:
    image: ghcr.io/polaris-kalel/babyalbum-server:latest
    container_name: babyalbum-server
    ports:
      - "8080:8080"
    volumes:
      - ./data:/app/data
    restart: unless-stopped
```

启动：

```bash
mkdir -p data
docker compose up -d
docker compose logs -f
```

`./data` 会挂载到容器内的 `/app/data`，数据库、上传的照片视频、日志都在这里，删除或重建容器不会影响数据。

时区默认是东八区。如需其他时区，在 compose 里加环境变量 `TZ: Asia/Tokyo` 之类的值即可。

---

## 首次初始化

### 管理后台

浏览器打开 `http://<主机IP>:8080/admin/`：

- 首次访问会显示注册页，创建**系统中唯一的管理员账号**（与 App 用户相互独立）
- 注册完成后只能登录，无法再注册第二个管理员
- 登录后可管理用户、宝宝、家庭成员、相册内容与系统状态

### App 端

在手机 App 的「服务器地址」里填入：

```
http://<主机IP>:8080
```

App 采用**邀请制**，用户不能自行注册。首次使用时，建议先在管理后台「宝宝管理」添加宝宝，再到「用户管理」创建 App 账号（新用户会自动以「家人」身份加入全部宝宝），然后用该账号登录 App；管理后台也可以重置用户密码。

其他家庭成员由已有成员在 App 内生成邀请后加入。

### 配置文件

首次启动会在数据目录自动生成 `data/config.json`（权限 `0600`），里面是随机密钥：

```json
{
  "jwt_secret": "<自动生成的 64 位十六进制随机串>"
}
```

密钥由 `crypto/rand` 生成，32 字节（256 位），用于 HS256 签名。生成后会持久化保存，重启容器不会变化，正常情况下**不需要手动设置**。

如需轮换密钥，把 `jwt_secret` 替换为新的随机值（如 `openssl rand -hex 32`）后重启容器。轮换后之前签发的登录 token 全部失效，用户需要重新登录。

除 `jwt_secret` 外，端口、数据目录、数据库路径等均为固定值，不需要也不能通过环境变量修改。

---

## 数据目录

容器内固定使用 `/app/data`：

| 路径 | 内容 |
|------|------|
| `data/babyalbum.db` | SQLite 数据库（用户、宝宝、相册、媒体元数据） |
| `data/uploads/` | 上传的原图、视频与缩略图 |
| `data/logs/` | 运行日志 |
| `data/config.json` | JWT 密钥配置 |
| `data/auth/` | 授权相关缓存 |

---

## 升级与回滚

升级：

```bash
docker compose pull
docker compose up -d
```

数据卷不受影响，容器会用新镜像重建。

固定版本部署（推荐长期使用固定版本）：

```yaml
image: ghcr.io/polaris-kalel/babyalbum-server:1.0.0
```

回滚只需把标签改回旧版本号，再执行 `docker compose pull && docker compose up -d`。

---

## 备份与恢复

所有数据都在 `data/` 目录：

```bash
# 备份（建议先停止容器，保证数据库写入一致）
docker compose stop
tar czf babyalbum-backup-$(date +%Y%m%d).tar.gz data/
docker compose start
```

恢复时停止容器，把备份里的 `data/` 覆盖回原位置，再启动即可。

NAS 用户也可以直接对共享文件夹开启快照或定期同步。

---

## 常见问题

**拉取镜像失败，提示 `no matching manifest`**

确认 Docker 版本不低于 20.10，并检查宿主机架构。镜像同时支持 `linux/amd64` 与 `linux/arm64`。

**容器起来了但浏览器打不开**

- 确认端口映射是 `8080:8080`
- 检查宿主机防火墙 / NAS 防火墙是否放行 8080
- `docker logs babyalbum-server` 查看启动日志

**视频或 HEIC 照片没有缩略图**

镜像已内置 FFmpeg 与 libheif，无需额外安装。若仍失败，查看 `data/logs/` 中的报错。

**忘记管理后台密码**

管理后台账号与 App 用户是两套体系。可在停止容器并备份数据后，用 sqlite3（需宿主机已安装）删除管理员记录，重启后会重新出现注册页：

```bash
docker compose stop
sqlite3 data/babyalbum.db "DELETE FROM admin_accounts;"
docker compose start
```

此操作只影响管理后台账号，不影响 App 用户和照片数据。

**如何只允许局域网访问**

不要把 8080 端口直接映射到公网。需要外网访问时，建议在前面加一层反向代理（Nginx / Caddy / Traefik）并启用 HTTPS，只暴露代理端口。

---

## 安全建议

1. JWT 密钥会在首次启动时自动随机生成；如需轮换，替换 `jwt_secret` 后重启（已登录用户需重新登录）
2. 不要把服务直接暴露到公网；必要时通过反向代理 + HTTPS
3. 限制数据目录的访问权限，照片属于隐私数据
4. 定期备份 `data/`，并保留至少一个异机副本

---

## 相关链接

- 管理后台：`http://<主机IP>:8080/admin/`

## app下载
<img width="840" height="840" alt="image" src="https://github.com/user-attachments/assets/9f01fa93-6783-489c-9eb6-c0959c0958a6" />

