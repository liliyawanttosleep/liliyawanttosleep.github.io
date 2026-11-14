---
title: "GeekCleaner · 卸载与清理"
excerpt: "Geek Uninstaller 风格的 Windows 卸载 / 垃圾清理 / 磁盘分析工具：彻底卸载并清理注册表残留。单文件 exe。<br/>Windows uninstaller, junk cleaner & disk analyzer."
collection: portfolio
header:
  teaser: https://raw.githubusercontent.com/liliyawanttosleep/GeekCleaner/main/docs/icon.png
---

<img src="https://raw.githubusercontent.com/liliyawanttosleep/GeekCleaner/main/docs/icon.png" width="96" alt="GeekCleaner">

仿 Geek Uninstaller 的 Windows 卸载与磁盘清理工具：列出所有已安装程序，连同注册表项和残留文件一起彻底卸载，按优先级给出垃圾清理建议，并分析磁盘占用。单个 `.exe`，无需安装。

[GitHub 源码](https://github.com/liliyawanttosleep/GeekCleaner){: .btn .btn--primary} [下载源码 ZIP](https://github.com/liliyawanttosleep/GeekCleaner/archive/refs/heads/main.zip){: .btn .btn--info}

**主要功能**

- 程序列表：注册表（64/32 位、按用户）、便携程序、Microsoft Store 应用，支持搜索 / 筛选 / 排序。
- 卸载 + 残留清理：扫注册表、服务、防火墙规则、计划任务、数据目录与快捷方式；删除前列清单、注册表先备份为 `.reg`。
- 强力删除：取得所有权、重置 ACL、压制看门狗、停服务，顽固文件可安排重启后删除。
- 垃圾清理：按重要性 / 闲置时间 / 大小四级评分，一键按级选择；磁盘分析带文件类型环形图。

技术栈：C# 5 / WinForms，单 exe，界面简体中文。需管理员权限。
