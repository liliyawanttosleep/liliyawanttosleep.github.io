---
title: "GeekCleaner · 卸载与清理"
excerpt: "Geek Uninstaller 风格的 Windows 卸载 / 垃圾清理 / 磁盘分析工具：彻底卸载并清理注册表残留，管理开机启动项和默认应用。单文件 exe。<br/>Windows uninstaller, junk cleaner, disk analyzer, startup & default-app manager."
collection: portfolio
header:
  teaser: https://raw.githubusercontent.com/liliyawanttosleep/GeekCleaner/main/docs/icon.png
---

<img src="https://raw.githubusercontent.com/liliyawanttosleep/GeekCleaner/main/docs/icon.png" width="96" alt="GeekCleaner">

仿 Geek Uninstaller 的 Windows 卸载与磁盘清理工具：列出所有已安装程序并说明每个程序是做什么的、有多重要，连同注册表项和残留文件一起彻底卸载，仔细甄别垃圾文件并给出清理建议，还能同时分析多个磁盘的占用、管理开机启动项、为常用文件格式选择默认打开程序。单个 `.exe`，无需安装。

**0.7（2026-12-05）**：新增「开机启动」和「默认应用」两页。

**0.6（2026-12-05）**：修复旧版卸载 Steam 游戏时可能误删整个 Steam 目录的严重缺陷，新增隔离区（7 天内可恢复）。请升级到最新版。

[⬇ 下载 Windows (exe)](https://github.com/liliyawanttosleep/GeekCleaner/releases/latest){: .btn .btn--primary} [GitHub 源码](https://github.com/liliyawanttosleep/GeekCleaner){: .btn .btn--info}

**主要功能**

- 程序列表：注册表（64/32 位、按用户）、便携程序、Microsoft Store 应用；每个程序显示主要功能、开发公司、占用空间、安装时间、最近使用时间和重要级别，选中有详情卡。
- 卸载 + 残留清理：扫注册表、服务、防火墙规则、计划任务、数据目录与快捷方式；游戏平台库、系统目录、其他程序的目录受保护；删除前列清单，文件先进隔离区，注册表先备份为 `.reg`。
- 强力删除：取得所有权、重置 ACL、压制看门狗、停服务，顽固文件可安排重启后删除。
- 垃圾清理：按类型、所在位置、闲置时间、大小甄别，每项写明依据，四级评分一键按级选择。
- 空间分析：多磁盘同时分析，文件类型环形图、文件夹占用、最大文件，分析后给出分级清理建议。
- 开机启动：开机会启动的程序全部置顶，写明功能和建议；取消勾选即禁用（随时可勾回），其他程序打勾即加入开机启动。
- 默认应用：网址、PDF、表格、文档、图片、视频、音频、压缩包等 51 种格式，选格式 → 列出能打开它的程序 → 设为默认，对整个 Windows 账户生效（例：压缩包选 7-Zip）。需要 Windows 确认的格式会打开设置页，点一下即可。

技术栈：C# 5 / WinForms，单 exe，界面简体中文。需管理员权限。
