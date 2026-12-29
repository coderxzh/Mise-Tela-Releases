# Mise-Tela · 本地 AI 无限画布

**简体中文** · [English](README.en.md)　|　[下载最新版 Windows x64](https://github.com/coderxzh/Mise-Tela-Releases/releases/latest) · [AI 辅助安装](#让-ai-agent-协助安装) · [安装教程](#安装与升级) · [第一次生成视频](#第一次生成视频) · [图片模型](#文生图与图像编辑) · [常见问题](#常见问题)

在同一张画布上，用 **MOSS Image** 生成图片，用 **Qwen Image 2.1** 编辑，再将图片接到 **MiniMax H3** 视频节点。视频由 Tela 在本机推理。可以单独使用其中一项功能，无需另装或启动 ComfyUI，本地生成无需 API 密钥。

> **第一次下载？** 打开 [Releases](https://github.com/coderxzh/Mise-Tela-Releases/releases/latest)，展开 **Assets**，只下载 `Mise-Tela-Setup-版本号.exe`。安装包不含模型。页面上的 Source code、更新清单、差量包和可选加速包均无需手动下载。

[![无限画布与 Agent 侧栏，展示角色、道具和视频节点](assets/screenshots/canvas.webp)](assets/screenshots/canvas.webp)

| 项目首页与生成历史 | 素材库与角色分类 |
| :---: | :---: |
| [![项目首页与生成历史](assets/screenshots/projects.webp)](assets/screenshots/projects.webp) | [![素材库与角色分类](assets/screenshots/library.webp)](assets/screenshots/library.webp) |
| **Qwen Image 2.1 多角度编辑** | **MiniMax H3 视频生成参数** |
| [![Qwen Image 2.1 多角度编辑](assets/screenshots/angles.webp)](assets/screenshots/angles.webp) | [![MiniMax H3 视频生成参数](assets/screenshots/video.webp)](assets/screenshots/video.webp) |

## 让 AI Agent 协助安装

[安装 Skill 手册](skills/install-mise-tela/SKILL.md) · [模型下载清单与 SHA-256 校验值](skills/install-mise-tela/references/models.csv)

把下面这段话发给能读取链接的外部 AI Agent 即可。支持本地 Skill 的工具也可以导入完整的 [install-mise-tela 文件夹](skills/install-mise-tela)，用 `$install-mise-tela` 调用。

> 请阅读 https://raw.githubusercontent.com/coderxzh/Mise-Tela-Releases/main/skills/install-mise-tela/SKILL.md 和配套模型清单，帮我在 Windows 上配置 Mise-Tela。先确认我的显存、内存和磁盘空间，推荐一套 H3 模型，列出缺少的文件、下载量和存放目录。等我确认后再下载安装。

## 安装与升级

### 1. 检查电脑

- **系统**　Windows 64 位（x64）。本地推理请使用支持 CUDA 的 NVIDIA 显卡，先更新显卡驱动。
- **硬盘**　建议使用 SSD，为运行环境预留约 12 GiB。模型、缓存和生成结果另需数十 GB 或更多空间。安装盘与模型盘可能不同，请分别检查。
- **显存和内存**　按 `Ctrl + Shift + Esc` 打开任务管理器，在「性能 → GPU」查看**专用 GPU 内存**，在「性能 → 内存」查看系统内存。共享 GPU 内存不能直接当作显存计算。

| 电脑情况 | 建议从这里开始 |
| --- | --- |
| 显存较小，或不确定选哪个 | 先试 H3 INT4，显存预算选「自动」，480P、5 秒，关闭「高清」 |
| 例如 16 GiB 显存，系统内存和磁盘空间充足 | 可试 H3 INT8。先用短片验证，再逐步提高分辨率或时长 |

INT4 占用更小，INT8 通常保留更多权重细节。只需先选一套。能否运行还取决于驱动、空闲内存、参考素材和输出尺寸。

### 2. 安装软件

1. 双击下载的 EXE，选择有写入权限的专用程序目录，例如 `D:\Mise-Tela\app`。可换到其他盘，避免直接选盘符根目录或项目文件夹。
2. 阅读《使用须知与免责声明》，同意后继续安装。安装完成后启动 Mise-Tela。
3. 首次进入「配置本地环境」，点击 **一键安装**。软件检查并复用已有组件，缺少的部分会联网下载。国内加速线路不可用时会尝试其他来源。
4. 在「设置 → 常规设置 → 本地环境」检查安装结果。中途取消后可在这里继续，也可单独安装图片或视频环境。

| 环境组件 | 用途 |
| --- | --- |
| 图片推理环境 | 包含 Python、PyTorch 和图片高清依赖。兼容设备会尝试安装并验证 SageAttention 2.2 和 Triton，失败时使用 PyTorch |
| FFmpeg / FFprobe | 处理音视频、读取媒体信息 |
| [Tela](https://github.com/sfumato-ai/tela/releases/tag/v0.6.1) | 运行 H3 的视频引擎。引擎就绪后，还需下载下方的模型权重 |

程序安装在 `app` 子目录时，运行环境放在与它同级的 `engines` 中。其他安装路径一般使用程序目录内的 `engines`。

### 已安装旧版？

**1.1.36 及更早版本**需手动覆盖安装一次才能切换到公开更新渠道。等生成队列结束，备份重要项目及设置，退出软件，运行最新 EXE 并选中原来的**程序目录**。例如原程序为 `D:\Mise-Tela\app\Mise-Tela.exe`，就选 `D:\Mise-Tela\app`。无需卸载或删除模型。

从 **1.1.37** 起可在应用内接收后续更新。有匹配的差量包时优先使用差量更新。更新清单使用数字签名，下载包会校验 SHA-256。手动下载时可用 PowerShell 计算文件哈希，与对应版本 Assets 中的 SHA-256 比对。以下命令在下载目录运行，文件名按版本替换。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\Mise-Tela-Setup-1.1.37.exe'
```

## 第一次生成视频

1. 打开「设置 → 常规设置」，选择 **MiniMaxH3**。使用默认主模型目录时，点击 **下载或校验 H3 INT4** 或 **下载或校验 H3 INT8**。应用会检查现有文件并从第三方模型源补齐所需权重。
2. 选择对应的 **Ref2VA** 主模型，展开「配套模型」，检查主模型、文本编码器、视频 VAE、音频 VAE 都已找到。显存预算先选「自动」。
3. 没有加速模型时，选择「不使用加速 LoRA」。点击 **启动 Tela**。新建项目，在画布添加「视频生成」节点。
4. 选 **16:9、480P、5 秒**，先关闭「高清」。无加速 LoRA 时请手动设置生成步数，例如 **20 步**。使用下方已识别的加速方案时可选「自动」。
5. 输入以下提示词，点击「生成」。第一次需要加载权重并建立缓存，通常耗时更长。完成后点击结果可查看生成耗时。

> 清晨的湖面泛着薄雾，一艘红色小船从左向右缓慢驶过，船尾泛起细小水波。镜头平稳跟随小船，远处山峰逐渐露出，伴随轻微的水声。

视频支持 480P、720P、900P、1080P 和 3–30 秒。多参考最多 9 张图片、3 段视频和 3 段音频，**总数不超过 12**。音视频每段 2–15 秒，视频、音频各自合计不超过 15 秒。参阅 [MiniMax H3 提示词指南](https://github.com/MiniMax-AI/MiniMax-H3/tree/main/skills/h3-prompt-writing)。

### 手动下载 H3 与可选加速模型

使用自定义目录或已有权重时，按下表放置文件。路径相对于下方的 `models`。INT4 仓库中的主模型位于 `dit`，下载后请放入 `diffusion_models/MiniMaxH3`。两个主模型都可以搭配 INT4 文本编码器，编码器只需一份。两种方案均需要视频、音频 VAE。

| 来源 | 目标目录 | 文件示例 |
| --- | --- | --- |
| [H3 INT4](https://huggingface.co/sfumato-ai/MiniMax-H3-INT4/tree/main) | `diffusion_models/MiniMaxH3` | `minimax-h3-ref2va-int4.safetensors` |
| 同一 INT4 仓库 | `text_encoders/MiniMaxH3` | `qwen3vl_32b_minimax_h3_int4.safetensors` |
| [H3 INT8](https://huggingface.co/Comfy-Org/MiniMax-H3/tree/main) | `diffusion_models/MiniMaxH3` | `minimax_h3_ref2va_pruned_int8_convrot.safetensors` |
| 同一 INT8 仓库 | `text_encoders/MiniMaxH3` | `qwen3vl_32b_minimax_h3_int8_convrot.safetensors` |
| [两种方案共用](https://huggingface.co/Comfy-Org/MiniMax-H3/tree/main/vae) | `vae/MiniMaxH3` | `minimax_h3_video_vae_int8_convrot.safetensors` 和 `minimax_h3_audio_vae_fp32.safetensors` |

想缩短采样时间，可选下面**一种**加速 LoRA，放入 `loras/MiniMaxH3/acceleration`，再到「加速方案」选择。创作 LoRA 放在上一级 `loras/MiniMaxH3`，在节点的「LoRA」中分别设置权重。

- [Pika H3 Flex](https://huggingface.co/Comfy-Org/MiniMax-H3/tree/main/loras) 选 `pika_h3_flex_ref2va_v1_bf16.safetensors`，推荐 6 步。
- [LightX2V Fusion Lite](https://huggingface.co/lightx2v/Minimax-H3-Turbo-Fusion/tree/main/pruned) 选文件名以 `lite_r32_pruned_comfyui.safetensors` 结尾的 4 步或 8 步版本，步数与文件一致。

## 文生图与图像编辑

点击对应模型库链接，按需下载一行中的**三个文件**。保留原文件名，分别放入对应分类下的系列目录。例如 MOSS 主模型放在 `models/diffusion_models/MOSS/`。

| 模型库与系列目录 | 主模型 · `diffusion_models` | 编码器 · `text_encoders` | 解码器 · `vae` |
| --- | --- | --- | --- |
| [MOSS Image](https://huggingface.co/Comfy-Org/MOSS-Image/tree/main) · `MOSS` | `moss_image_sft_int8_convrot.safetensors` | `qwen3.5_9b_int8_convrot.safetensors` | `flux2-vae.safetensors` |
| [Qwen Image 2.1](https://huggingface.co/Comfy-Org/Qwen-Image-2.1/tree/main) · `QwenImage2.1` | `qwen_image_2.1_turbo_int8_convrot.safetensors` 或 `qwen_image_2.1_int8_convrot.safetensors` | `qwen3vl_8b_int8_convrot.safetensors` | `qwen_image_2.1_vae_bf16.safetensors` |

- **文生图**　在常规设置选好 MOSS 主模型，添加「图像生成」节点，输入描述，先试 1K、1 张，无需参考图。
- **图像编辑**　选择 Qwen Image 2.1，导入原图并连接到「图像编辑」节点，比例选「自动」，例如输入“把背景改为阴天的海边，保持人物、服装和构图不变”。
- **可选高清**　图片 2K / 4K 放大使用 SeedVR2，将 [主模型 `seedvr2_ema_7b_fp8_e4m3fn_mixed_block35_fp16.safetensors`](https://huggingface.co/AInVFX/SeedVR2_comfyUI/tree/main) 和 [VAE `ema_vae_fp16.safetensors`](https://huggingface.co/numz/SeedVR2_comfyUI/tree/main) 放入 `models/SEEDVR2`。视频「高清」使用独立的 `minimax_h3_latent_upscaler_3d_bf16.safetensors`，放入 `models/latent_upscale_models/MiniMaxH3`。

## 模型和项目存在哪里？

默认模型根目录是 `D:\Mise-Tela\models`，没有 D 盘时使用 `%APPDATA%\Mise-Tela\Tela\models`。更改程序安装盘后请单独确认模型位置。在「常规设置 → 模型目录」更改主模型或 LoRA 路径时，选择分类目录，保留下面的系列文件夹。

```text
models/
├─ diffusion_models/       MiniMaxH3/   MOSS/   QwenImage2.1/
├─ text_encoders/          MiniMaxH3/   MOSS/   QwenImage2.1/
├─ vae/                    MiniMaxH3/   MOSS/   QwenImage2.1/
├─ loras/                  MiniMaxH3/   MOSS/   QwenImage2.1/
│  └─ MiniMaxH3/acceleration/
├─ latent_upscale_models/MiniMaxH3/
└─ SEEDVR2/
```

「常规设置」中可更改项目保存目录。每个项目都有 `input`（导入素材）和 `output`（生成结果）。任务按顺序执行，切换项目后仍归入原项目。退出软件前请等待队列完成。

## 常见问题

| 现象 | 处理方法 |
| --- | --- |
| 找不到 H3 下载按钮 | 确认已安装视频环境并选中 MiniMaxH3。内置下载只在默认主模型目录下显示，自定义目录可按上表手动下载 |
| 列表为空或提示缺少模型 | 检查系列目录和文件名，回到应用重新展开列表。`.metadata.json` 只含描述信息，必须下载完整的 `.safetensors` 权重 |
| Tela 无法启动 | 检查显卡驱动、视频环境、四个模型文件以及本机端口 `127.0.0.1:18765` 是否被其他程序占用 |
| 显存不足或生成很慢 | 关闭其他占用显存的程序，改用 INT4，缩短时长、降低分辨率、关闭高清，检查系统内存和缓存盘余量 |
| 安装中断或更新失败 | 检查网络与磁盘空间，回到「本地环境」继续安装。软件更新也可从 [最新版](https://github.com/coderxzh/Mise-Tela-Releases/releases/latest) 手动覆盖安装 |

## 隐私与使用约定

本地图像和视频生成在电脑上完成。下载环境、模型及检查更新需要联网。**Agent 和提示词优化可选**，请在「设置 → LLM」配置服务地址、密钥及默认模型。调用时，提示词和相关参考图片会发送到所选服务，请先确认服务方的数据政策。

Mise-Tela 免费提供交流使用，严禁倒卖。模型由用户自行获取，请遵守第三方模型及素材的许可。禁止生成或传播违法、色情、暴力及侵权内容。请自行审核生成结果并按规定标识 AI 生成内容。完整条款见「常规设置」底部的《使用须知与免责声明》。
