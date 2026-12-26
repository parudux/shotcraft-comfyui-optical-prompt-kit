![SHOTCRAFT — Local AI Filmmaking with ComfyUI](https://academy.parudux.ir/uploads/courses/Cinematic_Shot_Craft_Poster-20261130182716-885643.png)

# SHOTCRAFT — Free Optical Cinema Prompt Kit & 8GB VRAM ComfyUI Starter Blueprint

Official open-source companion kit by **Mahziar Mousavi (مهزیار موسوی)** at **[Parudux Cinema Academy (آکادمی سینما پارادوکس)](https://academy.parudux.ir/)** for building reproducible, watermark-free **local AI filmmaking pipelines in ComfyUI**—starting from an **8GB NVIDIA RTX GPU**, without dollar subscriptions or cloud credit limits.

- **Official Course (50 Lessons, 8 Hours):** [SHOTCRAFT — هنر خلق پلان با هوش مصنوعی](https://academy.parudux.ir/course/shotcraft-ai-filmmaking)
- **Hugging Face Dataset Hub:** [mahzyar/shotcraft-persian-comfyui-filmmaking-guide](https://huggingface.co/datasets/mahzyar/shotcraft-persian-comfyui-filmmaking-guide)
- **Free ComfyUI 8GB Starter JSON:** [`workflows/shotcraft-8gb-qwen-keyframe-starter.json`](./workflows/shotcraft-8gb-qwen-keyframe-starter.json)
- **Full Persian Optical Prompt Kit:** [`SHOTCRAFT-Free-Optical-Prompt-Kit-FA.md`](./SHOTCRAFT-Free-Optical-Prompt-Kit-FA.md)

---

## 1. The 6-Layer Optical Cinema Prompt Formula (Qwen-Image & MiniMax H3)

Stop relying on generic buzzwords (`cinematic, 8k, masterpiece`). Direct the model with real optical physics:

```text
[1. Shot Size & Unretouched Subject Texture]
+ [2. Single Continuous Physical Action]
+ [3. Environment & Atmosphere]
+ [4. Lens Focal Length (24mm / 50mm / 85mm) + Aperture + One Camera Move (Dolly-in, NOT Zoom)]
+ [5. Directional Lighting Physics (45° Rembrandt Key, Inverse-Square Falloff, Rim Light)]
+ [6. Film Stock Texture & Color Palette]
```

### Tested Starter Prompts

1. **85mm Dramatic Close-Up (Rembrandt 45° Key + Natural Skin Texture):**
   ```text
   Close-up portrait of a 42-year-old Iranian film director in a dark charcoal wool coat, eyes focused off-camera in quiet contemplation, subtle rain-streaked glass window in the dark studio background. Shot on 85mm cinema prime lens at f/1.8, shallow depth of field. Warm tungsten 45-degree Rembrandt key light from camera-left with deep natural shadow falloff, delicate cool cyan rim light separating his shoulder from shadow. Natural unretouched skin texture, subtle 35mm Kodak Vision3 film grain.
   ```
2. **Companion Image-to-Video Motion Prompt (MiniMax H3 Local / Wan 2.2):**
   ```text
   Slow steady dolly-in toward the director's eyes as he subtly blinks and exhales slowly in the quiet studio. Fine dust motes drift gently across the warm window light beam. Smooth parallax shift between foreground glass edge and soft background bokeh. Locked identity, zero camera shake, 24fps cinema motion.
   ```

---

## 2. Local Hardware & Quantization Matrix (8GB to 24GB NVIDIA VRAM)

| NVIDIA GPU VRAM | Recommended Precision | System RAM | Key ComfyUI Strategy |
| :--- | :--- | :--- | :--- |
| **8 GB** (RTX 3060 Ti / 4060) | `GGUF Q4_K_M` | 32 GB | `VAEDecodeTiled` + CPU Text-Encoder Offload + 512–720p |
| **12 GB** (RTX 3060 12G / 4070) | `GGUF Q6_K` / `FP8` | 32 GB | Light text encoder offload; fast keyframe + I2V workflow |
| **16 GB** (RTX 4060 Ti 16G / 4080) | Full `FP8` | 32–64 GB | Rapid 720p production & multi-seed iteration |
| **24 GB** (RTX 3090 / 4090) | `FP8` / `BF16` | 64 GB | Full GPU-resident studio rendering |

---

## 3. Deep Persian Technical Guides (Parudux Cinema Academy)

- [راهنمای MiniMax رایگان و اجرای لوکال در ComfyUI](https://academy.parudux.ir/mag/minimax-ai-models-h3-h3-image-m31-flash-guide)
- [آموزش نصب و اجرای MiniMax H3 Local در ComfyUI](https://academy.parudux.ir/mag/%D8%A2%D9%85%D9%88%D8%B2%D8%B4-minimax-h3-local%D8%9B-%D9%86%D8%B5%D8%A8-%D9%88-%D8%A7%D8%AC%D8%B1%D8%A7-%D8%AF%D8%B1-comfyui)
- [ساخت ویدئو با هوش مصنوعی لوکال؛ از عکس تا یک پلان قابل تدوین](https://academy.parudux.ir/mag/local-ai-video-guide)
- [آموزش ساخت عکس با هوش مصنوعی و Qwen-Image](https://academy.parudux.ir/mag/ai-image-generation-persian-practical-guide)
- [آموزش علمی نورپردازی، لنز و کارگردانی دوربین در AI](https://academy.parudux.ir/mag/photorealistic-ai-image-light-texture-checklist)
- [سیستم موردنیاز ComfyUI برای فیلم‌سازی با هوش مصنوعی](https://academy.parudux.ir/mag/local-ai-workstation-vram-guide)

---

<div dir="rtl">

## درباره دوره SHOTCRAFT (آکادمی سینما پارادوکس)

اگر می‌خواهید کل خط تولید فیلم‌سازی لوکال با هوش مصنوعی (**ComfyUI**، **Qwen-Image**، **MiniMax**، کارگردانی نور و لنز و **لیپ‌سینک فارسی لوکال**) را بدون نیاز به اشتراک دلاری و حتی روی کارت گرافیک **۸ گیگابایتی** به‌صورت پروژه‌محور در ۵۰ درس یاد بگیرید:

← **[مشاهده سرفصل کامل و ثبت‌نام در دوره SHOTCRAFT](https://academy.parudux.ir/course/shotcraft-ai-filmmaking)**

</div>
