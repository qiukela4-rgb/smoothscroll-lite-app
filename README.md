# SmoothScroll Lite

![version](https://img.shields.io/badge/version-2.2.0-blue) ![release](https://img.shields.io/github/v/release/qiukela4-rgb/smoothscroll-lite-app) ![platform](https://img.shields.io/badge/platform-Windows-lightgrey)

Windows 滚轮平滑引擎：把鼠标滚轮刻度拆成亚格脉冲，按 200Hz 节拍投递，
让各类桌面应用得到连续、可调的滚动手感。单文件绿色版，双击即用，托盘常驻。

作者：**nian**（[GitHub @qiukela4-rgb](https://github.com/qiukela4-rgb)）。
源码私有维护，本仓库只提供下载、说明与版本记录。

> **v2.2.0 为 Rust 重写版**：单文件约 8.1 MB，原生 200Hz 高精度节拍，启动更快、内存更省；
> 主设置界面与托盘面板均为液态玻璃风格，配置与 Python 版 1.3.x 完全兼容，可直接覆盖升级。

## 参考项目

- [quangtruong2003/SmoothScroll](https://github.com/quangtruong2003/SmoothScroll) —— 新版 SmoothScroll（1.37.2）的公开项目页。本项目的界面形态与能力设计参考了它的 120Hz 缓动引擎、按应用配置、托盘面板、全局热键与游戏避让；其桌面端源码同样私有维护。

## 下载

- [v2.2.0 单文件 exe（液态玻璃主界面 + 真实应用图标）](https://github.com/qiukela4-rgb/smoothscroll-lite-app/releases/download/v2.2.0/SmoothScroll.Lite.exe)
- [全部发布版本](https://github.com/qiukela4-rgb/smoothscroll-lite-app/releases)

## 主要功能

- 三轴引擎：纵向、横向、Ctrl+滚轮缩放；四条缓动曲线（exponential / quintic / cubic / linear）。
- 步长、动画时长、加速上限、脉冲频率实时生效；最大速度、尾首比例、整格 / 亚格 / 原生输出模式。
- 按应用独立参数、高 DPI 折算、游戏模式避让、Windows 自带平滑应用避让。
- Office 文档整格优化：Word / Excel / PowerPoint 等只认整格滚轮，默认立即整格投递（零延迟跟手），可按投递间隔拆成多步小滚，可切原生不接管或带动画，倍数 1.0–8.0 可调。
- 全局快捷键开关平滑；托盘左键双击打开设置，右键弹出液态玻璃自绘面板，并显示当前前台应用的真实图标。
- 设置页含滚动 / 高级 / 游戏模式 / 应用 / 行为 / 关于六页，主界面整体液态玻璃风格，配置可导入导出。

## 在线更新

程序「关于 → 在线更新」会读取本仓库的 GitHub Releases 接口检查新版本，
启动后 24 小时内最多自动检查一次，也可以手动检查。只提示、不自动下载或替换文件；
断网、超时、限流时显示提示文字，不影响滚动功能。

## 使用说明

双击 exe 后托盘出现图标并弹出设置窗口。关闭窗口只是收进托盘；真正退出走托盘菜单或设置页「退出」。
配置保存在 `%APPDATA%\SmoothScrollLite\config.json`。
本程序与同名平滑滚动工具不能同时开启（两个低层鼠标钩子会互抢事件），启动时会清理冲突进程。

## 版本记录

- **v2.2.0**：主设置界面液态玻璃重构；托盘面板显示真实应用图标（如 Firefox）。
- v2.1.3（Rust 重写版）：完整移植 Python v1.3.21 功能；修复托盘面板关闭事件洪泛与右键后失焦闪退。
- v1.3.21：修复前台跟踪冻结与 ctypes 回调崩溃防护。
