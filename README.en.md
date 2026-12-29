# Mise-Tela · An infinite canvas for local AI

[简体中文](README.md) · **English**　|　[Download for Windows x64](https://github.com/coderxzh/Mise-Tela-Releases/releases/latest) · [AI setup](#setup-with-an-ai-agent) · [Installation](#installation-and-upgrades) · [First video](#generate-your-first-video) · [Image models](#create-and-edit-images) · [Troubleshooting](#troubleshooting)

Create an image with **MOSS Image**, edit it with **Qwen Image 2.1**, then connect it to a **MiniMax H3** video node on the same canvas. Tela runs video inference on your PC. You can set up just the features you need. Local generation requires no API key or separate ComfyUI installation.

> **First download?** Open the [latest release](https://github.com/coderxzh/Mise-Tela-Releases/releases/latest), expand **Assets**, and download only `Mise-Tela-Setup-<version>.exe`. Model weights are separate. You can skip the source archives, update manifest, delta packages and optional accelerator archive.

[![The infinite canvas and Agent sidebar with character and prop references](assets/screenshots/canvas.webp)](assets/screenshots/canvas.webp)

| Recent projects and generation history | Asset library |
| :---: | :---: |
| [![Recent projects and generation history](assets/screenshots/projects.webp)](assets/screenshots/projects.webp) | [![Asset library](assets/screenshots/library.webp)](assets/screenshots/library.webp) |
| **Qwen Image 2.1 angle controls** | **MiniMax H3 video settings** |
| [![Qwen Image 2.1 angle controls](assets/screenshots/angles.webp)](assets/screenshots/angles.webp) | [![MiniMax H3 video settings](assets/screenshots/video.webp)](assets/screenshots/video.webp) |

## Setup with an AI agent

[Installation skill](skills/install-mise-tela/SKILL.md) · [Model downloads and SHA-256 checksums](skills/install-mise-tela/references/models.csv)

For an external agent that can read links, paste the request below. The guide is written in Chinese and asks the agent to respond in your language. If your agent supports local skills, import the complete [install-mise-tela folder](skills/install-mise-tela) and invoke `$install-mise-tela`.

> Read https://raw.githubusercontent.com/coderxzh/Mise-Tela-Releases/main/skills/install-mise-tela/SKILL.md and its model list. Help me set up Mise-Tela on Windows. Check my VRAM, system RAM and free disk space first. Recommend one H3 variant and list missing files, download size and destination folders. Wait for my approval before downloading or installing.

## Installation and upgrades

### 1. Check your PC

- **System** — Windows x64 and a CUDA-capable NVIDIA GPU for local inference. Update the graphics driver first.
- **Storage** — Use an SSD if possible. Reserve about 12 GiB for the runtime alone. Allow tens of gigabytes more for models, caches and output. Check both drives if the app and models are on different drives.
- **Memory** — Press `Ctrl + Shift + Esc` to open Task Manager. Under Performance, open GPU and check **Dedicated GPU memory**. Check system RAM under Memory. Shared GPU memory does not count as dedicated VRAM.

| Hardware | Suggested starting point |
| --- | --- |
| Limited VRAM or unsure | H3 INT4, automatic VRAM budget, 480P, 5 seconds, upscaling off |
| For example, 16 GiB of VRAM with plenty of free RAM and disk space | Try H3 INT8. Test a short clip before increasing resolution or duration |

INT4 uses less memory. INT8 generally retains more precision. Start with one set. Actual requirements depend on the driver, available memory, references and output size.

### 2. Install the app

1. Run the EXE. Choose a dedicated writable program folder such as `D:\Mise-Tela\app` on any suitable drive. Avoid using a drive root or a project folder.
2. Read the terms (使用须知与免责声明). If you agree, accept them, finish installation and launch Mise-Tela.
3. In **Set up local environment** (配置本地环境), select **One-click install** (一键安装). The app detects existing components and downloads missing ones. It tries mirrors in China first and falls back to other sources.
4. Check the result in **Settings → General → Local environment** (设置 → 常规设置 → 本地环境). You can resume a canceled installation here or install the image and video runtimes separately.

| Component | Purpose |
| --- | --- |
| Image runtime | Includes Python, PyTorch and image upscaling dependencies. On compatible systems, setup attempts to install and test SageAttention 2.2 and Triton. PyTorch is the fallback |
| FFmpeg / FFprobe | Process audio and video and read media metadata |
| [Tela](https://github.com/sfumato-ai/tela/releases/tag/v0.6.1) | Video inference engine for H3. Download the model weights separately as described below |

When the program folder is named `app`, the runtime goes in a sibling folder named `engines`. Other installations typically use `engines` inside the program folder.

### Upgrading an existing installation

**Version 1.1.36 or earlier** requires a one-time manual upgrade to join the public update channel. Let the queue finish, back up important projects and settings, and exit the app. Run the latest EXE and select the existing **program folder**. For example, if the executable is `D:\Mise-Tela\app\Mise-Tela.exe`, select `D:\Mise-Tela\app`. Keep the existing installation and model files in place.

From **1.1.37** onward, the app can receive updates and prefers a matching delta package when available. The updater verifies a digitally signed manifest and checks package SHA-256 hashes. For manual downloads, run the following in PowerShell from the download folder. Substitute the actual filename and compare the result with the SHA-256 shown under Assets for that release.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\Mise-Tela-Setup-1.1.37.exe'
```

## Generate your first video

1. Open **Settings → General** (设置 → 常规设置) and select **MiniMaxH3**. With the default checkpoint directory selected, click **Download or verify H3 INT4** (下载或校验 H3 INT4) or the INT8 equivalent. The app checks existing files and downloads missing weights from third-party providers.
2. Select the **Ref2VA** checkpoint. Expand **Companion models** (配套模型) and confirm that the checkpoint, text encoder, video VAE and audio VAE are present. Set the VRAM budget (显存预算) to Auto (自动).
3. If you have no accelerator, select **No acceleration LoRA** (不使用加速 LoRA). Click **Start Tela** (启动 Tela). Create a project and add a **Video generation** (视频生成) node to the canvas.
4. Try **16:9, 480P, 5 seconds** with upscaling (高清) off. Without an acceleration LoRA, set the sampling steps manually, for example to **20**. For a recognized accelerator below, you can use Auto.
5. Enter the prompt below and click **Generate** (生成). The first run usually takes longer while the app loads weights and builds caches. Select the result to see generation time.

> Thin mist hangs over a lake at sunrise. A red boat glides slowly from left to right, trailing small ripples. The camera follows smoothly as distant hills emerge from the mist. Gentle water sounds accompany the scene.

Choose 480P, 720P, 900P or 1080P for clips of 3–30 seconds. References are limited to 9 images, 3 videos and 3 audio clips, with **12 items in total**. Each video or audio clip must be 2–15 seconds long. The combined video duration and combined audio duration must each stay within 15 seconds. See the [MiniMax H3 prompting guide](https://github.com/MiniMax-AI/MiniMax-H3/tree/main/skills/h3-prompt-writing).

### Manual H3 downloads and optional accelerators

Use these paths relative to `models` if you already have the files or use a custom directory. The INT4 checkpoint is under `dit` on the download site. Place it in `diffusion_models/MiniMaxH3` locally. Both checkpoints can use the INT4 text encoder. You need only one encoder and both VAEs.

| Source | Destination | Example file |
| --- | --- | --- |
| [H3 INT4](https://huggingface.co/sfumato-ai/MiniMax-H3-INT4/tree/main) | `diffusion_models/MiniMaxH3` | `minimax-h3-ref2va-int4.safetensors` |
| Same INT4 source | `text_encoders/MiniMaxH3` | `qwen3vl_32b_minimax_h3_int4.safetensors` |
| [H3 INT8](https://huggingface.co/Comfy-Org/MiniMax-H3/tree/main) | `diffusion_models/MiniMaxH3` | `minimax_h3_ref2va_pruned_int8_convrot.safetensors` |
| Same INT8 source | `text_encoders/MiniMaxH3` | `qwen3vl_32b_minimax_h3_int8_convrot.safetensors` |
| [Required for both](https://huggingface.co/Comfy-Org/MiniMax-H3/tree/main/vae) | `vae/MiniMaxH3` | `minimax_h3_video_vae_int8_convrot.safetensors` and `minimax_h3_audio_vae_fp32.safetensors` |

For faster sampling, choose **one** accelerator below. Put it in `loras/MiniMaxH3/acceleration` and select it in **Acceleration** (加速方案). Keep creative LoRAs one level up in `loras/MiniMaxH3` and set their individual weights in the node's LoRA menu.

- [Pika H3 Flex](https://huggingface.co/Comfy-Org/MiniMax-H3/tree/main/loras) — use `pika_h3_flex_ref2va_v1_bf16.safetensors` with 6 steps.
- [LightX2V Fusion Lite](https://huggingface.co/lightx2v/Minimax-H3-Turbo-Fusion/tree/main/pruned) — choose a 4-step or 8-step file ending in `lite_r32_pruned_comfyui.safetensors`. Match the step count to the file.

## Create and edit images

Download **three files** from the row for the feature you need. Keep the filenames and use the family subfolder under each category. For example, the MOSS checkpoint goes in `models/diffusion_models/MOSS/`.

| Source and family folder | Checkpoint · `diffusion_models` | Text encoder · `text_encoders` | VAE · `vae` |
| --- | --- | --- | --- |
| [MOSS Image](https://huggingface.co/Comfy-Org/MOSS-Image/tree/main) · `MOSS` | `moss_image_sft_int8_convrot.safetensors` | `qwen3.5_9b_int8_convrot.safetensors` | `flux2-vae.safetensors` |
| [Qwen Image 2.1](https://huggingface.co/Comfy-Org/Qwen-Image-2.1/tree/main) · `QwenImage2.1` | `qwen_image_2.1_turbo_int8_convrot.safetensors` or `qwen_image_2.1_int8_convrot.safetensors` | `qwen3vl_8b_int8_convrot.safetensors` | `qwen_image_2.1_vae_bf16.safetensors` |

- **Text to image** — select the MOSS checkpoint in General settings, add an Image generation node (图像生成), and enter a prompt. Start with one 1K image. No reference image is required.
- **Image editing** — select Qwen Image 2.1, import an image, connect it to an Image editing node (图像编辑) and set the aspect ratio to Auto. Try “Change the background to a beach on an overcast day. Keep the subject, clothing and composition unchanged.”
- **Optional upscaling** — for 2K / 4K images, place the [SeedVR2 checkpoint `seedvr2_ema_7b_fp8_e4m3fn_mixed_block35_fp16.safetensors`](https://huggingface.co/AInVFX/SeedVR2_comfyUI/tree/main) and [VAE `ema_vae_fp16.safetensors`](https://huggingface.co/numz/SeedVR2_comfyUI/tree/main) in `models/SEEDVR2`. Video upscaling uses a separate file, `minimax_h3_latent_upscaler_3d_bf16.safetensors`, in `models/latent_upscale_models/MiniMaxH3`.

## Where are models and projects stored?

The default model root is `D:\Mise-Tela\models`, or `%APPDATA%\Mise-Tela\Tela\models` on PCs without a D drive. Check this location separately if you install the app on another drive. Under **General → Model directories** (常规设置 → 模型目录), select the category folder for checkpoints or LoRAs and keep the family subfolders shown below.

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

Change the project location in General settings. Each project has an `input` folder for imported files and an `output` folder for generated results. Jobs run one at a time and stay with their original project when you switch projects. Let the queue finish before exiting the app.

## Troubleshooting

| Issue | What to check |
| --- | --- |
| H3 download buttons missing | Install the video runtime and select MiniMaxH3. The built-in downloader appears only with the default checkpoint directory. For custom paths, use the manual downloads above |
| Empty list or missing model | Check the family folder and filename. Return to the app and reopen the model list. A `.metadata.json` file only describes a model. Download the complete `.safetensors` weights |
| Tela fails to start | Check the GPU driver, video runtime, all four model files and whether another program is using `127.0.0.1:18765` |
| Out of memory or unusually slow generation | Close other GPU-intensive apps, try INT4, reduce duration and resolution, turn off upscaling, and check available RAM and cache drive space |
| Interrupted setup or failed update | Check the connection and disk space. Resume setup under Local environment. You can also install the [latest release](https://github.com/coderxzh/Mise-Tela-Releases/releases/latest) over the existing app |

## Privacy and terms

Local image and video generation runs on your PC. Runtime downloads, model downloads and update checks use the network. **Agent and prompt optimization are optional.** Configure a service endpoint, API key and default model under Settings → LLM. When used, these features send prompts and relevant reference images to the selected service. Check the provider's data policy first.

Mise-Tela is free for learning and exchange. Resale is prohibited. Obtain models separately and follow their licenses and the rights attached to any materials you use. Do not generate or distribute unlawful, pornographic, violent or infringing content. Review your outputs and label AI-generated content as required. Read the full terms (使用须知与免责声明) at the bottom of General settings.
