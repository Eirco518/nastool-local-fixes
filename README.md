# nastool-local-fixes（NAStool 本地修复补丁）

把 NAStool 2.9.1 在自托管环境里实际修好的几个问题整理成可复用的补丁包：豆瓣封面防盗链、容器内没有 Chrome 时的「更新Cookie」、以及配套的部署与配置清单。方便以后在别的机器上重装，也方便其他 AI 助手照着做。

**English summary:** A patch pack for self-hosted NAStool 2.9.1, containing the fixes that were actually applied and verified on a home server: Douban poster anti-hotlinking via a tiny image proxy, the "update cookie" browser flow when the NAStool container has no Chrome (via a remote Selenium Chrome), plus a desensitized docker-compose example, configuration checklist, and reinstall guide. This repository contains only the modified files and diffs — not the full NAStool codebase, and no credentials, cookies, API keys, or personal configuration.

> ⚠️ 本仓库不包含任何账号、Cookie、API Key 或个人配置。站点 Cookie、TMDB Key、索引器 Key 等请用你自己的，在 NAStool 界面里填写，不要提交到任何仓库。

## 修了什么

### 1. 豆瓣封面不显示（防盗链 418）

豆瓣图片 `img*.doubanio.com` 不带豆瓣 Referer 时返回 418，带 `Referer: https://movie.douban.com/` 时返回 200。NAStool 首页/详情的豆瓣封面因此空白。

修法：起一个极小的 nginx 图片转发（`imgproxy/`，端口 3001），给请求补上豆瓣 Referer；`patches/douban.py` 把列表和详情两处封面 URL 都改成经转发地址加载。转发地址可用环境变量 `IMGPROXY_BASE` 配置（默认 `http://127.0.0.1:3001/?url=`），注意封面 URL 是浏览器直接加载的，所以这个地址必须是你的浏览器能访问到的地址（局域网 IP 或域名），不能只在容器内部可达。

安全说明：本仓库的 imgproxy 配置只允许转发 `*.doubanio.com` 的图片，避免变成开放代理。不要把未加限制的版本暴露到公网。

### 2. 「更新Cookie」一直转圈（容器里没有 Chrome）

NAStool 用浏览器仿真登录来自动获取站点 Cookie，但 2.9.1 镜像容器里没有可用的 Chrome，点「更新Cookie」会一直转圈/失败。

修法：`patches/chrome_helper.py` 改为连接一个独立的 Selenium standalone Chrome 容器（Remote WebDriver，地址用环境变量 `SELENIUM_REMOTE_URL` 配置，默认 `http://127.0.0.1:4444/wd/hub`），使用标准 Selenium `ChromeOptions`（不用 undetected-chromedriver 的选项）、`page_load_strategy='eager'`、页面加载超时 120 秒。同时容器内 selenium 需要升级到 4.36.0（镜像自带的 4.4.3 连不上新版远程 Chrome），见 `Dockerfile.example` 把升级和补丁一起烘进镜像，避免重建容器后丢失。

状态说明（实话实说）：补丁已验证能打开站点登录页；完整的「更新Cookie」端到端成功在原机器上尚未最终确认（当时暂停了）。你使用时请自己在 NAStool 界面输入站点账号密码和验证码，不要把 Cookie 提取出来传递。

### 3. 配置层面的经验（见 docs/CONFIG.md）

- TMDB API 域名用 `api.themoviedb.org`（在原网络下约 1 秒，`api.tmdb.org` 约 6 秒）；内置图片代理域名已失效，不要开。
- 2.9.1 原版保留 Jackett / Prowlarr 检索器（某些 fork 砍掉了 Jackett）；下载器接本地 qBittorrent。
- 容器用 host 网络时，补丁文件 bind-mount 只读覆盖镜像内对应文件，升级镜像后要重新核对补丁是否还适用。

## 怎么用

两种方式二选一，细节见 [docs/REINSTALL.md](docs/REINSTALL.md)：

1. **bind-mount（原机器的做法）**：把 `patches/douban.py`、`patches/chrome_helper.py` 只读挂载覆盖镜像内 `/nas-tools/app/media/douban.py`、`/nas-tools/app/helper/chrome_helper.py`，另起 imgproxy 和 selenium-chrome 两个容器。注意 selenium 升级如果只在运行中的容器里 pip 安装，重建容器会丢失。
2. **自建镜像（推荐）**：用 `Dockerfile.example` 基于 `kylinmountain/nastool:2.9.1` 烘入补丁和 selenium 4.36.0，再用 `docker-compose.example.yml` 启动。

`patches/*.patch` 是相对 2.9.1 原文件的 diff，方便审查改了什么、或手动套用到其他版本。

## 出处与许可证

NAStool 原项目作者 jxxghp，本仓库的补丁文件是其修改版，按原项目许可证 **AGPL-3.0** 发布（见 [LICENSE](LICENSE)）。使用的镜像与组件见 [docs/ATTRIBUTION.md](docs/ATTRIBUTION.md)。给 AI 助手的操作须知见 [AGENTS.md](AGENTS.md)。
