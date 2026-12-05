---
title: "GeekCleaner · 卸载与清理"
excerpt: "Geek Uninstaller 风格的 Windows 卸载 / 垃圾清理 / 磁盘分析工具：彻底卸载并清理注册表残留。单文件 exe。<br/>Windows uninstaller, junk cleaner & disk analyzer."
collection: portfolio
header:
  teaser: https://raw.githubusercontent.com/liliyawanttosleep/GeekCleaner/main/docs/icon.png
---

<img src="https://raw.githubusercontent.com/liliyawanttosleep/GeekCleaner/main/docs/icon.png" width="96" alt="GeekCleaner">

仿 Geek Uninstaller 的 Windows 卸载与磁盘清理工具：列出所有已安装程序并说明每个程序是做什么的、有多重要，连同注册表项和残留文件一起彻底卸载，仔细甄别垃圾文件并给出清理建议，还能同时分析多个磁盘的占用。单个 `.exe`，无需安装。

**0.6（2026-12-05）**：修复旧版卸载 Steam 游戏时可能误删整个 Steam 目录的严重缺陷，新增隔离区（7 天内可恢复）。请升级到最新版。

[⬇ 下载 Windows (exe)](https://github.com/liliyawanttosleep/GeekCleaner/releases/latest){: .btn .btn--primary} [GitHub 源码](https://github.com/liliyawanttosleep/GeekCleaner){: .btn .btn--info}

**主要功能**

- 程序列表：注册表（64/32 位、按用户）、便携程序、Microsoft Store 应用；每个程序显示主要功能、开发公司、占用空间、安装时间、最近使用时间和重要级别，选中有详情卡。
- 卸载 + 残留清理：扫注册表、服务、防火墙规则、计划任务、数据目录与快捷方式；游戏平台库、系统目录、其他程序的目录受保护；删除前列清单，文件先进隔离区，注册表先备份为 `.reg`。
- 强力删除：取得所有权、重置 ACL、压制看门狗、停服务，顽固文件可安排重启后删除。
- 垃圾清理：按类型、所在位置、闲置时间、大小甄别，每项写明依据，四级评分一键按级选择。
- 空间分析：多磁盘同时分析，文件类型环形图、文件夹占用、最大文件，分析后给出分级清理建议。

技术栈：C# 5 / WinForms，单 exe，界面简体中文。需管理员权限。
