<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="branding/dmrstudio-dark.svg">
    <img src="branding/dmrstudio-light.svg" width="84" alt="DMR Studio">
  </picture>
</p>

<h1 align="center">DMR Studio 1.1</h1>

<p align="center"><strong>开播自动录，回放带弹幕。支持多直播间监控和 B 站分 P 投稿。</strong></p>
<p align="center">简体中文 · <a href="README.en.md">English</a> &nbsp; / &nbsp; Windows x64 &nbsp; / &nbsp; build 45</p>

<p align="center">
  <strong><a href="https://github.com/jiabenguiyin/DMRStudio/releases/latest/download/DMRStudio-Setup-1.1.exe">下载 Windows 安装包 ↓</a></strong> &nbsp; · &nbsp;
  <strong><a href="https://www.bilibili.com/video/BV1Q72CzkEnr/">▶ B 站观看 1.1 宣传片</a></strong> &nbsp; · &nbsp;
  <a href="https://github.com/jiabenguiyin/DMRStudio/releases/latest">更新日志与校验值</a> &nbsp; · &nbsp;
  <a href="docs/quick-start.md">新手教程</a> &nbsp; · &nbsp;
  <a href="https://github.com/jiabenguiyin/DMRStudio/issues">反馈问题</a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/v1.1/zh-home-dark.png">
    <img src="docs/screenshots/v1.1/zh-home-light.png" width="100%" alt="主页显示两个直播间的录制时长、当前分段、渲染与上传进度">
  </picture>
  <br>
  <sub>1.1 实际界面 · 使用演示数据 &nbsp; · &nbsp; <a href="docs/screenshots/v1.1/zh-home-light.png">浅色</a> &nbsp; / &nbsp; <a href="docs/screenshots/v1.1/zh-home-dark.png">深色</a></sub>
</p>

**build 45 · 录完直接剪。** 在「渲染中心」点已完成成片旁的「剪辑」，视频会自动放进新项目。也可以从「录制历史」选原片或弹幕版。[查看一页剪辑图解](docs/screenshots/v1.1/zh-quick-edit.png)

## 1.1 界面焕新

打开主页就能看到哪个直播间在录、本场录了多久、当前分段录到了哪里。右上角可以直接切换浅色、深色或跟随系统。在「系统设置 → 常规与外观」可切换液态玻璃和经典外观，也可以单独关闭动效。

| 安排下一场直播 | 先预览弹幕，再渲染 |
| :--- | :--- |
| <a href="docs/screenshots/v1.1/zh-schedule.png"><img src="docs/screenshots/v1.1/zh-schedule.png" alt="深色主题下设置三小时录制排期" width="440"></a> | <a href="docs/screenshots/v1.1/zh-danmaku.png"><img src="docs/screenshots/v1.1/zh-danmaku.png" alt="预览 80% 不透明度和顶部三分之一屏的弹幕" width="440"></a> |
| 在「排期与配置」设定监控时段，或直接选录 1、3、6 小时。 | 调整字号、速度、密度和覆盖范围，切换明暗背景检查可读性。 |

## 从开播监控到 B 站分 P 投稿

<a href="docs/screenshots/v1.1/zh-tasks.png"><img src="docs/screenshots/v1.1/zh-tasks.png" alt="录播管理的监控卡片显示各直播间的开播状态、录制状态与输出目录入口" width="100%"></a>

1. **同时监控多个直播间。** 在「录播管理」粘贴直播间链接，选好保存目录，启用任务并启动引擎。保持 Studio 和引擎运行，可以一直等开播，也可以按本机时间设置监控时段。
2. **按时长分段保存。** 例如把分段时长设为 `1800` 秒，连续直播两小时约有四段。主页分别显示本场时长和当前分段进度。主播短暂断播后，在设置的等待时间内复播，仍归入同一场。
3. **保留原片和弹幕。** 对支持弹幕的直播间，打开「记录弹幕」和「录制后自动渲染弹幕版」。上一段进入渲染队列时，下一段可以继续录制。想留底或日后换样式重渲染，请关闭自动清理并保留对应的 ASS 文件。
4. **按场次管理回放。** 在「录制历史」查找场次、分段数和目录。只想保存到本机，选择「不上传」。要自动投稿，先授权 B 站账号，再选择上传原片、弹幕版或两者。同场同版本的后续分段会追加到对应稿件。

**只上传弹幕版**　开启自动渲染和「上传弹幕版」，关闭「上传原片」。在「渲染中心」与「上传中心」查看进度。具体操作见[录播与投稿教程](docs/quick-start.md)。

<details>
<summary>可选工具 · 给回放加字幕或剪出片段</summary>

把文件拖进[剪辑工作台](docs/screenshots/v1.1/zh-workbench.png)即可开始。按 <kbd>J</kbd> 输入时间，按 <kbd>Q</kbd> 剪掉播放头左侧，按 <kbd>W</kbd> 剪掉右侧。想加画中画、转场、蒙版或关键帧时，再进入[专业剪辑](docs/screenshots/v1.1/zh-advanced.png)。

长回放可按原时间码分段识别，合并成一份字幕草稿，逐句校对后导出 SRT。内置 Whisper Tiny，可选 FunASR、Faster-Whisper 和 WhisperX。可选模型首次下载后在本机运行。

</details>

## 安装和升级

[Windows 安装器](https://github.com/jiabenguiyin/DMRStudio/releases/latest/download/DMRStudio-Setup-1.1.exe) · [ZIP 安装包](https://github.com/jiabenguiyin/DMRStudio/releases/latest/download/DMRStudio-Setup-1.1-Windows.zip) · [历史版本](https://github.com/jiabenguiyin/DMRStudio/releases)

- EXE 和 ZIP 选一个即可。ZIP 需要完整解压，再运行其中的安装器。仅为当前用户安装时选择可写目录，为所有用户安装需要管理员权限。
- 覆盖升级前先停止引擎，等渲染和上传结束，从托盘退出，再选择原安装目录。当前安装器未签名，校验值见[发布页](https://github.com/jiabenguiyin/DMRStudio/releases/latest)。

## 常用问题

**主播断播几分钟又回来，会拆成两场吗？**

在任务高级设置里看「下播后等待（分钟）」。例如设置 15 分钟，主播在 5 分钟后复播，仍按同一场处理。等待期间没有直播信号的内容无法补录。等待时间越长，整场收尾也越晚。

**B 站登录后就能录原画吗？**

到「上传账号」验证默认账号，在「系统设置 → 常规与外观」开启「用默认 B 站账号 Cookie 获取直播原画」，保存后重启引擎。实际可用画质取决于账号权限和直播间返回的流。

**可以接入本机 Agent 吗？**

在「系统设置 → Agent 接入 · MCP」创建客户端配置。默认只读，使用时保持 Studio 运行。请勿公开配置里的密钥。

## 文档与反馈

[第一次录播与投稿](docs/quick-start.md) · [平台支持与限制](docs/platforms.md) · [YAML 配置与迁移](docs/yaml-configuration.md) · [English guide](docs/quick-start.en.md)

请只录制、下载和发布你有权使用的内容。遇到问题时，在 [Issues](https://github.com/jiabenguiyin/DMRStudio/issues) 附上版本号、复现步骤和脱敏后的诊断信息。请勿公开 Cookie、登录二维码或密钥。

<details>
<summary>历史演示 · DMR Studio 1.0 宣传片（32 秒）</summary>

[在哔哩哔哩观看](https://www.bilibili.com/video/BV13rWC6qEgg) · [原版 MP4](https://github.com/jiabenguiyin/DMRStudio/blob/main/docs/media/DMRStudio-v1.0-promo.mp4)

</details>

本仓库提供产品介绍、使用文档和 Windows 安装包。应用源码单独维护。
