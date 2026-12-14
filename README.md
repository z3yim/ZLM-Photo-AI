<div align="center">

<img src="docs/screenshots/app-icon.png" width="112" alt="ZLM Photo AI icon">

# ZLM Photo AI

**Local AI photo enhancement and editing for Windows, in English and Arabic.**<br>
Restore and upscale photos, or edit them with a text prompt, on your own GPU. No cloud, no subscription, no account.

<p dir="rtl" lang="ar"><b>تحسين الصور وتعديلها بالذكاء الاصطناعي على جهازك، بالعربية والإنجليزية، دون سحابة ولا اشتراك ولا حساب.</b></p>

[![Version](https://img.shields.io/github/v/release/z3yim/ZLM-Photo-AI?style=flat-square&label=version&color=0E7C86)](https://github.com/z3yim/ZLM-Photo-AI/releases/latest)
[![License](https://img.shields.io/badge/license-Freeware-555555?style=flat-square)](https://github.com/z3yim/ZLM-Photo-AI/releases/latest/download/LICENSE.txt)
[![Windows](https://img.shields.io/badge/Windows-10_%7C_11_x64-0078D4?style=flat-square&logo=windows&logoColor=white)](#requirements)
[![Updates](https://img.shields.io/badge/updates-signed_%2B_SHA--256-2EA44F?style=flat-square)](#security)

[![Download for Windows](https://img.shields.io/badge/%E2%AC%87_Download_for_Windows-latest-0A5C63?style=for-the-badge&logo=windows&logoColor=white&labelColor=0E7C86)](https://github.com/z3yim/ZLM-Photo-AI/releases/latest/download/ZLM_Photo_AI_Full_Setup.exe)

[English](#english) · [العربية](#arabic) · [Security](#security)

</div>

![ZLM Photo AI, Aurora design: AI Edit](docs/screenshots/aurora-edit-en.png)

---

<a id="english"></a>

## English

### Overview
ZLM Photo AI restores, upscales and edits photos with AI models that run on your own PC. All processing is local:
photos and prompts are never uploaded.

> [!IMPORTANT]
> **0.5.3 is a security update, recommended for all users.** Updates are now installed only if they carry the
> ZLM Software publisher signature. Interface, tools, engines, models and settings are unchanged.

### Features

| Feature | What it does |
|---|---|
| **AI Enhance** | Restore and upscale photos with VOSR 2.0, Real-ESRGAN, Real-ESRGAN Vulkan, SwinIR Large or Standard CPU. Adjustable sharpness, noise reduction, colour and AI blend, with a hair / detail area selection. |
| **AI Edit** | Describe a change in **Arabic or English** and get **1–5 results** from **FLUX.2 [klein] 4B**, locally on an NVIDIA GPU. Apply a result as the next step, then undo or reset at any time; the original is never changed. |
| **100 ready-made prompts** | 10 categories: backgrounds, lighting, clothes, photo cleanup, colours, realism, face & hair, cinematic, song / YouTube covers and professional photography. Search, favourites, recently used and your own prompts. |
| **Precise control** | Paint an edit area (only that part changes) or a protected area (pixels kept exactly); seed; up to 3 reference photos. |
| **AI Engine Manager** | Detects your GPU, then downloads, tests, verifies, repairs and removes engines. An engine is marked ready only after a real test on your PC. |
| **Storage & Cleanup** | Removes only the app's own temporary files. Manual items are grouped, with select all / deselect all and a separate confirmation for high-impact items. |
| **Aurora design** (0.5.2) | Aurora light behind glass panels, dark and light, English and Arabic (right-to-left), in every window. The effects are drawn on the CPU, move at most 6 times a second and stop while a task runs, when minimised, on battery and when Windows animations are off. |
| **Private by design** | All processing is local, no telemetry; the network is used only for update checks and the downloads you confirm. |
| **Safe updates** | Signed in-app updates verified with SHA-256; settings, engines and models are kept, and "Restore previous version" is available. |

### Screenshots

| AI Enhance | AI Edit (Arabic interface) |
|---|---|
| ![AI Enhance](docs/screenshots/aurora-enhance-en.png) | ![AI Edit in Arabic](docs/screenshots/aurora-edit-ar.png) |
| **Light theme** | **AI Enhance (Arabic interface)** |
| ![Light theme](docs/screenshots/aurora-edit-en-light.png) | ![AI Enhance in Arabic](docs/screenshots/aurora-enhance-ar.png) |
| **Settings** | **AI Engine Manager** |
| ![Settings](docs/screenshots/aurora-settings-en.png) | ![AI Engine Manager](docs/screenshots/aurora-engine-manager-en.png) |

<sub>The AI Edit result shown is a real FLUX.2 [klein] 4B output from the 0.5.1 GPU tests (new background, same person).</sub>

### ⬇️ Install (new users)
1. Download **ZLM_Photo_AI_Full_Setup.exe** with the button above.
2. Run it. It installs for the current user, without administrator rights.
3. The installers are not code-signed yet, so Windows SmartScreen may show a warning. Check the SHA-256
   (see [Security](#security)) rather than disabling your protection.

> [!NOTE]
> `ZLM_Photo_AI_Setup.exe` is the update installer used by the app for existing installations. New users need the Full setup.

### 🔄 Update (existing users)
- In the app: **Updates › Download & install**. Settings, AI runtimes and models are kept; no reinstall is needed.
- **Restore previous version** in the app can return to the official 0.5.1 or 0.5.2 installer.

<a id="requirements"></a>

### 📋 Requirements

| | |
|---|---|
| **System** | Windows 10 (1809) or Windows 11, 64-bit, 1 GB free for the app |
| **AI Enhance** | NVIDIA, AMD or Intel graphics, or CPU only |
| **AI Edit** | NVIDIA GPU with CUDA (tested: RTX 4070 Ti 12 GB).<br>About 16.3 GB free disk space for the models (downloaded once, then offline).<br>Enough RAM: about 17 GB peak in testing. |

AI Edit is not supported on GTX 10-series, AMD or Intel GPUs. Other hardware has not been tested yet; see the release notes.

### Known limits
- The window keeps the native Windows title bar, coloured to match, so Snap, resizing and accessibility work as before.
- The interface uses the Windows fonts Segoe UI Variable / Segoe UI (Segoe UI on Windows 10).
- AI Edit needs an NVIDIA GPU with CUDA; GTX 10-series, AMD and Intel GPUs are not supported for AI Edit.
- The installers are not code-signed yet.

### Releases
Every version, its installers, checksums and notes are on the [Releases page](https://github.com/z3yim/ZLM-Photo-AI/releases).
This repository hosts the official releases and the update channel used by the app.

<a id="license"></a>

### ⚖️ License and credits
- **ZLM Photo AI:** © 2026 ZLM Software. Free to use; the installers may be redistributed only unmodified and complete.
  Full terms: `LICENSE.txt` in every release.
- FLUX.2 [klein] 4B and the local safety model are licensed Apache-2.0.
- Third-party notices and source information come with every release: `THIRD_PARTY_NOTICES.txt` and `SOURCE_DISTRIBUTION.txt`.

---

<a id="arabic"></a>

## العربية

<div dir="rtl" lang="ar">

### نظرة عامة
يرمّم ZLM Photo AI الصور ويكبّرها ويعدّلها بنماذج ذكاء اصطناعي تعمل على جهازك. كل المعالجة محلية، ولا تُرفع أي صورة أو وصف.

</div>

> [!IMPORTANT]
> **الإصدار 0.5.3 تحديث أمني يُنصح به لجميع المستخدمين.** أصبحت التحديثات لا تُثبَّت إلا إذا حملت توقيع ناشر ZLM Software. ولا تتغير الواجهة ولا الأدوات ولا المحركات ولا النماذج ولا الإعدادات.

<div dir="rtl" lang="ar">

![ZLM Photo AI بتصميم Aurora: التعديل بالذكاء الاصطناعي](docs/screenshots/aurora-edit-ar.png)

### المميزات

| الميزة | ما تقدمه |
|---|---|
| **تحسين الصور** | ترميم الصور وتكبيرها بمحركات VOSR 2.0 وReal-ESRGAN وReal-ESRGAN Vulkan وSwinIR Large، أو بالمعالج فقط. مع الحدة وتقليل الضوضاء والألوان، وتحديد منطقة الشعر والتفاصيل. |
| **التعديل بالذكاء الاصطناعي** | اكتب التعديل **بالعربية أو الإنجليزية** واحصل على **1 إلى 5 نتائج** من محرك **FLUX.2 [klein] 4B**، محليًا على كرت NVIDIA. طبّق النتيجة كخطوة جديدة وتراجع متى شئت، والأصل لا يتغير. |
| **100 أمر جاهز** | عشر فئات: الخلفيات والإضاءة والملابس وتنظيف الصور والألوان والواقعية والوجه والشعر والأجواء السينمائية وأغلفة الأغاني ويوتيوب والتصوير الاحترافي. مع البحث والمفضلة والأحدث وأوامرك الخاصة. |
| **تحكم دقيق** | تلوين منطقة التعديل أو منطقة محمية، والبذرة، وحتى 3 صور مرجعية. |
| **مدير محركات الذكاء** | يكتشف كرتك، وينزّل المحركات ويختبرها ويصلحها. لا يُعلَّم أي محرك "جاهز" إلا بعد اختبار فعلي على جهازك. |
| **التخزين والتنظيف** | يحذف فقط ملفات البرنامج المؤقتة. العناصر اليدوية مجمّعة مع "تحديد الكل" و"إلغاء تحديد الكل"، وتأكيد مستقل للعناصر عالية الأثر. |
| **تصميم Aurora** (0.5.2) | ضوء شفق خلف ألواح زجاجية، بالوضعين الداكن والفاتح وباللغتين، في كل النوافذ. المؤثرات تُرسم على المعالج، وتتحرك 6 مرات في الثانية كحد أقصى، وتتوقف أثناء المهام وعند التصغير وعلى البطارية وعند إيقاف حركات Windows. |
| **خصوصيتك محفوظة** | كل المعالجة على جهازك ولا قياس استخدام، والإنترنت فقط للتحقق من التحديثات وللتنزيلات التي توافق عليها. |
| **تحديثات آمنة** | تحديثات موقّعة من داخل البرنامج يُتحقق منها ببصمة SHA-256، وتبقى الإعدادات والمحركات والنماذج، مع ميزة "استعادة الإصدار السابق". |

| تحسين الصور | التخزين والتنظيف |
|---|---|
| ![تحسين الصور](docs/screenshots/aurora-enhance-ar.png) | ![التخزين والتنظيف](docs/screenshots/aurora-cleanup-ar.png) |

<sub>نتيجة التعديل الظاهرة ناتج فعلي من FLUX.2 [klein] 4B من اختبارات الإصدار 0.5.1 على كرت الشاشة.</sub>

### ⬇️ التثبيت للمستخدم الجديد
1. نزّل الملف **ZLM_Photo_AI_Full_Setup.exe** من زر التنزيل أعلاه.
2. شغّله. يُثبَّت للمستخدم الحالي دون صلاحيات المسؤول.
3. المثبتات غير موقّعة رقميًا حتى الآن، فقد يظهر تحذير SmartScreen. تحقق من البصمة في [قسم الأمان](#security) بدل تعطيل الحماية.

</div>

> [!NOTE]
> الملف `ZLM_Photo_AI_Setup.exe` مثبت تحديث يستخدمه البرنامج للتثبيتات الموجودة. المستخدم الجديد يحتاج المثبت الكامل.

<div dir="rtl" lang="ar">

### 🔄 التحديث للمستخدم الحالي
- من داخل البرنامج: **التحديثات ‹ تنزيل وتثبيت**. تبقى الإعدادات ومحركات الذكاء والنماذج، ولا حاجة لإعادة التثبيت.
- ميزة **استعادة الإصدار السابق** في البرنامج تعيدك إلى المثبت الرسمي 0.5.1 أو 0.5.2.

### 📋 المتطلبات

| | |
|---|---|
| **النظام** | ويندوز 10 (1809) أو ويندوز 11 بنظام 64 بت، ومساحة 1 غيغابايت للبرنامج |
| **تحسين الصور** | كرت NVIDIA أو AMD أو Intel، أو المعالج فقط |
| **التعديل بالذكاء الاصطناعي** | كرت NVIDIA مع CUDA (المختبَر: RTX 4070 Ti بذاكرة 12 غيغابايت).<br>نحو 16.3 غيغابايت للنماذج، تُنزَّل مرة واحدة ثم يعمل دون إنترنت.<br>ذاكرة كافية: الذروة نحو 17 غيغابايت في الاختبار. |

التعديل بالذكاء الاصطناعي غير مدعوم على كروت GTX 10 وAMD وIntel.

### قيود معروفة
- يبقى شريط عنوان Windows الأصلي بألوان متناسقة، فيعمل Snap وتغيير الحجم وأدوات الوصول كما كانت.
- الواجهة تستخدم خطوط Windows ‏(Segoe UI Variable / Segoe UI)، وعلى ويندوز 10 خط Segoe UI.
- التعديل بالذكاء الاصطناعي يحتاج كرت NVIDIA مع CUDA.
- المثبتات غير موقّعة رقميًا حتى الآن.

### ⚖️ الترخيص والحقوق
- **برنامج ZLM Photo AI:** جميع الحقوق محفوظة لـ ZLM Software ‏© 2026. الاستخدام مجاني، ولا يجوز إعادة توزيع المثبتات إلا كاملة ودون تعديل. النص الكامل في ملف `LICENSE.txt` المرفق بكل إصدار.
- محرك FLUX.2 [klein] 4B ونموذج الأمان المحلي مرخّصان بـ Apache-2.0.
- إشعارات الطرف الثالث ومعلومات المصدر مرفقة بكل إصدار: `THIRD_PARTY_NOTICES.txt` و`SOURCE_DISTRIBUTION.txt`.

</div>

---

<a id="security"></a>

## 🛡️ Security and verification

- **Signed updates:** `ZLM_Photo_AI_Setup.exe` and `ZLM_Photo_AI_Full_Setup.exe` each have a `.zlmsig` publisher
  signature (ECDSA P-256, key `zlm-update-2026-01`). The app installs an update only if the signature and the SHA-256 match.
- **Check a download yourself:** compare the result with `SHA256SUMS.txt` in the release.
  ```powershell
  Get-FileHash .\ZLM_Photo_AI_Full_Setup.exe -Algorithm SHA256
  ```
- **Report a vulnerability privately:** see the [security policy](https://github.com/z3yim/.github/blob/main/SECURITY.md).

<div dir="rtl" lang="ar">

- **تحديثات موقّعة:** لكل من المثبتين توقيع ناشر `.zlmsig`، ولا يثبّت البرنامج أي تحديث إلا إذا طابق التوقيع وبصمة SHA-256.
- **للتحقق بنفسك:** شغّل الأمر أعلاه في PowerShell، وطابق النتيجة مع ملف `SHA256SUMS.txt` في الإصدار.
- **للإبلاغ عن ثغرة بشكل خاص:** راجع [سياسة الأمان](https://github.com/z3yim/.github/blob/main/SECURITY.md).

</div>
