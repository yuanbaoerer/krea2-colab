# krea2-colab

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/yuanbaoerer/krea2-colab/blob/main/Krea2_ComfyUI_Colab.ipynb)

一键在 **Google Colab（自动适配 T4 / L4 / A100）** 上启动 **Krea 2 + ComfyUI** 网页版的笔记本，集成 **GPU 自动选型**、**Google Drive 模型缓存与成图持久化**、**工作流模板自动预置** 以及 **Cloudflare Tunnel 公网访问链接**。

## 自动适配策略（T4 / L4 / A100）

笔记本在第 1 步会自动检测当前分配到的显卡，并切换最优部署方案：

| 显卡类型 | 自动插件 | 自动下载的主模型 | 自动推荐工作流 | 启动参数 / 建议分辨率 |
| :--- | :--- | :--- | :--- | :--- |
| **T4（15GB）** | 自动安装 [ComfyUI-GGUF](https://github.com/city96/ComfyUI-GGUF) | `Krea-2-Turbo-Q4_K_M-4.93bpw.gguf`（约 7.35 GB，来自 [byteshape/Krea-2-Turbo-GGUF](https://huggingface.co/byteshape/Krea-2-Turbo-GGUF)） | `image_krea2_turbo_t2i_gguf_t4.json`（自动生成） | 自动 `--force-fp16` / 建议 `1024×1024` |
| **L4（24GB）/ A100 / H100** | 可跳过 GGUF 插件 | `krea2_turbo_int8_convrot.safetensors`（约 13.5 GB，来自 [Comfy-Org/Krea-2](https://huggingface.co/Comfy-Org/Krea-2)） | `image_krea2_turbo_t2i_int8.json` | 原生高速推理 / `1024–2048 px` |

> 在第 4 步也可以手动覆盖 `MODEL_VARIANT`，可选 `GGUF Q4_K_M`、`GGUF Q6_K`（约 10.9 GB）、`INT8`、`FP8` 或 `INT8 + FP8`。

## 快速开始

1. 点击上方 **Open in Colab** 徽章（或 [直接打开笔记本](https://colab.research.google.com/github/yuanbaoerer/krea2-colab/blob/main/Krea2_ComfyUI_Colab.ipynb)）。
2. 在 Colab 菜单栏选择：**`Runtime → Change runtime type`**（中文：**`代码执行程序 → 更改运行时类型`**），优先选 `L4 GPU` 或 `A100 GPU`；若缺货抢不到，直接用 **`T4 GPU`** 也能自动适配。
3. 点击 **`Runtime → Run all`**（中文：**`代码执行程序 → 全部运行`**），依次完成环境检查、Drive 挂载（若不想授权，取消勾选第 2 步的 `USE_GOOGLE_DRIVE` 即可）、ComfyUI 安装与模型下载。
4. 在第 5 步的输出中点击生成的 `https://xxxx.trycloudflare.com` 链接进入 ComfyUI。
5. 在左侧 **Workflows** 打开推荐工作流（T4：`image_krea2_turbo_t2i_gguf_t4.json`；L4/A100：`image_krea2_turbo_t2i_int8.json`），Turbo 默认 **8 步 / CFG 1 / `euler` + `simple`**。

## 自动下载的模型（免 Hugging Face 登录 / Token）

- **公共组件**（来自 [Comfy-Org/Krea-2](https://huggingface.co/Comfy-Org/Krea-2)）：
  - 文本编码器：`text_encoders/qwen3vl_4b_fp8_scaled.safetensors`（约 5.24 GB）
  - VAE：`vae/qwen_image_vae.safetensors`（约 254 MB）
  - LoRA（默认下载两款，可选全部 9 款官方风格 LoRA）：`loras/krea2_style_reference.safetensors`、`loras/krea2_darkbrush.safetensors`
- **扩散模型**（按 GPU 自动选择，也可手动切换）：
  - T4 默认：`Krea-2-Turbo-Q4_K_M-4.93bpw.gguf`（来自 [byteshape/Krea-2-Turbo-GGUF](https://huggingface.co/byteshape/Krea-2-Turbo-GGUF)，约 7.35 GB；可选 `Q6_K` 约 10.9 GB）
  - L4 / A100 默认：`diffusion_models/krea2_turbo_int8_convrot.safetensors`（约 13.5 GB；可选 `FP8` 约 13.1 GB）

工作流模板：
- 官方模板（来自 [Comfy-Org/workflow_templates](https://github.com/Comfy-Org/workflow_templates)）：`image_krea2_turbo_t2i_int8.json`、`image_krea2_turbo_t2i.json`、`image_krea2_turbo_int8_image_style_reference.json`
- T4 GGUF 专用模板（基于 [byteshape/Krea-2-Turbo-GGUF](https://huggingface.co/byteshape/Krea-2-Turbo-GGUF) 的工作流自动修补生成）：`image_krea2_turbo_t2i_gguf_t4.json`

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

> **注意**：首次使用 `CACHE_MODELS_IN_DRIVE=True` 建议确保 Google Drive 至少有 **25 GB** 可用空间；若空间不足或不想授权 Drive，可在第 2 步取消勾选 `CACHE_MODELS_IN_DRIVE` 或 `USE_GOOGLE_DRIVE`。

## 节省额度提醒

Colab 只要保持 GPU 连接就会持续按小时扣除 **Compute Units**（即使页面空闲）。出图完成后，请务必断开并删除运行时：
- **`Runtime → Disconnect and delete runtime`**（中文：**`代码执行程序 → 断开连接并删除运行时`**）
- 或点击右上角 `RAM / Disk` 旁的小下箭头 **`▾`** 选择 **`Disconnect and delete runtime`**

## 相关链接

- 模型权重：[Comfy-Org/Krea-2](https://huggingface.co/Comfy-Org/Krea-2) ｜ [byteshape/Krea-2-Turbo-GGUF](https://huggingface.co/byteshape/Krea-2-Turbo-GGUF)
- ComfyUI 插件：[city96/ComfyUI-GGUF](https://github.com/city96/ComfyUI-GGUF)
- ComfyUI 官方教程：[Krea 2：ComfyUI 文生图与 RAW、Turbo 权重](https://docs.comfy.org/zh/tutorials/image/krea/krea-2)
- Krea 2 官方仓库：[krea-ai/krea-2](https://github.com/krea-ai/krea-2)
