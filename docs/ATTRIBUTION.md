# 出处与借鉴（Attribution）

本仓库是组装式修复：原创部分是问题定位、补丁改动、imgproxy 配置和部署/配置文档；NAStool 本体和各组件来自下列项目。第三方完整代码不在本仓库分发，只有两个被修改文件的补丁版，许可证见根目录 LICENSE（AGPL-3.0，与上游一致）。使用前请自行核对上游最新许可证与条款。

| 项目 | 作者/组织 | 用途 | 本仓库的改造 |
|---|---|---|---|
| [NAStool](https://github.com/carolcoral/jxxghp-nas-tools)（原项目 jxxghp/nas-tools 的存档） | jxxghp | 媒体库整理、检索、订阅、站点管理本体 | 修改 `app/media/douban.py`（封面走图片转发）、`app/helper/chrome_helper.py`（改用远程 Selenium Chrome） |
| kylinmountain/nastool:2.9.1（Docker 镜像） | kylinmountain | NAStool 2.9.1 运行镜像，保留 Jackett/Prowlarr 检索器 | 作为补丁基线；`Dockerfile.example` 在其上烘入补丁与 selenium 升级 |
| [Selenium](https://www.selenium.dev/) / selenium/standalone-chrome | Selenium 项目 | 远程 Chrome + WebDriver，跑「更新Cookie」仿真登录 | 升级客户端 selenium 到 4.36.0；eager 加载策略、120 秒超时 |
| [nginx](https://nginx.org/)（nginx:alpine） | nginx | 豆瓣图片转发，补 Referer 过防盗链 | 只允许 `*.doubanio.com` 的限制配置 |
| Jackett / Prowlarr | 各自开源项目 | 索引器聚合检索（NAStool 检索器后端） | 无代码改造，仅配置经验（见 CONFIG.md） |
| qBittorrent | qBittorrent 项目 | NAStool 下载器 | 无代码改造，仅配置经验 |
| TMDB / 豆瓣 | The Movie Database / 豆瓣 | 影视元数据与封面数据源 | 无代码改造；TMDB 域名与图片代理开关经验（见 CONFIG.md） |

说明：某些 NAStool fork 砍掉了 Jackett 检索器，本仓库基线是保留 Jackett 的 2.9.1 原版镜像。MoviePilot 等同类项目在原机器上评估后未采用，不在本仓库范围内。
