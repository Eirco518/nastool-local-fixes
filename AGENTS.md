# AGENTS.md — 给 AI 助手的操作须知

你在维护一套自托管 NAStool 2.9.1 + 本地修复补丁。先读 README.md、docs/CONFIG.md、docs/REINSTALL.md、docs/ATTRIBUTION.md。

## 红线

- 不碰凭据：不索取、不记录、不传输、不提交用户的密码、Cookie、API Key、索引器 Key。配置目录（含凭据）永远不进仓库。需要登录的步骤由用户自己在界面完成；不要提取或传递站点 Cookie，它等同登录凭证。
- 不编造状态：豆瓣封面转发已实测返回图片；「更新Cookie」补丁已验证能打开登录页，端到端成功未最终确认，不要宣称已完全修好。
- imgproxy 必须保持只转发 `*.doubanio.com`，不要改成开放代理，不要建议暴露公网。Selenium noVNC 只放局域网。
- 网关稳定性优先：部署机兼任网关时，重活串行、容器限额；负载异常先停新任务保网络。

## 改补丁时

- 补丁基线是 `kylinmountain/nastool:2.9.1` 的 `app/media/douban.py` 与 `app/helper/chrome_helper.py`。改完同步更新 `patches/*.patch`（相对原文件的 diff），并做 `python3 -m py_compile` 语法检查。
- 地址一律走环境变量（`IMGPROXY_BASE`、`SELENIUM_REMOTE_URL`），不要把局域网 IP、个人路径写死进补丁或示例。
- selenium 客户端保持 4.36.0 并烘进镜像（Dockerfile.example），不要只在运行容器里 pip 安装。
- 换 NAStool 版本前先对照 patch 上下文，不要直接覆盖新版文件。

## 报告口径

- 结果先行、证据随后；没验证的就说没验证。
- 发布到 GitHub 前扫一遍：无凭据、无 Cookie、无个人 IP/路径、描述中英文都有、许可证 AGPL-3.0。
