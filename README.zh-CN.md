# HD2 骨骼物理 — 展示页

《绝地潜兵 2》**原生物理骨**的 Blender 4.3 插件：建链调参、原生求解器预览、逐帧诊断，并把自定义
骨骼与紧凑物理状态机写进 HD2SDK-CommunityEdition 的 ActivePatch。

本仓库是**公开展示页**：截图、短片、使用说明与赞助入口。源码在**私有仓库**；官方构建发布在
[发行仓库](https://github.com/CChusky/hd2-native-physics-releases/releases/tag/v0.4.0)，可自助下载。

> 个人使用免费；再分发与商业使用需作者书面许可。见[许可](#许可)。

![插件面板](screenshots/panel.png)

## 功能

- **原生管线**：`Weight`（半径）、`Param 3`（阻尼）、`Param 4`（回正）、`Param 5`（限角）、
  `Param 6`（外场）、`Mode 0..3`、`RagdollKey`。
- **诊断**：逐帧轨迹、跳变检测、触限统计、穿模试算与偏转建议（保留原摆幅）。
- **导出**：自定义骨骼 + 紧凑物理状态机写入 SDKCE ActivePatch，含网格/UV/材质处理与按部件精简。
- **双语界面**：一份构建同时支持中文与英文，跟随 Blender 界面语言。
- **教程**：中英各 16 页手册 + 4 分 42 秒操作课。

## 截图

| | |
| --- | --- |
| ![同一横杆两条挂带](screenshots/scene-01.png) | ![整链调参](screenshots/scene-02.png) |
| ![诊断](screenshots/scene-03.png) | |

## 演示

[`trailer.mp4`](trailer.mp4) —— 60 秒，英文界面与字幕。完整 4 分 42 秒中英版本（无声/配音）
随私有项目分发。

## 下载

官方构建：<https://github.com/CChusky/hd2-native-physics-releases/releases/tag/v0.4.0>

先读许可：<https://github.com/CChusky/hd2-native-physics-releases/blob/main/PERSONAL_USE_LICENSE.md>

发布页会展示个人使用许可；下载即表示接受。插件对个人使用免费，**不需要赞助**即可下载。

用插件制作并发布自己的 HD2 Mod 是明确允许的，不需要额外许可。

## 安装

1. Blender 4.3：Edit → Preferences → Add-ons → Install…，选择插件 ZIP。
2. 启用 **HD2 Bone Physics**。
3. 3D 视图按 N，切到 **HD2 Physics** 面板。

patch 读写需要 HD2SDK-CommunityEdition。

## 支持这个项目

两项都完全自愿，是否赞助都不影响个人使用。

- ⭐ **给仓库点星** —— 让更多 mod 作者找到这个项目。
- ☕ **赞助开发** —— 中文用户走[爱发电](https://ifdian.net/a/CCHusky_6023)，英文用户走
  [Ko-fi](https://ko-fi.com/cchusky7680)。

没有付费功能，没有赞助者专属版本。

## 许可

本展示仓库的内容（文字、截图、短片）采用 [CC BY-NC 4.0](LICENSE.md)：允许署名转载与改编，
禁止商业使用。

插件本体为专有软件，个人使用免费，许可见私有仓库中的 `PERSONAL_USE_LICENSE.md`。本仓库不包含
插件源码与官方构建。
