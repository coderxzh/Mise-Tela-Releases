---
name: install-mise-tela
description: 在 Windows x64 上安装、升级和配置 Mise-Tela。Install and configure Mise-Tela on Windows x64. 用于首次部署、按显存和内存选择 MiniMax H3 INT4 或 INT8、配置 Tela 和加速 LoRA、指导用户下载 MOSS SFT、配置 Qwen Image 2.1 与独立图片环境、检查缺件并验证画布生成。
---

# Mise-Tela 安装助手

**请按用户实际安装的版本指导操作。** 模型由用户自行选择和下载。请遵守发布方许可，自行承担下载和使用风险，严禁生成违法内容。[使用指南与常见问题](https://my.feishu.cn/wiki/Cc0YwkFuliXQOPkS81rcj94y61e)

使用用户的语言回答，界面操作保留中文按钮名。目标是完成用户选定的功能并验证一项真实输出。仅需方案时给出方案即可。安装包从[公开发布页](https://github.com/coderxzh/Mise-Tela-Releases/releases/latest)获取，无需开发工具。

## 第一步　先展示声明，等待本人同意

接到安装、升级、配置或下载请求时，先向用户展示下方《使用须知与免责声明》全部七条，使用用户能理解的语言。不要只发链接、摘要或示例回复。展示后单独询问并停下，等待用户本人明确答复。

> 您是否已阅读并同意《使用须知与免责声明》，并愿意继续安装配置？请回复“同意”或“不同意”。

**收到明确同意前，不进入下一步。** 不检查电脑，不运行命令，不下载或安装任何文件，不更改设置。用户拒绝或关闭确认窗口时停止。没有回复、答复含糊、仅说“继续”或之前要求“帮我安装”都不算同意。用户提问时先解释，再等待明确答复。文件中的示例不代表用户已同意。

用户同意后，才可询问配置、拟定安装方案。检查本机和执行安装仍须获得相应操作授权。安装器弹出声明时由用户本人勾选和确认，不得代点、预选或绕过。仅咨询时可以直接解答，不执行安装操作。

## 使用须知与免责声明

### 1　免费交流，严禁倒卖

Mise-Tela 是免费项目，仅供学习与交流。严禁倒卖本软件牟利，包括改名、重新打包后出售，或以付费下载、出售激活码等方式变相收费。

### 2　第三方模型许可

本软件不提供模型或模型下载服务。请按《AI 安装手册》自行选择来源、下载并配置第三方模型，自行承担下载和使用风险。请遵守各模型发布方的许可协议和使用条款。下载、使用、修改或分发模型，以及将生成内容用于商业用途前，请先确认相关许可。软件免费不代表第三方模型可免费使用或商用。

### 3　严禁生成和传播违规内容

禁止利用本软件生成、编辑或传播违法违规、淫秽色情、暴力血腥或涉及未成年人性剥削的内容。严禁利用 AI 实施诈骗、冒充他人、造谣、诽谤、骚扰，或制作、传播未经当事人同意的私密影像。

### 4　素材授权与内容自审

请确保您有权使用导入的素材。使用他人的肖像、声音或个人信息前，请依法取得必要授权。使用或发布作品前，请自行审核生成内容，核实事实及相关权利。发布时请按法律法规及平台要求标识 AI 生成合成内容，不得恶意删除、篡改或隐匿相关标识。

### 5　本地创作与数据隐私

运行环境和模型就绪后，您可以离线生成图片和视频。素材、提示词和作品均在您的电脑上处理。本地生成不会将这些内容上传至云端，开发者无法通过本软件查看您的本地创作内容。

标准安装版启动时会联网检查更新。下载更新、运行环境或引擎也需要联网。这些操作不会上传您的创作内容。

如果您主动为智能助手或提示词优化配置并使用第三方在线服务，相关对话、提示词和参考图片等会按请求发送至您指定的服务商。请先确认您有权提供这些内容，并了解该服务商的隐私政策。

### 6　用户责任与免责范围

您应对自己生成、使用、发布或传播的内容依法承担相应责任。在法律允许的范围内，开发者不对因您违法、侵权或违反第三方模型许可而造成的损失承担责任。

### 7　同意与遵守

勾选同意并点击“同意并继续”，即表示您已阅读、理解并同意遵守以上全部条款。点击“不同意并退出”、按 Esc 或关闭本声明窗口，安装程序将退出，不会安装软件。

## 模型下载与使用须知

模型由第三方提供，下载时会连接模型仓库或镜像站。请遵守各模型的许可，商用、修改或转发前请确认已获授权。

禁止生成或传播违法、色情、暴力血腥等内容，禁止利用 AI 诈骗、冒充他人或侵犯他人权益。

请确保素材已获授权，自行审核生成内容，按规定标识 AI 生成内容，并依法对使用和发布行为负责。

## 下载模型前　单独确认本次清单

每次用户准备下载模型、LoRA、高清或风格控制文件时，先列出本批文件、发布方、来源、许可链接、预计下载量和保存目录，完整展示上方《模型下载与使用须知》，然后单独询问。

> 您是否已阅读并同意《模型下载与使用须知》和本次所选模型的许可，愿意自行下载并承担相应风险？

**等待用户本人明确同意后，提供清单和路径，由用户自行下载。** 不代替用户接受许可或下载权重。用户拒绝、未明确同意或授权不明时停止。变更清单或新增批次须重新确认。用户告知已下载后，按授权协助校验、放置和配置。

## 用户同意后　询问配置并推荐模型

一次询问尚未提供的配置信息。若能读取本机，可提出代查并让用户核实。不要重复询问已知数据。

> 想用视频、文生图、图像编辑还是高清？请告诉我 Windows 版本、独显型号、专用显存、系统内存、目标盘可用空间、已有 ComfyUI 或模型目录，以及更看重画质还是速度。不清楚的项目可以让我在目标电脑上只读检查。

先确认当前电脑就是安装目标。有授权时在 PowerShell 用以下只读命令，无法执行则指导用户从任务管理器「性能」查看。区分专用和共享显存，区分 RAM 总量与空闲量。多卡逐一列出，禁止相加。

```powershell
Get-CimInstance Win32_OperatingSystem | Select-Object Caption,OSArchitecture,TotalVisibleMemorySize,FreePhysicalMemory
Get-CimInstance Win32_ComputerSystem | Select-Object TotalPhysicalMemory
Get-PSDrive -PSProvider FileSystem | Select-Object Name,Free
Get-Command nvidia-smi,ffmpeg,ffprobe -ErrorAction SilentlyContinue
nvidia-smi --query-gpu=name,driver_version,memory.total,memory.free --format=csv
nvidia-smi
```

系统可见内存和可用内存单位为 KiB，TotalPhysicalMemory 和磁盘 Free 是字节，nvidia-smi 通常报告 MiB。用标称 RAM 容量选择档位，也看当前空闲量。不要将 32 GiB 机器因系统保留少量内存误判成 16 GiB。

视频引擎为 Tela Windows x64。新版按显卡和驱动选择经过验证的引擎包，优先走国内加速线路。官方预编译目标为 SM 8.6、8.9、12.0，常见为 NVIDIA RTX 30/40/50。R580 及以上优先 CUDA 13.4，R570–579 选择 CUDA 12.8。架构不匹配、仅有集显、查不到独显或硬件信息矛盾时先说明限制，确认后再决定是否继续视频分支。仅做图片可跳过 H3。

以下为保守建议，非官方最低配置，不能承诺不溢出。

- 显存不足 8 GiB 或 RAM 不足 16 GiB，先评估风险，暂停大文件下载。32B INT8 编码器约 25.28 GiB，系统内存不足时建议暂缓配置视频。
- 显存 8 至不足 16 GiB，或 RAM 16 至不足 32 GiB，建议 INT4。资源紧张或速度优先也优先 INT4。
- 显存至少 16 GiB、RAM 至少 32 GiB，画质优先推荐 INT8。16 GiB + 32 GiB 先做短片，内存紧张时用 INT4。16 GiB + 64 GiB 可优先 INT8。权重可分块调入，系统 RAM 与 SSD 卸载会增加耗时。
- 默认「自动 · 优先速度」预算最多为总显存减 512 MiB，驱动和实际空闲量会继续限制。不要尝试填满显存。

## 计算文件清单和授权范围

直接使用本手册末尾的「模型直链与校验」。每项路径均相对于模型根目录。优先用魔搭 ModelScope。没有魔搭地址时先用同仓库的第三方 HF Mirror 镜像，失败再用 Hugging Face 直链。不要替换为个人账号的转存。只使用公开链接，不向镜像转发登录凭据。下载后核对字节数和 SHA-256。按下表选最少文件，排除已核对的本地副本。先说明选择理由、目标目录、缺件、下载量、峰值空间与下一步。大文件下载、运行安装器或更改环境前确认用户已授权对应动作。操作授权不能代替本人对声明和本批模型许可的确认。只请用户本人处理登录、许可和服务密钥。

| 功能 | 文件 ID | 选择规则 |
| --- | --- | --- |
| H3 视频 | H4 或 H8，另加 HT、HV、HA | 分别为主模型、32B 编码器、视频 VAE、音频 VAE。两种主模型共用后三份。约 39.4 或 48.0 GiB，建议数据盘留 75 或 90 GiB |
| 加速 LoRA | L4、L8、P6、A4 选一 | LightX2V Fusion Lite 4/8 步、Pika H3 Flex 6 步、AnyFlow 2 4 步。首选 L4，画布自动步数 |
| MOSS | MS 或 MB，加 MT、MV。MS 可另加 M8 | **由用户自行下载**。提供直链和目标路径。标准版 50 步，8 步组合需 MS、MT、MV、M8 四份文件 |
| Qwen 编辑 | QT、QS 或 QB 三选一，另加 QE、QV | 优先 Turbo INT8，标准 INT8 选 QS，Turbo BF16 选 QB，8B 编码器和 Qwen VAE |
| 视频高清 | HD | 仅按需，按本手册的目标文件名保存，须先核对该文件哈希 |
| 图片高清 | SD、SV | 同目录放置，SD 按清单改名，应用图片环境含所需插件 |

原始模型卡 [OpenMOSS SFT](https://huggingface.co/OpenMOSS-Team/MOSS-Image-SFT)、[Qwen Turbo](https://huggingface.co/Qwen/Qwen-Image-2.1-Turbo)、[MiniMax H3](https://huggingface.co/MiniMaxAI/MiniMax-H3) 用于核对授权和来源。配置请选清单中的兼容单文件。不能把分片、metadata.json、GGUF 或网页改名当作权重。

## 安装和目录

1. 检查已装版本和程序目录，合适则复用。需要安装或升级时，从[最新稳定版](https://github.com/coderxzh/Mise-Tela-Releases/releases/latest)选与标签版本一致的 `Mise-Tela-Setup-版本号.exe`。可从 [GitHub Release API](https://api.github.com/repos/coderxzh/Mise-Tela-Releases/releases/latest) 读取对应附件的 `size` 和 `digest`，用 `Get-FileHash -Algorithm SHA256 -LiteralPath $installer` 核对。校验失败时停止安装。不要下载源码归档、差量包或可选加速 ZIP 来代替安装器。
2. 升级前等队列完成，备份重要项目及设置并正常退出。1.1.36 及更早版本需用新版安装器覆盖原程序目录一次。1.1.37 起优先使用应用内更新。不要先卸载、降级或清空项目和模型目录。
3. 首次安装请用户选择可写的专用程序目录，如 `D:\Mise-Tela\app`，自行阅读并决定是否同意《使用须知与免责声明》。拒绝或关闭声明时停止安装。数据根目录有 D 盘时为 `D:\Mise-Tela`，否则为 `%APPDATA%\Mise-Tela\Tela`。通过「设置 → 常规设置」读取实际项目目录和模型目录，勿直接改写应用配置。运行中有任务时先等队列清空，修改路径前再停止 Tela。
4. 默认根目录内 `models/diffusion_models`、`models/text_encoders`、`models/vae`、`models/loras` 各自包含 `MiniMaxH3`、`MOSS`、`QwenImage2.1`。加速文件在 `loras/MiniMaxH3/acceleration`，创作 LoRA 在各系列目录。自定义时从「模型目录 · 主模型与 LoRA」选择分类层。重映射手册中的主模型和 LoRA 前缀，编码器和 VAE 与 diffusion_models 同级。视频高清和 SEEDVR2 使用默认 models 下对应路径或已配置的 ComfyUI 同名路径。
5. 用户自行下载后，检查文件大小和 Get-FileHash SHA256。遇到临时文件、哈希不符、许可不明或空间不足，停止配置该项并告知用户。不要覆盖或移动已在使用的其他模型。

## 按用户需求执行

**本地环境**　首次启动打开「配置本地环境 → 一键安装」。已完成时直接复用，中断后从「设置 → 常规设置 → 本地环境」继续。按需求也可单装图片或视频环境。完整环境建议预留 12 GiB，另计模型、缓存和成品。程序目录名为 `app` 时，`engines` 在它的同级，否则一般在程序目录内。下载优先国内线路，失败尝试其他来源。

**视频**　检查应用检测到 Tela、FFmpeg 和 FFprobe。缺少时点击「仅安装视频环境」，无需修改系统 PATH。引擎和模型分开安装。由用户按本手册自行准备模型。两种 H3 主模型均优先使用 HT（INT8）。已有其他受支持的编码器或 VAE 时，先以设置中已识别的文件为准。可将主模型目录指向 ComfyUI 的 models 文件夹，无需更换图片运行环境。选中主模型，展开「配套模型」确认三项必需文件，自动匹配不正确时手动选择。先检查启动提示中列出的缺失文件和格式问题，高清放大模型仅在需要放大时配置。打开「加速模型文件夹」放入所选 LoRA，在「加速方案」选择，勿重复叠加。Spark 是开关。自备 MiniMax Turbo FP16 没有已核实的公开地址，勿伪造或重命名 NF4。未使用预设时手动指定匹配步数。点「启动 Tela」并检查「运行中」。启动失败检查本机 18765 端口，不强制结束陌生进程。

**图片**　在「本地环境」检查图片推理状态，无需另装 ComfyUI。兼容设备会自动安装并验证 SageAttention 2.2 和 Triton，失败时回退 PyTorch。核对所选系列的主模型、编码器和 VAE，重新展开模型列表确认识别。首次加载与编译较慢。用户已有的外部环境可复用，不移动或删除原有文件。

**可选 LLM**　需要助手或提示词优化才配置。用户在「设置 → LLM」自行填地址和密钥，选择平台协议、获取模型并设为默认。提醒用户调用可能将内容发到所选平台并产生费用，不收集密钥。

## 验收并交接

在用户允许的测试范围内，新建独立测试项目，串行验证所选功能。视频先固定机位拍窗台绿叶，480P、3 秒、不启用高清。MOSS 先生成 1K 蓝色陶瓷杯，单张，标准版 50 步，MS 搭配 M8 时选 8 步组合。Qwen 接一张已有蓝杯图片，原图比例、1K、Turbo 版 8 步或标准版默认步数，只改杯子颜色。用户未下载 MOSS 时不阻塞已具备条件的其他测试。资源不足先降低分辨率、缩短片长、关高清，必要时建议 INT4。

核对项目目录下 input 中的导入素材、output 中能播放或打开的结果。根目录的 cache、engines、downloads 由软件管理。最终报告硬件、所选模型、路径、校验、实际测试和待办，分别标注「已识别」「已生成」「待用户下载」「未测试」。没有界面控制时提供用户可执行的点击路径和成功标志，不声称已完成界面操作。

## 模型直链与校验

下载前点击对应仓库的模型卡，查阅许可及上游授权。直链中从域名到仓库名的部分即为模型卡地址，去掉从 `/resolve/` 开始的路径。HF Mirror 对应的模型卡请查看同名 Hugging Face 原仓库。

仅列出原厂或项目团队发布的文件，包含团队转换的量化版。国内优先用魔搭。未列魔搭的文件优先用第三方 HF Mirror 镜像，失败再用同仓库的 Hugging Face 直链。每行只下载一次，请遵守各模型的许可。按下方路径保存，核对大小和 SHA-256 后再加载。

### MiniMax H3 · 视频生成

主模型 H4、H8 二选一，再下载 HT、HV、HA。共四个文件。两种主模型均可用 HT，不必再下载另一份编码器。

**H4　H3 Ref2VA INT4**　[HF Mirror](https://hf-mirror.com/sfumato-ai/MiniMax-H3-INT4/resolve/8d84e5ea06fcb341efb78478c2f5a947452f34d9/dit/minimax-h3-ref2va-int4.safetensors) · [Hugging Face](https://huggingface.co/sfumato-ai/MiniMax-H3-INT4/resolve/8d84e5ea06fcb341efb78478c2f5a947452f34d9/dit/minimax-h3-ref2va-int4.safetensors)

- 保存为 `diffusion_models/MiniMaxH3/minimax-h3-ref2va-int4.safetensors`
- 文件大小 11773627872 字节，SHA-256 为 `f058e417066074ff6d523c7ccfc839a5766b7721a78629d539b4881b71acff17`

**H8　H3 Ref2VA INT8**　[魔搭](https://modelscope.cn/models/Comfy-Org/MiniMax-H3/resolve/master/diffusion_models/minimax_h3_ref2va_pruned_int8_convrot.safetensors) · [Hugging Face](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/diffusion_models/minimax_h3_ref2va_pruned_int8_convrot.safetensors)

- 保存为 `diffusion_models/MiniMaxH3/minimax_h3_ref2va_pruned_int8_convrot.safetensors`
- 文件大小 20970379616 字节，SHA-256 为 `9255f52b6677845ad238f20dfaafa94727053694127ab7f255c048f0f9365779`

**HT　Qwen3-VL 32B INT8 ConvRot**　[魔搭](https://modelscope.cn/models/Comfy-Org/MiniMax-H3/resolve/master/text_encoders/qwen3vl_32b_minimax_h3_int8_convrot.safetensors) · [Hugging Face](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/text_encoders/qwen3vl_32b_minimax_h3_int8_convrot.safetensors)

- 保存为 `text_encoders/MiniMaxH3/qwen3vl_32b_minimax_h3_int8_convrot.safetensors`
- 文件大小 27141342152 字节，SHA-256 为 `bc2ced0fbea64757fa9acddccfc0b3f4819d1dcf1da6c124d690d368be283923`

**HV　视频 VAE**　[魔搭](https://modelscope.cn/models/Comfy-Org/MiniMax-H3/resolve/master/vae/minimax_h3_video_vae_int8_convrot.safetensors) · [Hugging Face](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/vae/minimax_h3_video_vae_int8_convrot.safetensors)

- 保存为 `vae/MiniMaxH3/minimax_h3_video_vae_int8_convrot.safetensors`
- 文件大小 2811065184 字节，SHA-256 为 `52a2c8c73583c86e4f41cdcce3a6ad0ea562987bc0bf3d60a0cef5f5c8e60c0e`

**HA　音频 VAE**　[魔搭](https://modelscope.cn/models/Comfy-Org/MiniMax-H3/resolve/master/vae/minimax_h3_audio_vae_fp32.safetensors) · [Hugging Face](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/vae/minimax_h3_audio_vae_fp32.safetensors)

- 保存为 `vae/MiniMaxH3/minimax_h3_audio_vae_fp32.safetensors`
- 文件大小 605254808 字节，SHA-256 为 `8e505d95dd1561d47abd43d4238fd40d9bb1ae9e147ed0a4cba778d76ae4db48`

### 加速 LoRA · 可选

只选一个文件，在「加速方案」选择对应名称，步数选「自动」。创作 LoRA 放在上一级目录，单独设置强度。

**L4　Fusion Lite 4 步**　[魔搭](https://modelscope.cn/models/lightx2v/Minimax-H3-Turbo-Fusion/resolve/master/pruned/minimax_h3_ref2v_turbo_fusion_4step_v1.0_lite_r32_pruned_comfyui.safetensors) · [Hugging Face](https://huggingface.co/lightx2v/Minimax-H3-Turbo-Fusion/resolve/main/pruned/minimax_h3_ref2v_turbo_fusion_4step_v1.0_lite_r32_pruned_comfyui.safetensors)

- 保存为 `loras/MiniMaxH3/acceleration/minimax_h3_ref2v_turbo_fusion_4step_v1.0_lite_r32_pruned_comfyui.safetensors`
- 文件大小 818925468 字节，SHA-256 为 `fc088567ba9452137a3d91007b92aa2e045bfe79325f881f8da50d74a620df81`

**L8　Fusion Lite 8 步**　[魔搭](https://modelscope.cn/models/lightx2v/Minimax-H3-Turbo-Fusion/resolve/master/pruned/minimax_h3_ref2v_turbo_fusion_8step_v1.0_lite_r32_pruned_comfyui.safetensors) · [Hugging Face](https://huggingface.co/lightx2v/Minimax-H3-Turbo-Fusion/resolve/main/pruned/minimax_h3_ref2v_turbo_fusion_8step_v1.0_lite_r32_pruned_comfyui.safetensors)

- 保存为 `loras/MiniMaxH3/acceleration/minimax_h3_ref2v_turbo_fusion_8step_v1.0_lite_r32_pruned_comfyui.safetensors`
- 文件大小 818925468 字节，SHA-256 为 `425d1c1c105effdb04c360a235710d36e6cf0680b51d40c132d48f8ad422ef72`

**P6　Pika Flex 6 步**　[魔搭](https://modelscope.cn/models/Pika-Labs/Pika-H3-Flex/resolve/master/comfy/loras/pika_h3_flex_ref2va_comfy_bf16.safetensors) · [Hugging Face](https://huggingface.co/Pika-Labs/Pika-H3-Flex/resolve/main/comfy/loras/pika_h3_flex_ref2va_comfy_bf16.safetensors)

- 保存为 `loras/MiniMaxH3/acceleration/pika_h3_flex_ref2va_comfy_bf16.safetensors`
- 文件大小 1956172176 字节，SHA-256 为 `e4d058fbd027377b925a0ee607b514ddd9037873fee3afa05d73b302e6f7f8e1`

**A4　AnyFlow 2 4 步**　[HF Mirror](https://hf-mirror.com/sfumato-ai/AnyFlow2-H3-safetensors/resolve/main/anyflow2_h3_ref2va_33b_4step_bf16.safetensors) · [Hugging Face](https://huggingface.co/sfumato-ai/AnyFlow2-H3-safetensors/resolve/main/anyflow2_h3_ref2va_33b_4step_bf16.safetensors)

- 保存为 `loras/MiniMaxH3/acceleration/anyflow2_h3_ref2va_33b_4step_bf16.safetensors`
- 文件大小 2781163424 字节，SHA-256 为 `edd7064a18d9d491be483fae8474800cd3d9a60ef6295c9b2d46493448251262`

### MOSS Image · 文生图

标准版选 MS 或 MB，再加 MT、MV，建议 50 步。**8 步组合**用 MS + MT + MV + M8。M8 是 DiffSynth-Studio 的加速 LoRA，不能单独使用。仅当模型列表显示「MOSS INT8 + DiffSynth · 8 步」时选择该组合，无需再手动叠加 M8。旧版没有该选项时先用标准版。

**MS　SFT INT8**　[魔搭](https://modelscope.cn/models/Comfy-Org/MOSS-Image/resolve/master/diffusion_models/moss_image_sft_int8_convrot.safetensors) · [Hugging Face](https://huggingface.co/Comfy-Org/MOSS-Image/resolve/main/diffusion_models/moss_image_sft_int8_convrot.safetensors)

- 保存为 `diffusion_models/MOSS/moss_image_sft_int8_convrot.safetensors`
- 文件大小 5413698958 字节，SHA-256 为 `b4d1475bc7eeffd7b809e82ea13a1fba1fb85c4e18365af3813722faa5c0fe4f`

**M8　DiffSynth Turbo LoRA · 8 步**　[魔搭](https://modelscope.cn/models/DiffSynth-Studio/MOSS-Image-SFT-TurboLoRA/resolve/master/model-8steps.safetensors) · [Hugging Face](https://huggingface.co/DiffSynth-Studio/MOSS-Image-SFT-TurboLoRA/resolve/main/model-8steps.safetensors)

- 保存为 `loras/MOSS/acceleration/model-8steps.safetensors`
- 文件大小 621341400 字节，SHA-256 为 `25d6f03ea6305e015a601be75a3f3484c5fc969a092ed793eb960ba396ac3450`

**MB　SFT BF16**　[魔搭](https://modelscope.cn/models/Comfy-Org/MOSS-Image/resolve/master/diffusion_models/moss_image_sft_bf16.safetensors) · [Hugging Face](https://huggingface.co/Comfy-Org/MOSS-Image/resolve/main/diffusion_models/moss_image_sft_bf16.safetensors)

- 保存为 `diffusion_models/MOSS/moss_image_sft_bf16.safetensors`
- 文件大小 10164655808 字节，SHA-256 为 `f96738d8116d78b7316b57c663d8c98591ddafab7488f48e3099b7655e34ab6f`

**MT　Qwen3.5 9B**　[魔搭](https://modelscope.cn/models/Comfy-Org/MOSS-Image/resolve/master/text_encoders/qwen3.5_9b_int8_convrot.safetensors) · [Hugging Face](https://huggingface.co/Comfy-Org/MOSS-Image/resolve/main/text_encoders/qwen3.5_9b_int8_convrot.safetensors)

- 保存为 `text_encoders/MOSS/qwen3.5_9b_int8_convrot.safetensors`
- 文件大小 9748121532 字节，SHA-256 为 `32e3787472f708fa5f83624acbf5ef23f7fc89c439e05065ea57cfe5a97f025a`

**MV　Flux2 VAE**　[魔搭](https://modelscope.cn/models/Comfy-Org/MOSS-Image/resolve/master/vae/flux2-vae.safetensors) · [Hugging Face](https://huggingface.co/Comfy-Org/MOSS-Image/resolve/main/vae/flux2-vae.safetensors)

- 保存为 `vae/MOSS/flux2-vae.safetensors`
- 文件大小 336211292 字节，SHA-256 为 `868fe7b343cc8f3a19dbcfcafbc3d5f888802be3f89bd81b65b3621a066ce8f3`

### Qwen Image 2.1 · 图像编辑

QT、QS、QB 三选一，再下载 QE、QV。优先速度用 QT，想试标准版用 QS。

**QT　Turbo INT8**　[魔搭](https://modelscope.cn/models/Comfy-Org/Qwen-Image-2.1/resolve/master/diffusion_models/qwen_image_2.1_turbo_int8_convrot.safetensors) · [Hugging Face](https://huggingface.co/Comfy-Org/Qwen-Image-2.1/resolve/main/diffusion_models/qwen_image_2.1_turbo_int8_convrot.safetensors)

- 保存为 `diffusion_models/QwenImage2.1/qwen_image_2.1_turbo_int8_convrot.safetensors`
- 文件大小 7256787829 字节，SHA-256 为 `8144a0182964aa8403ad6dbc011db837304167d235161b9aabaa8532e967314c`

**QS　标准 INT8**　[魔搭](https://modelscope.cn/models/Comfy-Org/Qwen-Image-2.1/resolve/master/diffusion_models/qwen_image_2.1_int8_convrot.safetensors) · [Hugging Face](https://huggingface.co/Comfy-Org/Qwen-Image-2.1/resolve/main/diffusion_models/qwen_image_2.1_int8_convrot.safetensors)

- 保存为 `diffusion_models/QwenImage2.1/qwen_image_2.1_int8_convrot.safetensors`
- 文件大小 7256783064 字节，SHA-256 为 `cb74113cb03faecd79611b01fd7fd642f0aa60d6f0b95086abee214d75eaa57d`

**QB　Turbo BF16**　[魔搭](https://modelscope.cn/models/Comfy-Org/Qwen-Image-2.1/resolve/master/diffusion_models/qwen_image_2.1_turbo_bf16.safetensors) · [Hugging Face](https://huggingface.co/Comfy-Org/Qwen-Image-2.1/resolve/main/diffusion_models/qwen_image_2.1_turbo_bf16.safetensors)

- 保存为 `diffusion_models/QwenImage2.1/qwen_image_2.1_turbo_bf16.safetensors`
- 文件大小 14230280616 字节，SHA-256 为 `8b74237a7f505773e2c66726fa696444b4c704585c93a347cff9044937f7914a`

**QE　Qwen3-VL 8B**　[魔搭](https://modelscope.cn/models/Comfy-Org/Qwen-Image-2.1/resolve/master/text_encoders/qwen3vl_8b_int8_convrot.safetensors) · [Hugging Face](https://huggingface.co/Comfy-Org/Qwen-Image-2.1/resolve/main/text_encoders/qwen3vl_8b_int8_convrot.safetensors)

- 保存为 `text_encoders/QwenImage2.1/qwen3vl_8b_int8_convrot.safetensors`
- 文件大小 9350798360 字节，SHA-256 为 `8bfd0f6e12abf2d2d697ecc888e5e90b0d6741d6708f05799f53afa560452e8f`

**QV　Qwen VAE**　[魔搭](https://modelscope.cn/models/Comfy-Org/Qwen-Image-2.1/resolve/master/vae/qwen_image_2.1_vae_bf16.safetensors) · [Hugging Face](https://huggingface.co/Comfy-Org/Qwen-Image-2.1/resolve/main/vae/qwen_image_2.1_vae_bf16.safetensors)

- 保存为 `vae/QwenImage2.1/qwen_image_2.1_vae_bf16.safetensors`
- 文件大小 675509688 字节，SHA-256 为 `bb21f7473051e1ac368515dd3f2e15cd44d7a11748ee8823e1ddca3e4876b7c9`

### 高清放大 · 可选

视频高清只需 HD，保存时去掉文件名中的 `_v1`。图片高清需要 SD 和 SV。请将 SD 从 `seedvr2_7b_fp16.safetensors` 改名为 `seedvr2_ema_7b_fp16.safetensors`，与 SV 放在同一个 SEEDVR2 文件夹。已有可用的高清模型可继续使用。

**HD　H3 潜空间放大**　[HF Mirror](https://hf-mirror.com/Comfy-Org/MiniMax-H3/resolve/main/latent_upscale_models/minimax_h3_latent_upscaler_3d_v1_bf16.safetensors) · [Hugging Face](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/latent_upscale_models/minimax_h3_latent_upscaler_3d_v1_bf16.safetensors)

- 保存为 `latent_upscale_models/MiniMaxH3/minimax_h3_latent_upscaler_3d_bf16.safetensors`
- 文件大小 690592992 字节，SHA-256 为 `4f57821f5837f32f7142b67d815606dbd7550f194e5c769f7d6c3f83b146a5e6`

**SD　SeedVR2 7B FP16**　[魔搭](https://modelscope.cn/models/Comfy-Org/SeedVR2/resolve/master/diffusion_models/seedvr2_7b_fp16.safetensors) · [Hugging Face](https://huggingface.co/Comfy-Org/SeedVR2/resolve/main/diffusion_models/seedvr2_7b_fp16.safetensors)

- 保存为 `SEEDVR2/seedvr2_ema_7b_fp16.safetensors`
- 文件大小 16480583960 字节，SHA-256 为 `2742ca6fee63bc5cc1773f426dd4b07b78cad27f51c9ea5cd42b035e6b592252`

**SV　SeedVR2 VAE**　[魔搭](https://modelscope.cn/models/Comfy-Org/SeedVR2/resolve/master/vae/ema_vae_fp16.safetensors) · [Hugging Face](https://huggingface.co/Comfy-Org/SeedVR2/resolve/main/vae/ema_vae_fp16.safetensors)

- 保存为 `SEEDVR2/ema_vae_fp16.safetensors`
- 文件大小 501324814 字节，SHA-256 为 `20678548f420d98d26f11442d3528f8b8c94e57ee046ef93dbb7633da8612ca1`

### H3 运动与情绪控制文件 · 可选

请先查看 [MATLOWAI / H3-Dials](https://huggingface.co/MATLOWAI/H3-Dials) 的使用条件。按需自行下载，将文件直接放入 `models/dials/`，不保留仓库的子目录。回到「运动与情绪」点击「重新检测」。

- 冻结 / 疾冲　h3_motion.safetensors　[魔搭](https://modelscope.cn/models/MATLOWAI/H3-Dials/resolve/master/dials/h3_motion.safetensors) · [Hugging Face](https://huggingface.co/MATLOWAI/H3-Dials/resolve/main/dials/h3_motion.safetensors)　14192 字节，SHA-256 `e9f1f4812f6868c3d3fc73936d7283b1dae00f8cdc06cb55a89f317c155f4392`

- 温柔 / 冷酷　h3_evil_cold.safetensors　[魔搭](https://modelscope.cn/models/MATLOWAI/H3-Dials/resolve/master/dials/h3_evil_cold.safetensors) · [Hugging Face](https://huggingface.co/MATLOWAI/H3-Dials/resolve/main/dials/h3_evil_cold.safetensors)　15176 字节，SHA-256 `e41b279fc8748a631223be59a2c1c3f4513bf2f942ebb44b1c522b8ddeb36737`

- 冷静 / 癫狂　h3_evil_unhinged.safetensors　[魔搭](https://modelscope.cn/models/MATLOWAI/H3-Dials/resolve/master/dials/h3_evil_unhinged.safetensors) · [Hugging Face](https://huggingface.co/MATLOWAI/H3-Dials/resolve/main/dials/h3_evil_unhinged.safetensors)　14704 字节，SHA-256 `63ea3a05c3186d8ffd3880b0ed87c92c34bbbfaa4672be3718a3ac8fc5f51cf3`

- 端庄 / 俏皮　h3_evil_impish.safetensors　[魔搭](https://modelscope.cn/models/MATLOWAI/H3-Dials/resolve/master/dials/h3_evil_impish.safetensors) · [Hugging Face](https://huggingface.co/MATLOWAI/H3-Dials/resolve/main/dials/h3_evil_impish.safetensors)　14840 字节，SHA-256 `06438522bfe08d37de07cdfcdcb18cfd7e3992af2d0185996cad9070eb866d8b`

- 真诚 / 魅惑　h3_evil_seductive.safetensors　[魔搭](https://modelscope.cn/models/MATLOWAI/H3-Dials/resolve/master/dials/h3_evil_seductive.safetensors) · [Hugging Face](https://huggingface.co/MATLOWAI/H3-Dials/resolve/main/dials/h3_evil_seductive.safetensors)　15048 字节，SHA-256 `87355861908ed7e786825f28e49b0c49477f6b8dcf5e3181a7b8f18058ac7513`

- 平静 / 压迫　h3_evil_dread.safetensors　[魔搭](https://modelscope.cn/models/MATLOWAI/H3-Dials/resolve/master/dials/h3_evil_dread.safetensors) · [Hugging Face](https://huggingface.co/MATLOWAI/H3-Dials/resolve/main/dials/h3_evil_dread.safetensors)　14904 字节，SHA-256 `ff73015845d64ddd964368c12af33f6867b2dad2f3df0f83c848da04fbfd0637`

- 无风 / 风暴　h3_storm.safetensors　[魔搭](https://modelscope.cn/models/MATLOWAI/H3-Dials/resolve/master/dials/h3_storm.safetensors) · [Hugging Face](https://huggingface.co/MATLOWAI/H3-Dials/resolve/main/dials/h3_storm.safetensors)　14960 字节，SHA-256 `91b7e8a1c7f9a610deb0dec83515be06e4583fb2bd3a42fbb34f9f9b11067cef`

- 平光 / 戏剧光　h3_dramatic_light.safetensors　[魔搭](https://modelscope.cn/models/MATLOWAI/H3-Dials/resolve/master/dials/h3_dramatic_light.safetensors) · [Hugging Face](https://huggingface.co/MATLOWAI/H3-Dials/resolve/main/dials/h3_dramatic_light.safetensors)　17288 字节，SHA-256 `1ab2db524eb640f238fc5b51db24fd45c6710be369ef92e3a0878dc9c028c80f`

- 鲜明现实 / 朦胧回忆　h3_x_memory_present.safetensors　[魔搭](https://modelscope.cn/models/MATLOWAI/H3-Dials/resolve/master/dials/experimental/h3_x_memory_present.safetensors) · [Hugging Face](https://huggingface.co/MATLOWAI/H3-Dials/resolve/main/dials/experimental/h3_x_memory_present.safetensors)　16928 字节，SHA-256 `0e420bad22e53a158e2fd18e83810adda69638398850575c3e695d099075432a`
