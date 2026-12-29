# krea2-colab

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/yuanbaoerer/krea2-colab/blob/main/Krea2_ComfyUI_Colab.ipynb)

一键在 **Google Colab（推荐 L4 24GB / A100）** 上启动 **Krea 2 + ComfyUI** 网页版的笔记本，集成 **Google Drive 模型缓存与成图持久化**、**官方工作流模板自动预置** 以及 **Cloudflare Tunnel 公网访问链接**。

## 快速开始

1. 点击上方 **Open in Colab** 徽章（或 [直接打开笔记本](https://colab.research.google.com/github/yuanbaoerer/krea2-colab/blob/main/Krea2_ComfyUI_Colab.ipynb)）。
2. 在 Colab 菜单栏选择：**代码执行程序 → 更改运行时类型 → `L4 GPU`**（推荐，性价比最高；也可选择 `A100 GPU`）。
3. 点击 **代码执行程序 → 全部运行**，依次完成环境检查、Drive 挂载、ComfyUI 安装与模型下载。
4. 在第 5 步的输出中点击生成的 `https://xxxx.trycloudflare.com` 链接即可进入 ComfyUI。
5. 在左侧 **Workflows** 中打开预置工作流 `image_krea2_turbo_t2i_int8.json`（Turbo 默认 **8 步 / CFG 1 / 1024–2048 px**），开始出图。

## 自动下载的模型（免 Hugging Face 登录 / Token）

全部权重均来自官方开源仓库 [Comfy-Org/Krea-2](https://huggingface.co/Comfy-Org/Krea-2)：

- **扩散模型**（默认下载 INT8，可在第 4 步切换为 FP8 或全部下载）：
  - `diffusion_models/krea2_turbo_int8_convrot.safetensors`（约 13.5 GB，推荐）
  - `diffusion_models/krea2_turbo_fp8_scaled.safetensors`（约 13.1 GB，可选）
- **文本编码器**：`text_encoders/qwen3vl_4b_fp8_scaled.safetensors`（约 5.2 GB）
- **VAE**：`vae/qwen_image_vae.safetensors`（约 254 MB）
- **LoRA**（默认下载以下两款，可一键勾选下载全部 9 款官方风格 LoRA）：
  - `loras/krea2_style_reference.safetensors`（风格参考工作流专用）
  - `loras/krea2_darkbrush.safetensors`（官方文生图模板默认 LoRA）

官方工作流模板自动从 [Comfy-Org/workflow_templates](https://github.com/Comfy-Org/workflow_templates) 拉取：
- `image_krea2_turbo_t2i_int8.json`
- `image_krea2_turbo_t2i.json`
- `image_krea2_turbo_int8_image_style_reference.json`

## Google Drive 目录结构

默认开启 `USE_GOOGLE_DRIVE` 和 `CACHE_MODELS_IN_DRIVE`，会在你的云端硬盘创建：

```text
MyDrive/ComfyUI_Krea2/
├── models/
│   ├── diffusion_models/
│   ├── text_encoders/
│   ├── vae/
│   └── loras/          # 将自定义 LoRA 放这里即可自动挂载
├── input/              # 参考图输入目录
├── output/             # 生成的图片自动保存于此
└── workflows/          # 工作流模板备份
```

> **注意**：首次使用 `CACHE_MODELS_IN_DRIVE=True` 建议确保 Google Drive 至少有 **25 GB** 可用空间；若空间不足，可在第 2 步取消勾选，改为每次临时下载到 Colab 本地盘（生成图片仍自动保存至 Drive）。

## 节省额度提醒

Colab 只要保持 GPU 连接就会持续按小时扣除 **Compute Units**（即使页面空闲）。出图完成后，请务必在 Colab 点击：**代码执行程序 → 断开连接并删除运行时**。

## 相关链接

- 模型权重：[Comfy-Org/Krea-2](https://huggingface.co/Comfy-Org/Krea-2)
- ComfyUI 官方教程：[Krea 2：ComfyUI 文生图与 RAW、Turbo 权重](https://docs.comfy.org/zh/tutorials/image/krea/krea-2)
- Krea 2 官方仓库：[krea-ai/krea-2](https://github.com/krea-ai/krea-2)
