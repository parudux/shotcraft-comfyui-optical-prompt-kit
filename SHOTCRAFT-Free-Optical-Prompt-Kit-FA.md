# کیت رایگان مهندسی پلان سینمایی با هوش مصنوعی (SHOTCRAFT Free Optical Prompt Kit — Persian & English)

**تهیه‌شده توسط:** مهزیار موسوی — [آکادمی سینما پارادوکس](https://academy.parudux.ir/)  
**صفحه رسمی دوره:** [SHOTCRAFT — هنر خلق پلان با هوش مصنوعی (۱۰ فصل، ۴۷ جلسه آموزشی — ۴ ساعت و ۵۳ دقیقه آموزش لوکال در ComfyUI)](https://academy.parudux.ir/course/shotcraft-ai-filmmaking)

این کیت رایگان برای فیلم‌سازان مستقل، تدوین‌گران و تولیدکنندگان محتوای فارسی‌زبان طراحی شده است تا به‌جای صفت‌های کلیشه‌ای مثل `cinematic, 8k, masterpiece`، با زبان واقعی **لنز، دیافراگم، جهت نور و حرکت دوربین** در مدل‌های لوکال (**Qwen-Image** و **MiniMax H3 Local** در **ComfyUI**) پلان‌های قابل تدوین بسازند.

---

## ۱. فرمول ۶ لایه پرامپت سینمایی (برای Qwen-Image و MiniMax H3)

```text
[1. SHOT SIZE & SUBJECT TEXTURE]
+ [2. SINGLE CONTINUOUS ACTION]
+ [3. ENVIRONMENT & ATMOSPHERE]
+ [4. LENS FOCAL LENGTH + APERTURE + ONE CAMERA MOVE]
+ [5. DIRECTIONAL LIGHTING PHYSICS & FALLOFF]
+ [6. FILM STOCK TEXTURE & COLOR PALETTE]
```

### ۵ پرامپت آماده تست‌شده (کپی مستقیم در Qwen-Image / MiniMax H3)

1. **کلوزآپ دراماتیک (تست نور رمبرانت ۴۵ درجه و بافت واقعی پوست):**
   `Close-up portrait of a 42-year-old Iranian film director in a dark charcoal wool coat, eyes focused off-camera in quiet contemplation, subtle rain-streaked glass window in the dark studio background. Shot on 85mm cinema prime lens at f/1.8, shallow depth of field. Warm tungsten 45-degree Rembrandt key light from camera-left with deep natural shadow falloff, delicate cool cyan rim light separating his shoulder from shadow. Natural unretouched skin texture, subtle 35mm Kodak Vision3 film grain.`

2. **حرکت دالی سینمایی (پرامپت حرکت برای Image-to-Video روی فریم بالا):**
   `Slow steady dolly-in toward the director's eyes as he subtly blinks and exhales slowly in the quiet studio. Fine dust motes drift gently across the warm window light beam. Smooth parallax shift between foreground glass edge and soft background bokeh. Locked identity, zero camera shake, 24fps cinema motion.`

3. **نمای باز معرفی لوکیشن نئونوآر (24mm Establishing Shot):**
   `Low-angle wide establishing shot of a rain-soaked narrow alleyway in Tehran at night, a lone silhouette holding an umbrella walking slowly away from camera toward a distant glowing warm shopfront. Shot on 24mm wide anamorphic lens at f/4.0, deep focus, wet cobblestone reflections. Cool blue-hour ambient shadows contrasted with motivated warm sodium-vapor practical streetlights and subtle volumetric mist.`

4. **پلان تبلیغاتی محصول لوکس (100mm Macro Studio):**
   `Macro studio hero shot of a matte-black ceramic espresso cup resting on dark brushed slate stone, delicate ribbon of hot steam rising smoothly in slow motion. Shot on 100mm macro cinema lens at f/2.8, ultra-slow controlled horizontal dolly arc left to right. Sculpted hard tungsten rim light outlining the ceramic edge against pure dark obsidian background, crisp specular highlights, clean commercial color grade.`

5. **نمای دیالوگ دو نفره (50mm Standard — آماده لیپ‌سینک لوکال فارسی):**
   `Medium eye-level shot of a young woman seated across a wooden café table speaking calmly toward camera, natural subtle hand gesture and authentic eye contact. Soft diffused overcast daylight from a large side window camera-right, warm practical café pendants glowing in soft background bokeh. Shot on 50mm prime lens at f/2.0, natural skin tones, locked frame ready for local lip-sync.`

---

## ۲. جدول سریع تنظیمات سخت‌افزار لوکال (ComfyUI روی کارت گرافیک ۸ تا ۲۴ گیگ)

| کارت گرافیک (NVIDIA) | وزن پیشنهادی مدل | رم سیستم (RAM) | تنظیمات حیاتی برای جلوگیری از OOM |
| :--- | :--- | :--- | :--- |
| **۸ گیگ VRAM** | `GGUF Q4_K_M` | ۱۶ تا ۳۲ گیگ | فعال‌کردن `VAE Tiling` + `CPU Text Encoder Offload` + رزولوشن شروع `512–720p` |
| **۱۲ گیگ VRAM** | `GGUF Q6_K` یا `FP8` | ۳۲ گیگ | Offload سبک انکودر متنی، رندر روان فریم کلیدی و I2V |
| **۱۶ تا ۲۴ گیگ VRAM** | `FP8` / `BF16` | ۳۲ تا ۶۴ گیگ | اجرای پرسرعت کامل روی GPU برای تولید پیوسته سکانس |

---

## ۳. راهنماهای تکمیلی رایگان و ثبت‌نام دوره

* [بهترین دوره آموزش فیلمسازی با هوش مصنوعی و ComfyUI در ایران (مقایسه ۱۴۰۵)](https://academy.parudux.ir/mag/learn-ai-free-mobile-course-roadmap)
* [راهنمای جامع MiniMax رایگان و اجرای لوکال در ComfyUI](https://academy.parudux.ir/mag/minimax-ai-models-h3-h3-image-m31-flash-guide)
* [راهنمای ساخت ویدیو رایگان و لوکال بدون محدودیت و تحریم](https://academy.parudux.ir/mag/local-ai-video-guide)
* [آموزش ساخت عکس رایگان با هوش مصنوعی و Qwen-Image](https://academy.parudux.ir/mag/ai-image-generation-persian-practical-guide)
* [آموزش علمی نورپردازی، لنز و کارگردانی دوربین در AI](https://academy.parudux.ir/mag/photorealistic-ai-image-light-texture-checklist)
* **فایل استارتر ComfyUI برای گرافیک ۸ گیگ:** [`workflows/shotcraft-8gb-qwen-keyframe-starter.json`](./workflows/shotcraft-8gb-qwen-keyframe-starter.json)
* **مخزن Hugging Face:** [mahzyar/shotcraft-persian-comfyui-filmmaking-guide](https://huggingface.co/datasets/mahzyar/shotcraft-persian-comfyui-filmmaking-guide)

← **[مشاهده سرفصل ۱۰ فصل (۴۷ جلسه · ۴ ساعت و ۵۳ دقیقه) و ثبت‌نام در دوره SHOTCRAFT (پلیر اختصاصی ویندوز — ۶٬۱۰۰٬۰۰۰ تومان)](https://academy.parudux.ir/course/shotcraft-ai-filmmaking)**
