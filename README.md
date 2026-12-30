# Mise-Tela · 本地 AI 无限画布

**简体中文** · [English](README.en.md)　|　[使用声明](#使用须知与免责声明) · [模型须知](#模型下载与使用须知) · [下载最新版 Windows x64](https://github.com/coderxzh/Mise-Tela-Releases/releases/latest) · [AI 辅助安装](#让-ai-agent-协助安装) · [模型下载](#模型下载) · [安装教程](#安装与升级) · [第一次生成视频](#第一次生成视频) · [图片模型](#文生图与图像编辑) · [常见问题](#常见问题)

在同一张画布上，用 **MOSS Image** 生成图片，用 **Qwen Image 2.1** 编辑，再将图片接到 **MiniMax H3** 视频节点。视频由 Tela 在本机推理。可以单独使用其中一项功能，无需另装或启动 ComfyUI，本地生成无需 API 密钥。

> **开始前请阅读**　[《使用须知与免责声明》](#使用须知与免责声明)和[《模型下载与使用须知》](#模型下载与使用须知)。使用 AI 助手安装时，须先由您本人同意软件声明，下载模型前再单独确认所选文件及许可。不同意时，助手应停止相应操作。

> **第一次下载？** 打开 [Releases](https://github.com/coderxzh/Mise-Tela-Releases/releases/latest)，展开 **Assets**，只下载 `Mise-Tela-Setup-版本号.exe`。安装包不含模型。页面上的 Source code、更新清单、差量包和可选加速包均无需手动下载。

[![无限画布与 Agent 侧栏，展示角色、道具和视频节点](assets/screenshots/canvas.webp)](assets/screenshots/canvas.webp)

| 项目首页与生成历史 | 素材库与角色分类 |
| :---: | :---: |
| [![项目首页与生成历史](assets/screenshots/projects.webp)](assets/screenshots/projects.webp) | [![素材库与角色分类](assets/screenshots/library.webp)](assets/screenshots/library.webp) |
| **Qwen Image 2.1 多角度编辑** | **MiniMax H3 视频生成参数** |
| [![Qwen Image 2.1 多角度编辑](assets/screenshots/angles.webp)](assets/screenshots/angles.webp) | [![MiniMax H3 视频生成参数](assets/screenshots/video.webp)](assets/screenshots/video.webp) |

## 使用须知与免责声明

### 1　免费交流，严禁倒卖

Mise-Tela 是免费项目，仅供学习与交流。严禁倒卖本软件牟利，包括改名、重新打包后出售，或以付费下载、出售激活码等方式变相收费。

### 2　第三方模型许可

标准安装包不含模型权重，可按需从第三方模型社区下载。整合版随附部分第三方模型。请遵守各模型发布方的许可协议和使用条款。下载、使用、修改或分发模型，以及将生成内容用于商业用途前，请先确认相关许可。软件免费不代表第三方模型可免费使用或商用。

### 3　严禁生成和传播违规内容

禁止利用本软件生成、编辑或传播违法违规、淫秽色情、暴力血腥或涉及未成年人性剥削的内容。严禁利用 AI 实施诈骗、冒充他人、造谣、诽谤、骚扰，或制作、传播未经当事人同意的私密影像。

### 4　素材授权与内容自审

请确保您有权使用导入的素材。使用他人的肖像、声音或个人信息前，请依法取得必要授权。使用或发布作品前，请自行审核生成内容，核实事实及相关权利。发布时请按法律法规及平台要求标识 AI 生成合成内容，不得恶意删除、篡改或隐匿相关标识。

### 5　本地创作与数据隐私

运行环境和模型就绪后，您可以离线生成图片和视频。素材、提示词和作品均在您的电脑上处理。本地生成不会将这些内容上传至云端，开发者无法通过本软件查看您的本地创作内容。

标准安装版启动时会联网检查更新。下载更新、运行环境、引擎或模型文件也需要联网。这些操作不会上传您的创作内容。

如果您主动为智能助手或提示词优化配置并使用第三方在线服务，相关对话、提示词和参考图片等会按请求发送至您指定的服务商。请先确认您有权提供这些内容，并了解该服务商的隐私政策。

### 6　用户责任与免责范围

您应对自己生成、使用、发布或传播的内容依法承担相应责任。在法律允许的范围内，开发者不对因您违法、侵权或违反第三方模型许可而造成的损失承担责任。

### 7　同意与遵守

勾选同意并点击“同意并继续”，即表示您已阅读、理解并同意遵守以上全部条款。点击“不同意并退出”、按 Esc 或关闭本声明窗口，安装程序将退出，不会安装软件。

## 模型下载与使用须知

模型由第三方提供，下载时会连接模型仓库或镜像站。请遵守各模型的许可，商用、修改或转发前请确认已获授权。

禁止生成或传播违法、色情、暴力血腥等内容，禁止利用 AI 诈骗、冒充他人或侵犯他人权益。

请确保素材已获授权，自行审核生成内容，按规定标识 AI 生成内容，并依法对使用和发布行为负责。

> **下载前再确认**　请核对本次所选模型、来源及许可。软件弹出须知后，由您本人勾选并点击「同意并下载」。选择「不同意，返回」或关闭窗口不会开始下载。使用手动直链时也请先阅读并同意上述规则及对应许可。

## 让 AI Agent 协助安装

[安装 Skill 手册](skills/install-mise-tela/SKILL.md) · [模型直链](#模型下载) · [SHA-256 校验值](skills/install-mise-tela/SKILL.md#模型直链与校验)

把下面这段话发给能读取链接的外部 AI Agent 即可。支持本地 Skill 的工具也可以导入完整的 [install-mise-tela 文件夹](skills/install-mise-tela)，用 `$install-mise-tela` 调用。

> 请阅读 https://raw.githubusercontent.com/coderxzh/Mise-Tela-Releases/main/skills/install-mise-tela/SKILL.md 并帮我在 Windows 上安装 Mise-Tela。请先完整展示《使用须知与免责声明》，等我明确同意后再询问电脑配置并推荐模型。下载模型前请列出本次文件、来源、许可、大小和保存位置，展示《模型下载与使用须知》，等我另行同意。不要替我勾选。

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
2. 首次安装请阅读《使用须知与免责声明》。勾选同意后继续安装，拒绝或关闭声明窗口将退出安装。安装完成后启动 Mise-Tela。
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

1. 按[模型下载](#模型下载)中的 MiniMax H3 表格下载四个文件，保存到指定目录。1.1.39 及更早版本的内置下载地址可能不同，建议直接使用下表链接。若应用弹出《模型下载与使用须知》，请核对所选模型并阅读规则。勾选同意后点击「同意并下载」，返回或关闭则不下载。
2. 选择对应的 **Ref2VA** 主模型，展开「配套模型」，检查主模型、文本编码器、视频 VAE、音频 VAE 都已找到。显存预算先选「自动」。
3. 没有加速模型时，选择「不使用加速 LoRA」。点击 **启动 Tela**。新建项目，在画布添加「视频生成」节点。
4. 选 **16:9、480P、5 秒**，先关闭「高清」。无加速 LoRA 时请手动设置生成步数，例如 **20 步**。使用下方已识别的加速方案时可选「自动」。
5. 输入以下提示词，点击「生成」。第一次需要加载权重并建立缓存，通常耗时更长。完成后点击结果可查看生成耗时。

> 清晨的湖面泛着薄雾，一艘红色小船从左向右缓慢驶过，船尾泛起细小水波。镜头平稳跟随小船，远处山峰逐渐露出，伴随轻微的水声。

视频支持 480P、720P、900P、1080P 和 3–30 秒。多参考最多 9 张图片、3 段视频和 3 段音频，**总数不超过 12**。音视频每段 2–15 秒，视频、音频各自合计不超过 15 秒。参阅 [MiniMax H3 提示词指南](https://github.com/MiniMax-AI/MiniMax-H3/tree/main/skills/h3-prompt-writing)。
## 模型下载

仅列出原厂或项目团队发布的文件，包含团队转换的量化版。国内优先用魔搭。未列魔搭的四项优先用第三方 HF Mirror 镜像，失败再用同仓库的 Hugging Face 直链。每行只下载一次，请遵守各模型的许可。保存路径相对于模型根目录，默认为 `D:\Mise-Tela\models`。

### MiniMax H3 · 视频生成

主模型 H4、H8 二选一，再下载 HT、HV、HA。共四个文件。两种主模型均可用 HT，不必再下载另一份编码器。

| 文件 | 保存路径（相对 `models/`） | 下载 |
| --- | --- | --- |
| **H4** · H3 Ref2VA INT4<br>10.97 GiB | `diffusion_models/MiniMaxH3/minimax-h3-ref2va-int4.safetensors` | [HF Mirror](https://hf-mirror.com/sfumato-ai/MiniMax-H3-INT4/resolve/8d84e5ea06fcb341efb78478c2f5a947452f34d9/dit/minimax-h3-ref2va-int4.safetensors) · [Hugging Face](https://huggingface.co/sfumato-ai/MiniMax-H3-INT4/resolve/8d84e5ea06fcb341efb78478c2f5a947452f34d9/dit/minimax-h3-ref2va-int4.safetensors) |
| **H8** · H3 Ref2VA INT8<br>19.53 GiB | `diffusion_models/MiniMaxH3/minimax_h3_ref2va_pruned_int8_convrot.safetensors` | [魔搭](https://modelscope.cn/models/Comfy-Org/MiniMax-H3/resolve/master/diffusion_models/minimax_h3_ref2va_pruned_int8_convrot.safetensors) · [Hugging Face](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/diffusion_models/minimax_h3_ref2va_pruned_int8_convrot.safetensors) |
| **HT** · Qwen3-VL 32B INT4<br>13.71 GiB | `text_encoders/MiniMaxH3/qwen3vl_32b_minimax_h3_int4.safetensors` | [HF Mirror](https://hf-mirror.com/sfumato-ai/MiniMax-H3-INT4/resolve/main/text_encoders/qwen3vl_32b_minimax_h3_int4.safetensors) · [Hugging Face](https://huggingface.co/sfumato-ai/MiniMax-H3-INT4/resolve/main/text_encoders/qwen3vl_32b_minimax_h3_int4.safetensors) |
| **HV** · 视频 VAE<br>2.62 GiB | `vae/MiniMaxH3/minimax_h3_video_vae_int8_convrot.safetensors` | [魔搭](https://modelscope.cn/models/Comfy-Org/MiniMax-H3/resolve/master/vae/minimax_h3_video_vae_int8_convrot.safetensors) · [Hugging Face](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/vae/minimax_h3_video_vae_int8_convrot.safetensors) |
| **HA** · 音频 VAE<br>0.56 GiB | `vae/MiniMaxH3/minimax_h3_audio_vae_fp32.safetensors` | [魔搭](https://modelscope.cn/models/Comfy-Org/MiniMax-H3/resolve/master/vae/minimax_h3_audio_vae_fp32.safetensors) · [Hugging Face](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/vae/minimax_h3_audio_vae_fp32.safetensors) |

### 加速 LoRA · 可选

只选一个文件，在「加速方案」选择对应名称，步数选「自动」。创作 LoRA 放在上一级目录，单独设置强度。

| 文件 | 保存路径（相对 `models/`） | 下载 |
| --- | --- | --- |
| **L4** · Fusion Lite 4 步<br>0.76 GiB | `loras/MiniMaxH3/acceleration/minimax_h3_ref2v_turbo_fusion_4step_v1.0_lite_r32_pruned_comfyui.safetensors` | [魔搭](https://modelscope.cn/models/lightx2v/Minimax-H3-Turbo-Fusion/resolve/master/pruned/minimax_h3_ref2v_turbo_fusion_4step_v1.0_lite_r32_pruned_comfyui.safetensors) · [Hugging Face](https://huggingface.co/lightx2v/Minimax-H3-Turbo-Fusion/resolve/main/pruned/minimax_h3_ref2v_turbo_fusion_4step_v1.0_lite_r32_pruned_comfyui.safetensors) |
| **L8** · Fusion Lite 8 步<br>0.76 GiB | `loras/MiniMaxH3/acceleration/minimax_h3_ref2v_turbo_fusion_8step_v1.0_lite_r32_pruned_comfyui.safetensors` | [魔搭](https://modelscope.cn/models/lightx2v/Minimax-H3-Turbo-Fusion/resolve/master/pruned/minimax_h3_ref2v_turbo_fusion_8step_v1.0_lite_r32_pruned_comfyui.safetensors) · [Hugging Face](https://huggingface.co/lightx2v/Minimax-H3-Turbo-Fusion/resolve/main/pruned/minimax_h3_ref2v_turbo_fusion_8step_v1.0_lite_r32_pruned_comfyui.safetensors) |
| **P6** · Pika Flex 6 步<br>1.82 GiB | `loras/MiniMaxH3/acceleration/pika_h3_flex_ref2va_comfy_bf16.safetensors` | [魔搭](https://modelscope.cn/models/Pika-Labs/Pika-H3-Flex/resolve/master/comfy/loras/pika_h3_flex_ref2va_comfy_bf16.safetensors) · [Hugging Face](https://huggingface.co/Pika-Labs/Pika-H3-Flex/resolve/main/comfy/loras/pika_h3_flex_ref2va_comfy_bf16.safetensors) |
| **A4** · AnyFlow 2 4 步<br>2.59 GiB | `loras/MiniMaxH3/acceleration/anyflow2_h3_ref2va_33b_4step_bf16.safetensors` | [HF Mirror](https://hf-mirror.com/sfumato-ai/AnyFlow2-H3-safetensors/resolve/main/anyflow2_h3_ref2va_33b_4step_bf16.safetensors) · [Hugging Face](https://huggingface.co/sfumato-ai/AnyFlow2-H3-safetensors/resolve/main/anyflow2_h3_ref2va_33b_4step_bf16.safetensors) |

### MOSS Image · 文生图

标准版选 MS 或 MB，再加 MT、MV，建议 50 步。**8 步组合**用 MS + MT + MV + M8。M8 是 DiffSynth-Studio 的加速 LoRA，不能单独使用。仅当模型列表显示「MOSS INT8 + DiffSynth · 8 步」时选择该组合，无需再手动叠加 M8。旧版没有该选项时先用标准版。

| 文件 | 保存路径（相对 `models/`） | 下载 |
| --- | --- | --- |
| **MS** · SFT INT8<br>5.04 GiB | `diffusion_models/MOSS/moss_image_sft_int8_convrot.safetensors` | [魔搭](https://modelscope.cn/models/Comfy-Org/MOSS-Image/resolve/master/diffusion_models/moss_image_sft_int8_convrot.safetensors) · [Hugging Face](https://huggingface.co/Comfy-Org/MOSS-Image/resolve/main/diffusion_models/moss_image_sft_int8_convrot.safetensors) |
| **M8** · DiffSynth Turbo LoRA · 8 步<br>0.58 GiB | `loras/MOSS/acceleration/model-8steps.safetensors` | [魔搭](https://modelscope.cn/models/DiffSynth-Studio/MOSS-Image-SFT-TurboLoRA/resolve/master/model-8steps.safetensors) · [Hugging Face](https://huggingface.co/DiffSynth-Studio/MOSS-Image-SFT-TurboLoRA/resolve/main/model-8steps.safetensors) |
| **MB** · SFT BF16<br>9.47 GiB | `diffusion_models/MOSS/moss_image_sft_bf16.safetensors` | [魔搭](https://modelscope.cn/models/Comfy-Org/MOSS-Image/resolve/master/diffusion_models/moss_image_sft_bf16.safetensors) · [Hugging Face](https://huggingface.co/Comfy-Org/MOSS-Image/resolve/main/diffusion_models/moss_image_sft_bf16.safetensors) |
| **MT** · Qwen3.5 9B<br>9.08 GiB | `text_encoders/MOSS/qwen3.5_9b_int8_convrot.safetensors` | [魔搭](https://modelscope.cn/models/Comfy-Org/MOSS-Image/resolve/master/text_encoders/qwen3.5_9b_int8_convrot.safetensors) · [Hugging Face](https://huggingface.co/Comfy-Org/MOSS-Image/resolve/main/text_encoders/qwen3.5_9b_int8_convrot.safetensors) |
| **MV** · Flux2 VAE<br>0.31 GiB | `vae/MOSS/flux2-vae.safetensors` | [魔搭](https://modelscope.cn/models/Comfy-Org/MOSS-Image/resolve/master/vae/flux2-vae.safetensors) · [Hugging Face](https://huggingface.co/Comfy-Org/MOSS-Image/resolve/main/vae/flux2-vae.safetensors) |

### Qwen Image 2.1 · 图像编辑

QT、QS、QB 三选一，再下载 QE、QV。优先速度用 QT，想试标准版用 QS。

| 文件 | 保存路径（相对 `models/`） | 下载 |
| --- | --- | --- |
| **QT** · Turbo INT8<br>6.76 GiB | `diffusion_models/QwenImage2.1/qwen_image_2.1_turbo_int8_convrot.safetensors` | [魔搭](https://modelscope.cn/models/Comfy-Org/Qwen-Image-2.1/resolve/master/diffusion_models/qwen_image_2.1_turbo_int8_convrot.safetensors) · [Hugging Face](https://huggingface.co/Comfy-Org/Qwen-Image-2.1/resolve/main/diffusion_models/qwen_image_2.1_turbo_int8_convrot.safetensors) |
| **QS** · 标准 INT8<br>6.76 GiB | `diffusion_models/QwenImage2.1/qwen_image_2.1_int8_convrot.safetensors` | [魔搭](https://modelscope.cn/models/Comfy-Org/Qwen-Image-2.1/resolve/master/diffusion_models/qwen_image_2.1_int8_convrot.safetensors) · [Hugging Face](https://huggingface.co/Comfy-Org/Qwen-Image-2.1/resolve/main/diffusion_models/qwen_image_2.1_int8_convrot.safetensors) |
| **QB** · Turbo BF16<br>13.25 GiB | `diffusion_models/QwenImage2.1/qwen_image_2.1_turbo_bf16.safetensors` | [魔搭](https://modelscope.cn/models/Comfy-Org/Qwen-Image-2.1/resolve/master/diffusion_models/qwen_image_2.1_turbo_bf16.safetensors) · [Hugging Face](https://huggingface.co/Comfy-Org/Qwen-Image-2.1/resolve/main/diffusion_models/qwen_image_2.1_turbo_bf16.safetensors) |
| **QE** · Qwen3-VL 8B<br>8.71 GiB | `text_encoders/QwenImage2.1/qwen3vl_8b_int8_convrot.safetensors` | [魔搭](https://modelscope.cn/models/Comfy-Org/Qwen-Image-2.1/resolve/master/text_encoders/qwen3vl_8b_int8_convrot.safetensors) · [Hugging Face](https://huggingface.co/Comfy-Org/Qwen-Image-2.1/resolve/main/text_encoders/qwen3vl_8b_int8_convrot.safetensors) |
| **QV** · Qwen VAE<br>0.63 GiB | `vae/QwenImage2.1/qwen_image_2.1_vae_bf16.safetensors` | [魔搭](https://modelscope.cn/models/Comfy-Org/Qwen-Image-2.1/resolve/master/vae/qwen_image_2.1_vae_bf16.safetensors) · [Hugging Face](https://huggingface.co/Comfy-Org/Qwen-Image-2.1/resolve/main/vae/qwen_image_2.1_vae_bf16.safetensors) |

### 高清放大 · 可选

视频高清只需 HD，保存时去掉文件名中的 `_v1`。图片高清需要 SD 和 SV。请将 SD 从 `seedvr2_7b_fp16.safetensors` 改名为 `seedvr2_ema_7b_fp16.safetensors`，与 SV 放在同一个 SEEDVR2 文件夹。已有可用的高清模型可继续使用。

| 文件 | 保存路径（相对 `models/`） | 下载 |
| --- | --- | --- |
| **HD** · H3 潜空间放大<br>0.64 GiB | `latent_upscale_models/MiniMaxH3/minimax_h3_latent_upscaler_3d_bf16.safetensors` | [HF Mirror](https://hf-mirror.com/Comfy-Org/MiniMax-H3/resolve/main/latent_upscale_models/minimax_h3_latent_upscaler_3d_v1_bf16.safetensors) · [Hugging Face](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/latent_upscale_models/minimax_h3_latent_upscaler_3d_v1_bf16.safetensors) |
| **SD** · SeedVR2 7B FP16<br>15.35 GiB | `SEEDVR2/seedvr2_ema_7b_fp16.safetensors` | [魔搭](https://modelscope.cn/models/Comfy-Org/SeedVR2/resolve/master/diffusion_models/seedvr2_7b_fp16.safetensors) · [Hugging Face](https://huggingface.co/Comfy-Org/SeedVR2/resolve/main/diffusion_models/seedvr2_7b_fp16.safetensors) |
| **SV** · SeedVR2 VAE<br>0.47 GiB | `SEEDVR2/ema_vae_fp16.safetensors` | [魔搭](https://modelscope.cn/models/Comfy-Org/SeedVR2/resolve/master/vae/ema_vae_fp16.safetensors) · [Hugging Face](https://huggingface.co/Comfy-Org/SeedVR2/resolve/main/vae/ema_vae_fp16.safetensors) |

## 文生图与图像编辑

- **文生图**　在常规设置选好 MOSS 主模型，添加「图像生成」节点，输入描述，先试 1K、1 张，无需参考图。
- **图像编辑**　选择 Qwen Image 2.1，导入原图并连接到「图像编辑」节点，比例选「自动」，例如输入“把背景改为阴天的海边，保持人物、服装和构图不变”。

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
