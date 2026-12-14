# 在新机器上重装

目标：在一台新的自托管机器上，把 NAStool 2.9.1 + 本仓库的修复跑起来。

## 前置

- Docker + Docker Compose。
- 准备好目录：配置目录（持久化，含凭据，不要提交）、媒体目录、下载目录。
- 自己的 TMDB Key、索引器（Jackett/Prowlarr）、下载器（qBittorrent）、站点账号。

## 步骤

1. 克隆本仓库，复制 `docker-compose.example.yml` 为 `docker-compose.yml`，把所有 `<placeholder>` 换成你的路径和局域网 IP。`IMGPROXY_BASE` 用浏览器能访问的地址。
2. 构建补丁镜像（推荐）：
   `docker build -f Dockerfile.example -t nastool-local-fixes:2.9.1 .`
   或者不用自建镜像：在 compose 里改用 `kylinmountain/nastool:2.9.1` 并取消两行补丁 bind-mount 的注释；注意这种方式下 selenium 升级不在镜像里，需要进容器执行 `pip install "selenium==4.36.0"`，且重建容器后要重做。
3. 启动：`docker compose up -d`。三个容器：nas-tools（3000）、imgproxy（3001）、selenium-chrome（4444 / noVNC 7900）。
4. 打开 `http://<机器IP>:3000`，按 [CONFIG.md](CONFIG.md) 填 TMDB、检索器、下载器、站点。
5. 验证：
   - 首页豆瓣推荐封面能显示（封面 URL 应走 `:3001/?url=` 转发）。
   - TMDB 热门/详情和海报能加载。
   - 聚合搜索能出结果。
   - 站点管理里点「更新Cookie」，能打开登录流程（自己输入账号密码验证码）；这一步在原机器上尚未最终确认成功，失败时先看 selenium-chrome 容器日志和 NAStool 日志。

## 升级注意

- 补丁是针对 2.9.1 两个文件的。换镜像版本前，先用 `patches/*.patch` 对照新版原文件，确认上下文还对得上，再决定是套 patch 还是改 bind-mount 文件。
- `NASTOOL_AUTO_UPDATE=false` 保持关闭，避免自动升级把补丁冲掉。
