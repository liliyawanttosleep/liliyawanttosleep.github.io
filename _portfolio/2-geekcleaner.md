---
title: "GeekCleaner · 卸载与清理"
excerpt: "看清电脑和磁盘、彻底卸载程序、清理垃圾、整理文件的 Windows 工具。单文件 exe。<br/>Windows uninstaller, disk cleaner and file organizer with a guided home page. English and Chinese."
collection: portfolio
header:
  teaser: https://raw.githubusercontent.com/liliyawanttosleep/GeekCleaner/main/docs/icon.png
---

<img src="https://raw.githubusercontent.com/liliyawanttosleep/GeekCleaner/main/docs/icon.png" width="96" alt="GeekCleaner">

仿 Geek Uninstaller 的 Windows 卸载与磁盘清理工具：列出所有已安装程序并说明每个程序是做什么的、有多重要，连同注册表项和残留文件一起彻底卸载，仔细甄别垃圾文件并给出清理建议，还能同时分析多个磁盘的占用、管理开机启动项、为常用文件格式选择默认打开程序。单个 `.exe`，无需安装。

**0.9（2026-12-31）**：首页一步步带着做，并预测每个磁盘能剩多少；新增设置页，支持深色 / 浅色 / 跟随系统、中文 / English 和文字大小；整理文件和恢复区更好用。

**0.8（2026-12-31）**：新增「概况」和「整理文件」两页；卸载时会找出隐藏组件、服务和被改动的系统设置，清除后重新检查；界面重做，更简洁。

**0.7（2026-12-05）**：新增「开机启动」和「默认应用」两页。

**0.6（2026-12-05）**：修复旧版卸载 Steam 游戏时可能误删整个 Steam 目录的严重缺陷，新增隔离区（7 天内可恢复）。请升级到最新版。

[⬇ 下载 Windows (exe)](https://github.com/liliyawanttosleep/GeekCleaner/releases/latest){: .btn .btn--primary} [GitHub 源码](https://github.com/liliyawanttosleep/GeekCleaner){: .btn .btn--info}

**主要功能**

- 首页：每个磁盘被什么占用、能腾出多少、先做哪一步；也列出电脑配置和要留意的设置。
- 彻底卸载：先运行自带的卸载，再找出隐藏组件、服务、计划任务、浏览器策略、代理、hosts 和注册信息；每项写明理由，确认后备份并清除，再重新检查。
- 清理：分“放心清理、先看一眼、由你判断”三档，只有第一档默认勾选。
- 磁盘空间：按类型、时间、文件夹看占用，点进去就是具体文件。
- 整理文件：按类型、内容或年份归类，找重复文件，把旧的大文件搬到其他磁盘；先看清单再移动，不覆盖，可撤销。
- 开机启动、默认应用：开关随时可以改回来；在一个地方决定什么文件用什么程序打开。
- 恢复区：清除的文件 7 天内可以恢复（时间可调）；游戏库、系统文件夹和其他程序的文件夹受保护。

技术栈：C# 5 / WinForms，单 exe，界面支持中文和英文。需管理员权限。
