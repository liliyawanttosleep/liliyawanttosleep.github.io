---
title: "WriteLark 文雀"
excerpt: "给中文用户的英语写作助手：网页、Word 和其他软件里边写边检查，用中文解释每处错误。<br/>An English writing assistant for Chinese speakers: checks as you write, explains in Chinese, local by default."
collection: portfolio
header:
  teaser: https://raw.githubusercontent.com/liliyawanttosleep/WriteLark/main/assets/app-512.png
---

<img src="https://raw.githubusercontent.com/liliyawanttosleep/WriteLark/main/assets/app-512.png" width="128" alt="WriteLark">

免费、开源的 Windows 英语写作助手，写给母语不是英语的人：边写边查，用中文告诉你哪里错、为什么错。

[⬇ 下载 Windows (exe)](https://github.com/liliyawanttosleep/WriteLark/releases/latest){: .btn .btn--primary} [GitHub 源码](https://github.com/liliyawanttosleep/WriteLark){: .btn .btn--info}

**主要功能**

- 在网页、Word 和其他桌面软件里标出拼写和语法问题，卡片上有改法、中文释义和原因，点一下就改好。
- 自动判断聊天、邮件、求职、作业、论文等场景，也可以自己固定场景和正式度。
- 改写和续写：更正式、更自然、更简洁、更礼貌、学术化，逐处看差异再采用。
- 默认只用本机引擎；可以接自己的 API，只有点击时才发送文字。

本地小模型的改写可能改变意思，应用前请自己核对。技术：C# / .NET 10 / WPF，浏览器扩展（Manifest V3），Harper，llama.cpp + Qwen3-4B。
