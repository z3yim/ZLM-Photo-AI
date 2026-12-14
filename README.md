<p align="center">
  <img src="docs/screenshots/app-icon.png" width="96" alt="ZLM Photo AI icon">
</p>

<h1 align="center">ZLM Photo AI</h1>

<p align="center">
  <b>Local AI photo enhancement and editing for Windows, in English and Arabic.</b><br>
  Restore and upscale photos, or edit them with a text prompt, on your own GPU. No cloud, no subscription, no account.
</p>

<p align="center">
  <a href="https://github.com/z3yim/ZLM-Photo-AI/releases/latest"><b>⬇ Download the latest version</b></a> ·
  <a href="#العربية">العربية</a>
</p>

![ZLM Photo AI: AI Edit](docs/screenshots/ai-edit-en.png)

## Features
- **AI Enhance:** restore and upscale photos.
  - Engines: VOSR 2.0, Real-ESRGAN, Real-ESRGAN Vulkan, SwinIR Large and Standard CPU.
  - Adjustable sharpness, noise reduction, colour and AI blend, with a hair / detail area selection.
- **AI Edit (new in 0.5.1):**
  - Describe a change in **Arabic or English** and get **1–5 results** from **FLUX.2 [klein] 4B**, running locally on an NVIDIA GPU.
  - Apply a result as the next step of your photo, then undo or reset at any time. The original is never changed.
- **100 ready-made prompts** in 10 categories: backgrounds, lighting, clothes, photo cleanup, colours, realism, face & hair, cinematic, song / YouTube covers and professional photography.
  - Search, favourites, recently used, and your own saved prompts.
- **Precise control:**
  - paint an edit area (only that part changes) or a protected area (pixels kept exactly);
  - seed;
  - up to 3 reference photos.
- **AI Engine Manager:** detects your GPU, then downloads, tests, verifies, repairs and removes engines. An engine is marked ready only after a real test on your PC.
- **Storage & Cleanup:** removes only the app's own temporary files.
  - Manual items are grouped, with select all / deselect all and a separate confirmation for high-impact items.
- **Private by design:**
  - all processing is local, and photos and prompts are never uploaded;
  - no telemetry;
  - the network is used only for update checks and the downloads you confirm.
- **Safe updates:** in-app updates from this repository, verified with SHA-256. Settings, engines and models are kept.

## Screenshots
| AI Enhance | AI Edit (Arabic interface) |
|---|---|
| ![AI Enhance](docs/screenshots/ai-enhance-en.png) | ![AI Edit in Arabic](docs/screenshots/ai-edit-ar.png) |
| **AI Edit: prompt and library** | **Storage & Cleanup** |
| ![AI Edit prompt](docs/screenshots/ai-edit-prompt-en.png) | ![Storage & Cleanup](docs/screenshots/cleanup-en.png) |

## Requirements
| | |
|---|---|
| **System** | Windows 10 (1809) or Windows 11, 64-bit, 1 GB free for the app |
| **AI Enhance** | NVIDIA, AMD or Intel graphics, or CPU only |
| **AI Edit** | NVIDIA GPU with CUDA (tested: RTX 4070 Ti 12 GB).<br>About 16.3 GB free disk space for the models (downloaded once, then offline).<br>Enough RAM: about 17 GB peak in testing. |

AI Edit is not supported on GTX 10-series, AMD or Intel GPUs. Other hardware has not been tested yet; see the release notes.

## Install
1. Download `ZLM_Photo_AI_Full_Setup.exe` from the [latest release](https://github.com/z3yim/ZLM-Photo-AI/releases/latest).
2. Optional: check its SHA-256 against `SHA256SUMS.txt`:
   ```powershell
   Get-FileHash .\ZLM_Photo_AI_Full_Setup.exe -Algorithm SHA256
   ```
3. Run it. It installs for the current user, without administrator rights.
4. Existing users can update from the app: **Updates → Download & install**.

The installers are not code-signed yet, so Windows SmartScreen may show a warning. Please check the SHA-256 rather than disabling your protection.

## Releases
Every version, its installers, checksums and notes are on the [Releases page](https://github.com/z3yim/ZLM-Photo-AI/releases). This repository hosts the official releases and the update channel used by the app.

## Licenses
- FLUX.2 [klein] 4B and the local safety model are licensed Apache-2.0.
- Third-party notices and source information come with every release: `THIRD_PARTY_NOTICES.txt` and `SOURCE_DISTRIBUTION.txt`.

---

<div dir="rtl">

<h2 id="العربية">العربية</h2>

**ZLM Photo AI**: تحسين الصور وتعديلها بالذكاء الاصطناعي على جهازك، بالعربية والإنجليزية.
- رمّم الصور وكبّرها، أو عدّلها بوصف نصي، على كرت الشاشة لديك.
- دون سحابة، ودون اشتراك، ودون حساب.

**[⬇ تنزيل أحدث إصدار](https://github.com/z3yim/ZLM-Photo-AI/releases/latest)**

### المزايا
- **تحسين الصور:** ترميم الصور وتكبيرها.
  - المحركات: VOSR 2.0، وReal-ESRGAN، وReal-ESRGAN Vulkan، وSwinIR Large، والمعالج فقط.
  - مع الحدة، وتقليل الضوضاء، والألوان، وتحديد منطقة الشعر والتفاصيل.
- **التعديل بالذكاء الاصطناعي (جديد في 0.5.1):**
  - اكتب التعديل **بالعربية أو الإنجليزية** واحصل على **1 إلى 5 نتائج** من محرك **FLUX.2 [klein] 4B**، محلياً على كرت NVIDIA.
  - طبّق النتيجة كخطوة جديدة، وتراجع متى شئت. الأصل لا يتغير.
- **100 أمر جاهز** في 10 فئات:
  - الخلفيات، والإضاءة، والملابس، وتنظيف الصور، والألوان؛
  - والواقعية، والوجه والشعر، والأجواء السينمائية، وأغلفة الأغاني ويوتيوب، والتصوير الاحترافي.
  - مع البحث، والمفضلة، والأحدث، وأوامرك الخاصة.
- **تحكم دقيق:**
  - تلوين منطقة التعديل أو منطقة محمية؛
  - البذرة؛
  - حتى 3 صور مرجعية.
- **مدير محركات الذكاء:** يكتشف كرتك، وينزّل المحركات ويختبرها ويصلحها. لا تُعلَّم أي محرك "جاهز" إلا بعد اختبار فعلي.
- **التخزين والتنظيف:** يحذف فقط ملفات البرنامج المؤقتة.
  - العناصر اليدوية مجمّعة، مع "تحديد الكل" و"إلغاء تحديد الكل".
  - تأكيد مستقل للعناصر عالية الأثر.
- **خصوصيتك محفوظة:**
  - كل المعالجة على جهازك، ولا تُرفع أي صورة أو وصف.
  - لا قياس استخدام.
- **تحديثات آمنة** من داخل البرنامج، يُتحقق منها بـ SHA-256. تبقى إعداداتك ومحركاتك ونماذجك.

### المتطلبات
- **النظام:** Windows 10 (1809) أو Windows 11، ‏64-bit.
- **تحسين الصور:** كرت NVIDIA أو AMD أو Intel، أو المعالج فقط.
- **التعديل بالذكاء الاصطناعي:**
  - كرت NVIDIA مع CUDA (المختبَر: RTX 4070 Ti ‏12 GB).
  - نحو 16.3 GB مساحة للنماذج، تُنزَّل مرة واحدة ثم يعمل دون إنترنت.
  - ذاكرة RAM كافية: الذروة نحو 17 GB في الاختبار.
- **غير مدعوم للتعديل:** GTX 10 وAMD وIntel.

### التثبيت
1. نزّل `ZLM_Photo_AI_Full_Setup.exe` من [أحدث إصدار](https://github.com/z3yim/ZLM-Photo-AI/releases/latest)، وتحقق اختيارياً من بصمته في `SHA256SUMS.txt`.
2. شغّله. يثبّت للمستخدم الحالي دون صلاحيات المسؤول.
3. المستخدم الحالي يحدّث من داخل البرنامج: **التحديثات ← تنزيل وتثبيت**.

المثبتات غير موقّعة رقمياً حالياً، فقد يظهر تحذير SmartScreen. تحقق من البصمة بدل تعطيل الحماية.

</div>
