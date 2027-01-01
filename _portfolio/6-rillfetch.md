---
title: "Rillfetch 溪取"
excerpt: "Windows 下载管理器和安卓 App：多线程下载、网页视频、磁力链接，手机和电脑互传文件。<br/>A download manager for Windows with an Android app: files, web video, torrents, and transfers between phone and PC."
collection: portfolio
header:
  teaser: https://raw.githubusercontent.com/liliyawanttosleep/Rillfetch/main/assets/app-512.png
---

![Rillfetch](https://raw.githubusercontent.com/liliyawanttosleep/Rillfetch/main/docs/images/main-zh.png)

免费、开源的下载管理器，有 Windows 版和安卓版，界面为 Win11 原生风格，中英双语，深色 / 浅色随系统切换。

[⬇ 下载 Windows (exe)](https://github.com/liliyawanttosleep/Rillfetch/releases/latest){: .btn .btn--primary} [⬇ 下载安卓版 (apk)](https://github.com/liliyawanttosleep/Rillfetch/releases/download/v0.4.0/Rillfetch-0.4.0.apk){: .btn .btn--primary} [GitHub 源码](https://github.com/liliyawanttosleep/Rillfetch){: .btn .btn--info}

**主要功能**

- 多线程分段下载，慢的部分自动再拆分，断点续传，默认不限速。
- 播放网页视频时出现下载按钮，可选清晰度、字幕和保存位置；保存网站提供的原始画质，不重新编码。
- 给每个网站指定固定文件夹，自动归类。
- 手机和电脑互传文件：扫码或输入配对码一次，同一网络或异地都能传，端到端加密，可断点续传；手机还能遥控电脑下载。
- 磁力 / BT、整页图片抓取、下载清单，以及可选的本地 AI 增强。

不支持 DRM 加密内容，请只下载你有权保存的内容。技术：C# / .NET 10 / WPF，Kotlin / Jetpack Compose，Rust（iroh），浏览器扩展（Manifest V3）。
