# Mr数据杨の AIGC 工具平台

面向日常 AIGC 创作、账号辅助管理、音频视频处理与内容运营的一体化 Windows 桌面工具。

本仓库用于分享和更新程序安装包。请从仓库根目录获取最新的 `*-setup.exe` 文件；各项功能的详细操作请查看下方教程目录。

## 当前发布版本

| 项目 | 内容 |
| --- | --- |
| 版本 | `0.6.1` |
| 安装包 | [`ai_tools_0.6.1_x64-setup.exe`](./ai_tools_0.6.1_x64-setup.exe) |
| 系统 | Windows 10 / Windows 11 64 位 |
| 安装包 SHA-256 | `029F6A21C58CD22853441C5028D9EEC59EEE67915C46BADB87114A873503B631` |

## 包含的能力

- **创作与课程制作**：Image2 提示词、InkOS 自动小说撰写、StoryBoard 故事板、LessonPPTCapCut 课件制作、文稿配音混剪素材视频。
- **音频与视频处理**：ASR 音频转文本、AudioClone 音频克隆、TTS 文本转语音、TransNetV2 视频场景分割。
- **账号与智能协作**：Codex、Grok、NotebookLM 账号管理 CLI，以及 Edict 三省六部制 OpenClaw 集成封装。
- **内容运营与素材获取**：AutoUpload 自动化运营、DouBaoDownloader 豆包下载器、DouYinDownloader 抖音下载器。

具体功能、前置条件和操作界面以对应教程为准。

## 安装与首次使用

1. 下载仓库根目录中的最新 `*-setup.exe` 安装包。
2. 可选：在 PowerShell 中执行以下命令，比对下载文件的 SHA-256 是否与上表一致。

   ```powershell
   Get-FileHash .\ai_tools_0.6.1_x64-setup.exe -Algorithm SHA256
   ```

3. 双击安装包，按安装向导完成安装；安装完成后从开始菜单或桌面快捷方式启动。
4. 首次进入程序时，按需要进入对应模块，并根据教程完成账号登录、服务配置或素材准备。
5. 如 Windows 的安全提示拦截启动，请先确认安装包来自本仓库且哈希校验一致，再选择继续运行。

> 部分能力依赖网络、第三方平台账号或本地素材文件。请仅使用本人拥有授权的账号、文本、音频与视频，并遵守相关平台规则。

## 教程目录

### 平台说明与故障处理

| 教程 | 地址 |
| --- | --- |
| AIGC工具平台-Tauri2.x智能工具桌面介绍与使用 | [查看教程](https://datayang.blog.csdn.net/article/details/160592235) |
| AIGC工具平台-Tauri2.x智能工具桌面应用模块 | [查看教程](https://datayang.blog.csdn.net/article/details/158959922) |
| AIGC工具平台-Tauri2.x智能工具桌面错误解决办法 | [查看教程](https://datayang.blog.csdn.net/article/details/158959936) |

### 智能协作与账号管理

| 教程 | 地址 |
| --- | --- |
| AIGC工具平台-Edict 三省六部制 OpenClaw 集成封装版 | [查看教程](https://datayang.blog.csdn.net/article/details/158929509) |
| AIGC工具平台-Codex账号管理Cli应用 | [查看教程](https://datayang.blog.csdn.net/article/details/160591153) |
| AIGC工具平台-Grok账号管理Cli应用 | [查看教程](https://datayang.blog.csdn.net/article/details/160591201) |
| AIGC工具平台-NotebookLM账号管理Cli应用 | [查看教程](https://datayang.blog.csdn.net/article/details/160591290) |

### 创作与课程制作

| 教程 | 地址 |
| --- | --- |
| AIGC工具平台-Image2提示词应用 | [查看教程](https://datayang.blog.csdn.net/article/details/160591225) |
| AIGC工具平台-LessonPPTCapCut课件制作 | [查看教程](https://datayang.blog.csdn.net/article/details/160591270) |
| AIGC工具平台-InkOS全自动小说撰写 | [查看教程](https://datayang.blog.csdn.net/article/details/160591312) |
| AIGC工具平台-文稿配音混剪素材视频 | [查看教程](https://datayang.blog.csdn.net/article/details/160591331) |
| AIGC工具平台-StoryBoard故事板 | [查看教程](https://datayang.blog.csdn.net/article/details/161055908) |

### 音频与视频处理

| 教程 | 地址 |
| --- | --- |
| AIGC工具平台-ASR通用音频转文本 | [查看教程](https://datayang.blog.csdn.net/article/details/160591063) |
| AIGC工具平台-AudioClone通用音频克隆 | [查看教程](https://datayang.blog.csdn.net/article/details/160591120) |
| AIGC工具平台-TransNetV2视频场景分割 | [查看教程](https://datayang.blog.csdn.net/article/details/160591344) |
| AIGC工具平台-TTS通用文本转语音 | [查看教程](https://datayang.blog.csdn.net/article/details/160591356) |

### 下载与自动化运营

| 教程 | 地址 |
| --- | --- |
| AIGC工具平台-DouBaoDownloader豆包下载器 | [查看教程](https://datayang.blog.csdn.net/article/details/164145801) |
| AIGC工具平台-DouYinDownloader抖音下载器 | [查看教程](https://datayang.blog.csdn.net/article/details/144430999) |
| AIGC工具平台-AutoUpload自动化运营 | [查看教程](https://datayang.blog.csdn.net/article/details/164146208) |

## 常见问题

### 安装包无法启动或被系统拦截

请确认使用的是 Windows 64 位系统，并重新下载完整安装包。建议先按上表校验 SHA-256；校验一致后，仍有提示时可在 Windows 安全提示中选择“更多信息”并确认来源后运行。

### 打开后功能无法使用

优先查看“[Tauri2.x智能工具桌面错误解决办法](https://datayang.blog.csdn.net/article/details/158959936)”。同时检查网络是否正常、所需账号是否已登录，以及模块是否已按教程完成必要配置。

### 某个模块不知道如何操作

从上方“教程目录”进入对应模块教程。教程会随功能迭代更新，模块页面实际显示与教程不一致时，以最新教程和程序内提示为准。

### 视频、音频或下载任务失败

请检查文件路径是否可访问、磁盘空间是否充足、网络连接是否稳定，并确认素材与目标平台内容均拥有合法使用权限。涉及第三方平台账号或接口的功能，还需确认账号状态与平台规则。

## 获取更新与反馈

- 新版本会以新的 `*-setup.exe` 文件发布在本仓库中；请下载版本号更高的安装包进行更新。
- 反馈问题时，请附上：程序版本、操作模块、复现步骤、完整报错文字或截图；请勿提交账号密码、Cookie、密钥等敏感信息。
- 使用中的功能问题可优先对照相应教程及“错误解决办法”文章排查。

## 使用说明

本工具中的部分功能会连接第三方服务或处理用户本地内容。使用者应自行确保账号、素材和生成内容的来源合法、使用合规，并遵守适用法律法规及相关平台的服务条款。
