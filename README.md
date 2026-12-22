# 666gogogo（666 爬虫）— Windows 多平台本地资料采集与整理工具

> **官方下载与校验页**：[https://www.666gogogo.com/crawler/](https://www.666gogogo.com/crawler/) ｜ [English Page](https://www.666gogogo.com/en/crawler/)  
> **授权说明**：**闭源免费 · 仅限个人非商用 · 禁止修改、二次分发、商业用途或反编译** · © 2026 BLACKPHANTOM LLC

一款运行在你自己电脑上的 Windows 桌面工具，覆盖 11 个主流中文与海外内容平台，用于**个人学习研究、热点观察、创作者内容整理与资料备份**。采集、下载、去重、导出 Excel/CSV 全部在本地免费运行。

---

## 🛡️ 安全、隐私与信任说明（必看）

因为本软件为**闭源免费软件**（保护核心逻辑与反滥用），任何人在安装前都应该先核实安全性。我们把能验证的全部放在明处：

1. **所有登录态与抓到的数据只存你本机**：扫码登录后的 Cookie、抓取记录、下载的视频与导出的表格**全部只保存在你自己的电脑硬盘**（超过 7 天自动清理），不上传到我们的服务器。
2. **唯一会联网到我们服务器的场景**：仅在**身份校验**及你主动点击「AI 整理 / 改写」等功能时，才会使用你**自己账号填入的 API Key** 请求 `www.666gogogo.com`。
3. **支持沙盒独立试用**：建议在 **Windows Sandbox（自带沙盒）或虚拟机**里先试用确认后再日常使用（软件禁止反编译或协议提取，详见安装目录 `许可协议.txt`）。
4. **安装包校验（SHA256）**：
   - 文件名：`666.Super.Crawler.exe`（`102.8 MB`）
   - `SHA256`：`65C80BD0E28CD45D4F363B8EE6A3B03D9D6B0F318F840F97B79F1811200EF3B3`
   - Windows PowerShell 自检命令：
     ```powershell
     Get-FileHash .\666.Super.Crawler.exe -Algorithm SHA256
     ```
5. **VirusTotal 查杀查询**：[按该 SHA256 查询公开扫描页](https://www.virustotal.com/gui/file/65C80BD0E28CD45D4F363B8EE6A3B03D9D6B0F318F840F97B79F1811200EF3B3)（若暂未显示记录，可在下载后核对上述官方 SHA256 或自行上传查杀；如遇个别小杀软因 Python/Nuitka 打包特征产生误报，请核对哈希一致后再决定是否放行）。
6. **关于 Windows SmartScreen 提示**：当前版本暂未办理 Windows 代码签名证书，首次双击时系统可能会弹出「未知发布者」蓝色提示框；核对 SHA256 与官网下载页完全一致后可自行选择运行。后续将推进正式公司代码签名以消除系统警告。

---

## ✨ 功能概览

- **国内 7 平台**：小红书 · 抖音 · 快手 · B站 · 微博 · 知乎 · 贴吧（快手 / B站 / 贴吧免登录直搜；其余平台首次扫码登录一次后长期有效）
- **海外 4 平台**：YouTube（免登录）· TikTok · Facebook · X
- **抓取与导出**：支持抓取标题、正文、作者、互动数、发布时间、IP 属地与链接；可选抓取评论表、下载图片视频（B站直接存为 MP4）；资料库自动按链接去重，一键导出表格（CSV / Excel）。
- **静默后台运行**：平时不抢占屏幕，仅在需要人工扫码或拖动滑块时弹窗，完成后自动缩回，已抓数据不丢。
- **可选 AI 整理（按需绑定）**：整理成表、归纳要点、对照原文核验来源（对不上原文的内容直接丢弃）。基础抓取、下载与导出**永久免费、无需订阅**；仅 AI 功能使用 `666 AI` 的每日免费额度或你自己的按量 Token。
- **＋新增来源**：填入站点名称与网址，自动识别搜索框并试搜接通。

---

## 📸 真实界面预览

![中文搜索界面](https://www.666gogogo.com/crawler/img/search-zh.png)
![English Search UI](https://www.666gogogo.com/crawler/img/search-en.png)
![Library Export](https://www.666gogogo.com/crawler/img/library-en.png)

---

## 🚀 安装与使用

1. 前往 [Releases 页面](https://github.com/lixixiong999-prog/666gogogo/releases/tag/v1.0) 或 [官网下载页](https://www.666gogogo.com/crawler/) 下载 `666.Super.Crawler.exe`（Windows 10/11，无需管理员权限）。
2. 校验 `SHA256` 一致后双击安装；本机装有 Chrome 或 Edge 即可使用。
3. **首次打开填入在 `666gogogo.com` 免费注册领取的 API Key（`sk-` 开头）仅作身份校验**；基础抓取、下载和导出永久免费不扣费，仅可选 AI 整理/改写功能消耗额度（每日自带免费池）。

---

## 📝 更新日志（Changelog）

- **`v1.0`（2026-11）**：首个公开版本上线——支持 11 大平台静默抓取、评论表、媒体下载、本地资料库去重导出、可选 AI 整理与多语言界面（中 / 英）。

## 💬 问题反馈

遇到安装、抓取或兼容性问题，请在本仓库 **[Issues](https://github.com/lixixiong999-prog/666gogogo/issues)** 提问，或通过 [官网联系页](https://www.666gogogo.com/contact.html) 联系。

---

## English Summary

**666gogogo** is a free, **closed-source** Windows desktop tool for **personal, non-commercial** research, trend tracking, and content archiving across 11 major Chinese and global platforms (Xiaohongshu, Douyin, Kuaishou, Bilibili, Weibo, Zhihu, Tieba, YouTube, TikTok, Facebook, X).

- **Local-first privacy**: All login cookies, scraped tables, and downloaded media stay strictly on your own PC (auto-cleaned after 7 days). Nothing is uploaded to our servers.
- **No subscription**: Scraping, media saving, deduplication, and CSV export are free forever (first launch requires a free API key from `www.666gogogo.com` for verification only). Optional AI summary/rewrite uses your account quota.
- **Verifiable & sandbox-friendly**: SHA256 `65C80BD0E28CD45D4F363B8EE6A3B03D9D6B0F318F840F97B79F1811200EF3B3` — check via PowerShell `Get-FileHash` and [VirusTotal](https://www.virustotal.com/gui/file/65C80BD0E28CD45D4F363B8EE6A3B03D9D6B0F318F840F97B79F1811200EF3B3). You may test inside Windows Sandbox or a VM first (see the included License Agreement).
- **License**: Free for personal non-commercial use only. Closed-source. Modification, redistribution, commercial use, and reverse engineering are prohibited. © 2026 BLACKPHANTOM LLC.
