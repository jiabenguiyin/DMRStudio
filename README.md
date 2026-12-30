<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="branding/dmrstudio-dark.svg">
    <img src="branding/dmrstudio-light.svg" width="84" alt="DMR Studio">
  </picture>
</p>

<h1 align="center">DMR Studio 1.1</h1>

<p align="center"><strong>在 Windows 上自动录制直播、渲染弹幕、剪辑回放。</strong></p>
<p align="center">简体中文 · <a href="README.en.md">English</a> &nbsp; / &nbsp; Windows x64 &nbsp; / &nbsp; build 44</p>

<p align="center">
  <strong><a href="https://github.com/jiabenguiyin/DMRStudio/releases/latest/download/DMRStudio-Setup-1.1.exe">下载 Windows 安装包 ↓</a></strong> &nbsp; · &nbsp;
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

## 1.1 界面焕新

打开主页就能看到哪个直播间在录、本场录了多久、当前分段录到了哪里。右上角可以直接切换浅色、深色或跟随系统。在「系统设置 → 常规与外观」可切换液态玻璃和经典外观，也可以单独关闭动效。

| 安排下一场直播 | 先预览弹幕，再渲染 |
| :--- | :--- |
| <a href="docs/screenshots/v1.1/zh-schedule.png"><img src="docs/screenshots/v1.1/zh-schedule.png" alt="深色主题下设置三小时录制排期" width="440"></a> | <a href="docs/screenshots/v1.1/zh-danmaku.png"><img src="docs/screenshots/v1.1/zh-danmaku.png" alt="预览 80% 不透明度和顶部三分之一屏的弹幕" width="440"></a> |
| 在「排期与配置」设定监控时段，或直接选录 1、3、6 小时。 | 调整字号、速度、密度和覆盖范围，切换明暗背景检查可读性。 |

## 从一场直播剪出一分钟

<a href="docs/screenshots/v1.1/zh-advanced.png"><img src="docs/screenshots/v1.1/zh-advanced.png" alt="专业剪辑显示转场、关键帧、视频叠加、文字轨和音频波形" width="100%"></a>

1. **开播自动录。** 进入「录播管理」，粘贴直播间链接，选好输出目录，启用任务并启动引擎。用[监控卡片](docs/screenshots/v1.1/zh-tasks.png)查看房间和任务状态。
2. **找到想保留的一段。** 在[剪辑工作台](docs/screenshots/v1.1/zh-workbench.png)导入录制历史或本地文件，按 <kbd>S</kbd> 分割，拖动片段两端微调。素材库的回放播放器还可以按可用的弹幕热度、音量和事件定位。
3. **给长回放加字幕。** 点「字幕」识别整条时间线，或右键一个有声片段。超过 15 分钟时自动分段，按原时间码合成一份草稿。可以中断续识别、逐句校对和导出 SRT。
4. **精剪和投稿。** 把字幕添加到时间线，点「专业剪辑 → 复制多轨工程」继续调整画中画、转场、蒙版和关键帧。导出成片后按需前往上传中心，支持 B 站和 YouTube 投稿。

内置 **Whisper Tiny**。中文直播可选 **FunASR**，多语言可选 **Faster-Whisper**，中文时间码精调可选 **WhisperX**。可选模型首次下载后在本机运行，两种编辑器共用。

## 安装和升级

[Windows 安装器](https://github.com/jiabenguiyin/DMRStudio/releases/latest/download/DMRStudio-Setup-1.1.exe) · [ZIP 安装包](https://github.com/jiabenguiyin/DMRStudio/releases/latest/download/DMRStudio-Setup-1.1-Windows.zip) · [历史版本](https://github.com/jiabenguiyin/DMRStudio/releases)

- EXE 和 ZIP 选一个即可。ZIP 需要完整解压，再运行其中的安装器。仅为当前用户安装时选择可写目录，为所有用户安装需要管理员权限。
- 覆盖升级前先停止引擎，等渲染和上传结束，从托盘退出，再选择原安装目录。当前安装器未签名，校验值见[发布页](https://github.com/jiabenguiyin/DMRStudio/releases/latest)。

## 常用问题

**分段录制会自动挑出精彩片段吗？**

分段录制按时长保存视频。字幕分段只用于语音识别，不切原片。精彩片段的起止位置由你在播放器或时间线上选择。

**B 站登录后就能录原画吗？**

到「上传账号」验证默认账号，在「系统设置 → 常规与外观」开启「用默认 B 站账号 Cookie 获取直播原画」，保存后重启引擎。实际可用画质取决于账号权限和直播间返回的流。

**可以接入本机 Agent 吗？**

在「系统设置 → Agent 接入 · MCP」创建客户端配置。默认只读，使用时保持 Studio 运行。请勿公开配置里的密钥。

## 文档与反馈

[第一次录制与剪辑](docs/quick-start.md) · [平台支持与限制](docs/platforms.md) · [YAML 配置与迁移](docs/yaml-configuration.md) · [English guide](docs/quick-start.en.md)

请只录制、下载和发布你有权使用的内容。遇到问题时，在 [Issues](https://github.com/jiabenguiyin/DMRStudio/issues) 附上版本号、复现步骤和脱敏后的诊断信息。请勿公开 Cookie、登录二维码或密钥。

<details>
<summary>历史演示 · DMR Studio 1.0 宣传片（32 秒）</summary>

[在哔哩哔哩观看](https://www.bilibili.com/video/BV13rWC6qEgg) · [原版 MP4](https://github.com/jiabenguiyin/DMRStudio/blob/main/docs/media/DMRStudio-v1.0-promo.mp4)

</details>

本仓库提供产品介绍、使用文档和 Windows 安装包。应用源码单独维护。
