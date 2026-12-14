# 配置清单（不含任何凭据）

在 NAStool 界面里按下面填，凭据全部用你自己的，不要写进仓库或发给别人。

## TMDB

- API Key / Read Token：自己申请后在设置里填。
- API 域名：`api.themoviedb.org`（原网络下约 1 秒响应；`api.tmdb.org` 约 6 秒）。
- 内置图片代理：**关**。它用的代理域名已经失效，开了反而让 TMDB 图片加载失败。

## 豆瓣封面

- 依赖本仓库的 imgproxy + `patches/douban.py`，见 README。
- `IMGPROXY_BASE` 必须是浏览器能打开的地址（局域网 IP 或域名 + `:3001/?url=`）。

## 检索器

- NAStool 2.9.1 原版保留 Jackett / Prowlarr 检索器，某些 fork 砍掉了 Jackett，选镜像时注意。
- Jackett：填你本地 Jackett 的地址和 API Key（在 Jackett 界面里看）。
- Prowlarr：把 Jackett 的索引器同步到 Prowlarr 后，NAStool 检索器选 Prowlarr 通常更快；直接用 Jackett 聚合搜索在原机器上偏慢。
- 媒体库根目录指向你的媒体目录（compose 里挂载到 `/media` 的那个）。

## 下载器

- 接本地 qBittorrent（NAStool 支持 qBittorrent / Transmission / aria2，不支持 rTorrent）。
- 保存目录与 compose 挂载的 `/downloads`、媒体目录保持一致，避免整理时跨盘复制。

## 站点与 Cookie

- 站点定义里已有常见 PT 站，添加站点只需要登录 Cookie。
- 优先用 NAStool 自带的「更新Cookie」：在界面里输入你自己的站点账号、密码、验证码，它自动登录获取。本仓库的 chrome_helper 补丁就是修这个流程的。
- 不要把 Cookie 提取出来复制传递；Cookie 等同登录凭证。
- RSS 地址在站点管理里按站点规则填。

## 安全提醒

- NAStool、Prowlarr、qBittorrent 等如果还是默认/无登录密码，只放在局域网，并尽快改密码。
- imgproxy 只转发豆瓣图片域名，不要暴露公网。
- Selenium Chrome 的 noVNC（7900）能直接操作浏览器，只放局域网。
