---
name: install-mise-tela
description: 在 Windows x64 上安装、升级和配置 Mise-Tela。Install and configure Mise-Tela on Windows x64. 用于首次部署、按显存和内存选择 MiniMax H3 INT4 或 INT8、配置 Tela 和加速 LoRA、指导用户下载 MOSS SFT、配置 Qwen Image 2.1 与独立图片环境、检查缺件并验证画布生成。
---

# Mise-Tela 安装助手

使用用户的语言回答，界面操作保留中文按钮名。目标是完成用户选定的功能并验证一项真实输出。仅需方案时给出方案即可。安装包从[公开发布页](https://github.com/coderxzh/Mise-Tela-Releases/releases/latest)获取，无需开发工具。

## 先问配置，再给一套推荐

开场一次询问尚未提供的信息。若能读取本机，可提出代查并让用户核实。不要重复询问已知数据。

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

视频引擎为 Tela v0.6.1 Windows x64 cu128，预编译目标 SM 8.6、8.9、12.0，常见为 NVIDIA RTX 30/40/50。驱动应支持 CUDA 12.8 或更高。架构不匹配、仅有集显、查不到独显或硬件信息矛盾时先说明限制，确认后再决定是否继续视频分支。仅做图片可跳过 H3。

以下为保守建议，非官方最低配置，不能承诺不溢出。

- 显存不足 8 GiB 或 RAM 不足 16 GiB，先评估风险，暂停大文件下载。坚持尝试时只建议 INT4 最短片。
- 显存 8 至不足 16 GiB，或 RAM 16 至不足 32 GiB，建议 INT4。资源紧张或速度优先也优先 INT4。
- 显存至少 16 GiB、RAM 至少 32 GiB，画质优先推荐 INT8。16 GiB + 32 GiB 先做短片，内存紧张时用 INT4；16 GiB + 64 GiB 可优先 INT8。权重可分块调入，系统 RAM 与 SSD 卸载会增加耗时。
- 默认「自动 · 优先速度」预算最多为总显存减 512 MiB，驱动和实际空闲量会继续限制。不要尝试填满显存。

## 计算文件清单和授权范围

读取 [references/models.csv](references/models.csv)。如果用户只提供手册链接，读取[在线清单](https://raw.githubusercontent.com/coderxzh/Mise-Tela-Releases/main/skills/install-mise-tela/references/models.csv)。清单中的 path 相对于 models，url 是公开直链，bytes 和 sha256 用于校验。按下表选最少文件，排除已核对的本地副本。先说明选择理由、目标目录、缺件、下载量、峰值空间与下一步。大文件下载、运行安装器或更改环境前确认用户已授权对应动作；已有明确授权可直接继续。只请用户本人处理登录、许可和服务密钥。

| 功能 | 文件 ID | 选择规则 |
| --- | --- | --- |
| H3 视频 | H4 或 H8，另加 HT、HV、HA | 分别为主模型、32B 编码器、视频 VAE、音频 VAE。两种主模型共用后三份。约 27.9 或 36.4 GiB，建议数据盘留 60 或 75 GiB |
| 加速 LoRA | L4、L8、P6、A4 选一 | LightX2V Fusion Lite 4/8 步、Pika H3 Flex 6 步、AnyFlow 2 4 步。首选 L4，画布自动步数 |
| MOSS | MS 或 MB，另加 MT、MV | SFT INT8 或 BF16，9B 编码器和 Flux2 VAE。**由用户自行下载三项**，把具体直链、目标位置发给用户，继续其他可做工作 |
| Qwen 编辑 | QT、QS 或 QB 三选一，另加 QE、QV | 优先 Turbo INT8，标准 INT8 选 QS，Turbo BF16 选 QB，8B 编码器和 Qwen VAE |
| 视频高清 | HD | 仅按需，按 CSV 目标名去掉源文件的 _v1，须先核对该文件哈希 |
| 图片高清 | SD、SV | 同目录完整组合，应用自带的图片环境含所需插件 |

原始模型卡 [OpenMOSS SFT](https://huggingface.co/OpenMOSS-Team/MOSS-Image-SFT)、[Qwen Turbo](https://huggingface.co/Qwen/Qwen-Image-2.1-Turbo)、[MiniMax H3](https://huggingface.co/MiniMaxAI/MiniMax-H3) 用于核对授权和来源。配置请选清单中的兼容单文件。不能把分片、metadata.json、GGUF 或网页改名当作权重。

## 安装和目录

1. 检查已装版本和程序目录，合适则复用。需要安装或升级时，从[最新稳定版](https://github.com/coderxzh/Mise-Tela-Releases/releases/latest)选与标签版本一致的 `Mise-Tela-Setup-版本号.exe`。可从 [GitHub Release API](https://api.github.com/repos/coderxzh/Mise-Tela-Releases/releases/latest) 读取对应附件的 `size` 和 `digest`，用 `Get-FileHash -Algorithm SHA256 -LiteralPath $installer` 核对。校验失败时停止安装。不要下载源码归档、差量包或可选加速 ZIP 来代替安装器。
2. 升级前等队列完成，备份重要项目及设置并正常退出。1.1.36 及更早版本需用新版安装器覆盖原程序目录一次。1.1.37 起优先使用应用内更新。不要先卸载、降级或清空项目和模型目录。
3. 首次安装请用户选择可写的专用程序目录，如 `D:\Mise-Tela\app`，自行阅读并决定是否同意《使用须知与免责声明》。不得代为同意。拒绝则停止安装。数据根目录有 D 盘时为 `D:\Mise-Tela`，否则为 `%APPDATA%\Mise-Tela\Tela`。通过「设置 → 常规设置」读取实际项目目录和模型目录，勿直接改写应用配置。运行中有任务时先等队列清空，修改路径前再停止 Tela。
4. 默认根目录内 `models/diffusion_models`、`models/text_encoders`、`models/vae`、`models/loras` 各自包含 `MiniMaxH3`、`MOSS`、`QwenImage2.1`。加速文件在 `loras/MiniMaxH3/acceleration`，创作 LoRA 在各系列目录。自定义时从「模型目录 · 主模型与 LoRA」选择分类层；重映射 CSV 的主模型和 LoRA 前缀，编码器和 VAE 与 diffusion_models 同级。视频高清和 SEEDVR2 使用默认 models 下对应路径或已配置的 ComfyUI 同名路径。
5. 已授权手动下载时只下载选定缺件，采用临时 .part 文件，校验长度和 Get-FileHash SHA256 后再放入目标路径。不要覆盖用户的不同版本或移动原工作流文件。网络暂时中断最多重试两次。遇到需要登录、哈希不符或空间不足时暂停该项并汇报，保留已有好文件。不要将自动下载和手动下载同时写入同一路径。

## 按用户需求执行

**本地环境**　首次启动打开「配置本地环境 → 一键安装」。已完成时直接复用，中断后从「设置 → 常规设置 → 本地环境」继续。按需求也可单装图片或视频环境。完整环境建议预留 12 GiB，另计模型、缓存和成品。程序目录名为 `app` 时，`engines` 在它的同级，否则一般在程序目录内。下载优先国内线路，失败尝试其他来源。

**视频**　检查应用检测到 Tela、FFmpeg 和 FFprobe。缺少时点击「仅安装视频环境」，无需修改系统 PATH。引擎和模型分开安装。默认目录优先点「下载或校验 H3 INT4」或「下载或校验 H3 INT8」补齐标准组合；自定义目录用清单。已有其他受支持的编码器或 VAE 时，先以设置中已识别的文件为准。选中主模型，展开「配套模型」确认三项。打开「加速模型文件夹」放入所选 LoRA，在「加速方案」选择，勿重复叠加。Spark 是开关。自备 MiniMax Turbo FP16 没有已核实的公开地址，勿伪造或重命名 NF4。未使用预设时手动指定匹配步数。点「启动 Tela」并检查「运行中」。启动失败检查本机 18765 端口，不强制结束陌生进程。

**图片**　在「本地环境」检查图片推理状态，无需另装 ComfyUI。兼容设备会自动安装并验证 SageAttention 2.2 和 Triton，失败时回退 PyTorch。核对所选系列的主模型、编码器和 VAE，重新展开模型列表确认识别。首次加载与编译较慢。用户已有的外部环境可复用，不移动或删除原有文件。

**可选 LLM**　需要助手或提示词优化才配置。用户在「设置 → LLM」自行填地址和密钥，选择平台协议、获取模型并设为默认。提醒用户调用可能将内容发到所选平台并产生费用，不收集密钥。

## 验收并交接

在用户允许的测试范围内，新建独立测试项目，串行验证所选功能。视频先固定机位拍窗台绿叶，480P、3 秒、不启用高清。MOSS 先生成 1K 蓝色陶瓷杯，单张 50 步。Qwen 接一张已有蓝杯图片，原图比例、1K、Turbo 版 8 步或标准版默认步数，只改杯子颜色。用户未下载 MOSS 时不阻塞已具备条件的其他测试。资源不足先降低分辨率、缩短片长、关高清，必要时建议 INT4。

核对项目目录下 input 中的导入素材、output 中能播放或打开的结果。根目录的 cache、engines、downloads 由软件管理。最终报告硬件、所选模型、路径、校验、实际测试和待办，分别标注「已识别」「已生成」「待用户下载」「未测试」。没有界面控制时提供用户可执行的点击路径和成功标志，不声称已完成界面操作。
