# Mise-Tela · An infinite canvas for local AI

[简体中文](README.md) · **English**　|　[Terms](#terms-of-use-and-disclaimer) · [Model notice](#model-download-and-use-notice) · [Download for Windows x64](https://github.com/coderxzh/Mise-Tela-Releases/releases/latest) · [AI setup](#setup-with-an-ai-agent) · [Models](#model-downloads) · [Installation](#installation-and-upgrades) · [First video](#generate-your-first-video) · [Image models](#create-and-edit-images) · [Troubleshooting](#troubleshooting)

Create an image with **MOSS Image**, edit it with **Qwen Image 2.1**, then connect it to a **MiniMax H3** video node on the same canvas. Tela runs video inference on your PC. You can set up just the features you need. Local generation requires no API key or separate ComfyUI installation.

> **Before starting**, read the [terms](#terms-of-use-and-disclaimer) and [model notice](#model-download-and-use-notice). An AI assistant must wait for your explicit acceptance before setup, then ask separately before downloading each batch of models.

> **First download?** Open the [latest release](https://github.com/coderxzh/Mise-Tela-Releases/releases/latest), expand **Assets**, and download only `Mise-Tela-Setup-<version>.exe`. Model weights are separate. You can skip the source archives, update manifest, delta packages and optional accelerator archive.

[![The infinite canvas and Agent sidebar with character and prop references](assets/screenshots/canvas.webp)](assets/screenshots/canvas.webp)

| Recent projects and generation history | Asset library |
| :---: | :---: |
| [![Recent projects and generation history](assets/screenshots/projects.webp)](assets/screenshots/projects.webp) | [![Asset library](assets/screenshots/library.webp)](assets/screenshots/library.webp) |
| **Qwen Image 2.1 angle controls** | **MiniMax H3 video settings** |
| [![Qwen Image 2.1 angle controls](assets/screenshots/angles.webp)](assets/screenshots/angles.webp) | [![MiniMax H3 video settings](assets/screenshots/video.webp)](assets/screenshots/video.webp) |

## Terms of use and disclaimer

### 1. Free for learning and exchange

Mise-Tela is a free project for learning and sharing knowledge. You may not resell it for profit, including under another name, in a repackaged bundle, through paid downloads or by selling activation codes.

### 2. Third-party model licenses

The standard installer does not include model weights. You can download them separately from third-party repositories. The bundled edition includes some third-party models. Follow each publisher’s terms. Check the license before downloading, using, modifying or distributing a model, or using its outputs commercially. Free software does not imply free or commercial rights to third-party models.

### 3. Prohibited content and conduct

Do not use Mise-Tela to generate, edit or distribute illegal, pornographic or graphically violent content, or any content involving the sexual exploitation of minors. Do not use AI for fraud, impersonation, spreading false rumors, defamation or harassment. Do not create or share intimate images without the consent of those depicted.

### 4. Rights to source materials and review of outputs

Use only materials you have rights to use. Obtain any necessary authorization before using someone’s likeness, voice or personal information. Review your work, verify facts and check applicable rights before use or publication. Label AI-generated or synthetic content as required by law and the publishing platform. Do not deliberately remove, alter or conceal required labels.

### 5. Local processing and privacy

After the runtime and models are ready, you can generate images and videos offline. Local generation processes your materials, prompts and outputs on your computer without uploading them to the cloud. The developer cannot view your local work through the software.

The standard installation checks for updates online at startup. Downloading updates, runtime components, engines or models also requires an internet connection. These operations do not upload your work.

If you configure and use an optional online service for the assistant or prompt optimization, the relevant conversations, prompts and reference images are sent to your chosen provider as needed for your request. Check that you have the right to share them and review the provider’s privacy policy.

### 6. Responsibility and limitations of liability

You are legally responsible for the content you generate, use, publish or distribute. To the extent permitted by law, the developer is not liable for losses resulting from your unlawful conduct, infringement of others’ rights or violation of third-party model licenses.

### 7. Accepting or declining

Checking the box and choosing 同意并继续 confirms that you have read, understood and agreed to these terms. Choosing 不同意并退出, pressing Esc or closing the terms window exits the installer without installing the software.

## Model download and use notice

Models are provided by third parties. Downloads connect to model repositories or mirrors. Follow each model’s license and verify permission before commercial use, modification or redistribution.

Do not generate or distribute illegal, pornographic or graphically violent content. Do not use AI to commit fraud, impersonate others or infringe their rights.

Obtain permission for your materials, review your outputs, label AI-generated content as required and take legal responsibility for use and publication.

> **Confirm each batch separately.** Review the selected models, sources and licenses before downloading. If prompted in the app, check the box yourself and choose 同意并下载. Choosing 不同意，返回 or closing the notice cancels the request. Review and accept the same rules and applicable licenses before using direct download links.

## Setup with an AI agent

[Installation skill](skills/install-mise-tela/SKILL.md) · [Model downloads](#model-downloads) · [Checksums](skills/install-mise-tela/SKILL.md#模型直链与校验)

For an external agent that can read links, paste the request below. The guide is written in Chinese and asks the agent to respond in your language. If your agent supports local skills, import the complete [install-mise-tela folder](skills/install-mise-tela) and invoke `$install-mise-tela`.

> Read https://raw.githubusercontent.com/coderxzh/Mise-Tela-Releases/main/skills/install-mise-tela/SKILL.md including the model links. Help me set up Mise-Tela on Windows. Show the full terms and wait for my explicit acceptance before checking my computer or starting setup. Before downloading models, show the model notice, files, sources, licenses, sizes and destination folders. Wait for my separate approval of that batch. Do not accept terms on my behalf.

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
2. On first installation, read the terms (使用须知与免责声明). Declining or closing the terms exits the installer. If you agree, accept them, finish installation and launch Mise-Tela.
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

1. Download four MiniMax H3 files from [Model downloads](#model-downloads) and save them as listed. On 1.1.39 or earlier, use the links below because the built-in downloader may still use older sources. If the app shows the model download terms, review the selection and rules. Check the agreement box and choose 同意并下载 to start. Going back or closing the notice cancels the request.
2. Select the **Ref2VA** checkpoint. Expand **Companion models** (配套模型) and confirm that the checkpoint, text encoder, video VAE and audio VAE are present. Set the VRAM budget (显存预算) to Auto (自动).
3. If you have no accelerator, select **No acceleration LoRA** (不使用加速 LoRA). Click **Start Tela** (启动 Tela). Create a project and add a **Video generation** (视频生成) node to the canvas.
4. Try **16:9, 480P, 5 seconds** with upscaling (高清) off. Without an acceleration LoRA, set the sampling steps manually, for example to **20**. For a recognized accelerator below, you can use Auto.
5. Enter the prompt below and click **Generate** (生成). The first run usually takes longer while the app loads weights and builds caches. Select the result to see generation time.

> Thin mist hangs over a lake at sunrise. A red boat glides slowly from left to right, trailing small ripples. The camera follows smoothly as distant hills emerge from the mist. Gentle water sounds accompany the scene.

Choose 480P, 720P, 900P or 1080P for clips of 3–30 seconds. References are limited to 9 images, 3 videos and 3 audio clips, with **12 items in total**. Each video or audio clip must be 2–15 seconds long. The combined video duration and combined audio duration must each stay within 15 seconds. See the [MiniMax H3 prompting guide](https://github.com/MiniMax-AI/MiniMax-H3/tree/main/skills/h3-prompt-writing).
## Model downloads

These files are published by the original teams or project maintainers, including team conversions and quantizations. In mainland China, use **ModelScope** first. For the four files without a ModelScope link, try the third-party HF Mirror first, then the same repository on Hugging Face. Download once per row and follow the model licenses. Paths are relative to the model root, normally `D:\Mise-Tela\models`.

### MiniMax H3 video

Pick H4 or H8, then add HT, HV and HA. Both checkpoints work with the same INT4 text encoder. You need four files in total.

| File | Save under `models/` | Download |
| --- | --- | --- |
| **H4** · H3 Ref2VA INT4<br>10.97 GiB | `diffusion_models/MiniMaxH3/minimax-h3-ref2va-int4.safetensors` | [HF Mirror](https://hf-mirror.com/sfumato-ai/MiniMax-H3-INT4/resolve/8d84e5ea06fcb341efb78478c2f5a947452f34d9/dit/minimax-h3-ref2va-int4.safetensors) · [Hugging Face](https://huggingface.co/sfumato-ai/MiniMax-H3-INT4/resolve/8d84e5ea06fcb341efb78478c2f5a947452f34d9/dit/minimax-h3-ref2va-int4.safetensors) |
| **H8** · H3 Ref2VA INT8<br>19.53 GiB | `diffusion_models/MiniMaxH3/minimax_h3_ref2va_pruned_int8_convrot.safetensors` | [ModelScope](https://modelscope.cn/models/Comfy-Org/MiniMax-H3/resolve/master/diffusion_models/minimax_h3_ref2va_pruned_int8_convrot.safetensors) · [Hugging Face](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/diffusion_models/minimax_h3_ref2va_pruned_int8_convrot.safetensors) |
| **HT** · Qwen3-VL 32B INT4<br>13.71 GiB | `text_encoders/MiniMaxH3/qwen3vl_32b_minimax_h3_int4.safetensors` | [HF Mirror](https://hf-mirror.com/sfumato-ai/MiniMax-H3-INT4/resolve/main/text_encoders/qwen3vl_32b_minimax_h3_int4.safetensors) · [Hugging Face](https://huggingface.co/sfumato-ai/MiniMax-H3-INT4/resolve/main/text_encoders/qwen3vl_32b_minimax_h3_int4.safetensors) |
| **HV** · Video VAE<br>2.62 GiB | `vae/MiniMaxH3/minimax_h3_video_vae_int8_convrot.safetensors` | [ModelScope](https://modelscope.cn/models/Comfy-Org/MiniMax-H3/resolve/master/vae/minimax_h3_video_vae_int8_convrot.safetensors) · [Hugging Face](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/vae/minimax_h3_video_vae_int8_convrot.safetensors) |
| **HA** · Audio VAE<br>0.56 GiB | `vae/MiniMaxH3/minimax_h3_audio_vae_fp32.safetensors` | [ModelScope](https://modelscope.cn/models/Comfy-Org/MiniMax-H3/resolve/master/vae/minimax_h3_audio_vae_fp32.safetensors) · [Hugging Face](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/vae/minimax_h3_audio_vae_fp32.safetensors) |

### Optional acceleration LoRAs

Choose just one file. Select the matching accelerator and use Auto for the step count. Store creative LoRAs one level up and set their weights on the node.

| File | Save under `models/` | Download |
| --- | --- | --- |
| **L4** · Fusion Lite 4 steps<br>0.76 GiB | `loras/MiniMaxH3/acceleration/minimax_h3_ref2v_turbo_fusion_4step_v1.0_lite_r32_pruned_comfyui.safetensors` | [ModelScope](https://modelscope.cn/models/lightx2v/Minimax-H3-Turbo-Fusion/resolve/master/pruned/minimax_h3_ref2v_turbo_fusion_4step_v1.0_lite_r32_pruned_comfyui.safetensors) · [Hugging Face](https://huggingface.co/lightx2v/Minimax-H3-Turbo-Fusion/resolve/main/pruned/minimax_h3_ref2v_turbo_fusion_4step_v1.0_lite_r32_pruned_comfyui.safetensors) |
| **L8** · Fusion Lite 8 steps<br>0.76 GiB | `loras/MiniMaxH3/acceleration/minimax_h3_ref2v_turbo_fusion_8step_v1.0_lite_r32_pruned_comfyui.safetensors` | [ModelScope](https://modelscope.cn/models/lightx2v/Minimax-H3-Turbo-Fusion/resolve/master/pruned/minimax_h3_ref2v_turbo_fusion_8step_v1.0_lite_r32_pruned_comfyui.safetensors) · [Hugging Face](https://huggingface.co/lightx2v/Minimax-H3-Turbo-Fusion/resolve/main/pruned/minimax_h3_ref2v_turbo_fusion_8step_v1.0_lite_r32_pruned_comfyui.safetensors) |
| **P6** · Pika Flex 6 steps<br>1.82 GiB | `loras/MiniMaxH3/acceleration/pika_h3_flex_ref2va_comfy_bf16.safetensors` | [ModelScope](https://modelscope.cn/models/Pika-Labs/Pika-H3-Flex/resolve/master/comfy/loras/pika_h3_flex_ref2va_comfy_bf16.safetensors) · [Hugging Face](https://huggingface.co/Pika-Labs/Pika-H3-Flex/resolve/main/comfy/loras/pika_h3_flex_ref2va_comfy_bf16.safetensors) |
| **A4** · AnyFlow 2 4 steps<br>2.59 GiB | `loras/MiniMaxH3/acceleration/anyflow2_h3_ref2va_33b_4step_bf16.safetensors` | [HF Mirror](https://hf-mirror.com/sfumato-ai/AnyFlow2-H3-safetensors/resolve/main/anyflow2_h3_ref2va_33b_4step_bf16.safetensors) · [Hugging Face](https://huggingface.co/sfumato-ai/AnyFlow2-H3-safetensors/resolve/main/anyflow2_h3_ref2va_33b_4step_bf16.safetensors) |

### MOSS Image generation

For standard generation, pick MS or MB and add MT and MV. Start with 50 steps. **For 8 steps**, use MS + MT + MV + M8. M8 is a DiffSynth-Studio acceleration LoRA and requires the base model. Select the combined MOSS INT8 + DiffSynth option without adding M8 a second time. If the option is missing, use the standard configuration.

| File | Save under `models/` | Download |
| --- | --- | --- |
| **MS** · SFT INT8<br>5.04 GiB | `diffusion_models/MOSS/moss_image_sft_int8_convrot.safetensors` | [ModelScope](https://modelscope.cn/models/Comfy-Org/MOSS-Image/resolve/master/diffusion_models/moss_image_sft_int8_convrot.safetensors) · [Hugging Face](https://huggingface.co/Comfy-Org/MOSS-Image/resolve/main/diffusion_models/moss_image_sft_int8_convrot.safetensors) |
| **M8** · DiffSynth Turbo LoRA · 8 steps<br>0.58 GiB | `loras/MOSS/acceleration/model-8steps.safetensors` | [ModelScope](https://modelscope.cn/models/DiffSynth-Studio/MOSS-Image-SFT-TurboLoRA/resolve/master/model-8steps.safetensors) · [Hugging Face](https://huggingface.co/DiffSynth-Studio/MOSS-Image-SFT-TurboLoRA/resolve/main/model-8steps.safetensors) |
| **MB** · SFT BF16<br>9.47 GiB | `diffusion_models/MOSS/moss_image_sft_bf16.safetensors` | [ModelScope](https://modelscope.cn/models/Comfy-Org/MOSS-Image/resolve/master/diffusion_models/moss_image_sft_bf16.safetensors) · [Hugging Face](https://huggingface.co/Comfy-Org/MOSS-Image/resolve/main/diffusion_models/moss_image_sft_bf16.safetensors) |
| **MT** · Qwen3.5 9B<br>9.08 GiB | `text_encoders/MOSS/qwen3.5_9b_int8_convrot.safetensors` | [ModelScope](https://modelscope.cn/models/Comfy-Org/MOSS-Image/resolve/master/text_encoders/qwen3.5_9b_int8_convrot.safetensors) · [Hugging Face](https://huggingface.co/Comfy-Org/MOSS-Image/resolve/main/text_encoders/qwen3.5_9b_int8_convrot.safetensors) |
| **MV** · Flux2 VAE<br>0.31 GiB | `vae/MOSS/flux2-vae.safetensors` | [ModelScope](https://modelscope.cn/models/Comfy-Org/MOSS-Image/resolve/master/vae/flux2-vae.safetensors) · [Hugging Face](https://huggingface.co/Comfy-Org/MOSS-Image/resolve/main/vae/flux2-vae.safetensors) |

### Qwen Image 2.1 editing

Select QT, QS or QB, plus QE and QV. Choose QT for speed or QS for the standard model.

| File | Save under `models/` | Download |
| --- | --- | --- |
| **QT** · Turbo INT8<br>6.76 GiB | `diffusion_models/QwenImage2.1/qwen_image_2.1_turbo_int8_convrot.safetensors` | [ModelScope](https://modelscope.cn/models/Comfy-Org/Qwen-Image-2.1/resolve/master/diffusion_models/qwen_image_2.1_turbo_int8_convrot.safetensors) · [Hugging Face](https://huggingface.co/Comfy-Org/Qwen-Image-2.1/resolve/main/diffusion_models/qwen_image_2.1_turbo_int8_convrot.safetensors) |
| **QS** · Standard INT8<br>6.76 GiB | `diffusion_models/QwenImage2.1/qwen_image_2.1_int8_convrot.safetensors` | [ModelScope](https://modelscope.cn/models/Comfy-Org/Qwen-Image-2.1/resolve/master/diffusion_models/qwen_image_2.1_int8_convrot.safetensors) · [Hugging Face](https://huggingface.co/Comfy-Org/Qwen-Image-2.1/resolve/main/diffusion_models/qwen_image_2.1_int8_convrot.safetensors) |
| **QB** · Turbo BF16<br>13.25 GiB | `diffusion_models/QwenImage2.1/qwen_image_2.1_turbo_bf16.safetensors` | [ModelScope](https://modelscope.cn/models/Comfy-Org/Qwen-Image-2.1/resolve/master/diffusion_models/qwen_image_2.1_turbo_bf16.safetensors) · [Hugging Face](https://huggingface.co/Comfy-Org/Qwen-Image-2.1/resolve/main/diffusion_models/qwen_image_2.1_turbo_bf16.safetensors) |
| **QE** · Qwen3-VL 8B<br>8.71 GiB | `text_encoders/QwenImage2.1/qwen3vl_8b_int8_convrot.safetensors` | [ModelScope](https://modelscope.cn/models/Comfy-Org/Qwen-Image-2.1/resolve/master/text_encoders/qwen3vl_8b_int8_convrot.safetensors) · [Hugging Face](https://huggingface.co/Comfy-Org/Qwen-Image-2.1/resolve/main/text_encoders/qwen3vl_8b_int8_convrot.safetensors) |
| **QV** · Qwen VAE<br>0.63 GiB | `vae/QwenImage2.1/qwen_image_2.1_vae_bf16.safetensors` | [ModelScope](https://modelscope.cn/models/Comfy-Org/Qwen-Image-2.1/resolve/master/vae/qwen_image_2.1_vae_bf16.safetensors) · [Hugging Face](https://huggingface.co/Comfy-Org/Qwen-Image-2.1/resolve/main/vae/qwen_image_2.1_vae_bf16.safetensors) |

### Optional upscaling

For video, download HD and remove `_v1` from its filename. For images, download SD and SV. Rename SD from `seedvr2_7b_fp16.safetensors` to `seedvr2_ema_7b_fp16.safetensors` and place both files in SEEDVR2. Existing compatible models can be reused.

| File | Save under `models/` | Download |
| --- | --- | --- |
| **HD** · H3 latent upscaler<br>0.64 GiB | `latent_upscale_models/MiniMaxH3/minimax_h3_latent_upscaler_3d_bf16.safetensors` | [HF Mirror](https://hf-mirror.com/Comfy-Org/MiniMax-H3/resolve/main/latent_upscale_models/minimax_h3_latent_upscaler_3d_v1_bf16.safetensors) · [Hugging Face](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/latent_upscale_models/minimax_h3_latent_upscaler_3d_v1_bf16.safetensors) |
| **SD** · SeedVR2 7B FP16<br>15.35 GiB | `SEEDVR2/seedvr2_ema_7b_fp16.safetensors` | [ModelScope](https://modelscope.cn/models/Comfy-Org/SeedVR2/resolve/master/diffusion_models/seedvr2_7b_fp16.safetensors) · [Hugging Face](https://huggingface.co/Comfy-Org/SeedVR2/resolve/main/diffusion_models/seedvr2_7b_fp16.safetensors) |
| **SV** · SeedVR2 VAE<br>0.47 GiB | `SEEDVR2/ema_vae_fp16.safetensors` | [ModelScope](https://modelscope.cn/models/Comfy-Org/SeedVR2/resolve/master/vae/ema_vae_fp16.safetensors) · [Hugging Face](https://huggingface.co/Comfy-Org/SeedVR2/resolve/main/vae/ema_vae_fp16.safetensors) |

## Create and edit images

- **Text to image** — select the MOSS checkpoint in General settings, add an Image generation node (图像生成), and enter a prompt. Start with one 1K image. No reference image is required.
- **Image editing** — select Qwen Image 2.1, import an image, connect it to an Image editing node (图像编辑) and set the aspect ratio to Auto. Try “Change the background to a beach on an overcast day. Keep the subject, clothing and composition unchanged.”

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
