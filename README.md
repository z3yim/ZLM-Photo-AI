<div align="center">

<img src="docs/screenshots/app-icon.png" width="112" alt="ZLM Photo AI icon">

# ZLM Photo AI

**Local AI photo restoration, enlarging and editing for Windows, in English and Arabic.**<br>
Free. Your photos are processed on your own PC: no cloud, no subscription, no account.

<p dir="rtl" lang="ar"><b>ترميم الصور وتكبيرها وتعديلها بالذكاء الاصطناعي على جهازك، بالعربية والإنجليزية. مجاني، دون سحابة ولا اشتراك ولا حساب.</b></p>

[![Version](https://img.shields.io/github/v/release/z3yim/ZLM-Photo-AI?style=flat-square&label=version&color=0E7C86)](https://github.com/z3yim/ZLM-Photo-AI/releases/latest)
[![License](https://img.shields.io/badge/license-Freeware-555555?style=flat-square)](https://github.com/z3yim/ZLM-Photo-AI/releases/latest/download/LICENSE.txt)
[![Windows](https://img.shields.io/badge/Windows-10_%7C_11_x64-0078D4?style=flat-square&logo=windows&logoColor=white)](#requirements)
[![Updates](https://img.shields.io/badge/updates-signed_%2B_SHA--256-2EA44F?style=flat-square)](#security)

[![Download for Windows](https://img.shields.io/badge/%E2%AC%87_Download_for_Windows-0.6.2-0E7C86?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/z3yim/ZLM-Photo-AI/releases/latest/download/ZLM_Photo_AI_Full_Setup.exe)

[English](#english) · [العربية](#arabic) · [Security](#security)

</div>

![ZLM Photo AI 0.6.2 Horizon: a photo edited from a description, with three results to choose from](docs/screenshots/horizon-ai-edit-en.webp)

---

<a id="english"></a>

## English

### Overview
ZLM Photo AI 0.6.2 **Horizon** puts the photo in the middle and six jobs in one bar below it: **Restore, Enlarge, Clean,
Steady, Cut out** and **Edit**. The AI engines run on your own PC. Photos and descriptions are never uploaded.

### Features

| Feature | What it does |
|---|---|
| **Restore and enlarge** | VOSR 2.0, Real-ESRGAN, Real-ESRGAN Vulkan, SwinIR Large, or the standard method without AI. 1×, 2×, 4× or 8×, with strength, sharpness, noise and colour controls. |
| **Clean and steady** | FBCNN for JPEG compression damage, SCUNet for noise, NAFNet for motion blur. The photo keeps its size. |
| **Edit by description** | Write the change in **English or Arabic** and get **1 to 5 results** from FLUX.2 [klein] 4B on your NVIDIA card. Remove an object, change only one part, add up to 3 reference photos, or start from 100 ready descriptions. |
| **Cut out** | BiRefNet removes the background. BiRefNet Matting with ViTMatte keeps fine hair, fur and see-through edges. |
| **Smart selection** | Click an object and SAM 2.1 selects it. Also brush, rectangle, and an area that must not change. |
| **Protection** | Face protection, colour lock, and a try on a small part before the whole photo. |
| **Photo analysis** | Looks at the photo on your PC, suggests an engine and says why. It changes nothing by itself. |
| **Many photos** | One job for a whole set, with pause, cancel, retry of the failed ones and a report. |
| **History** | Undo, redo and return to any step. The original is never changed, and an unsaved result is never dropped without asking. |
| **Export** | PNG, JPG, WebP, TIFF, AVIF, BMP and HEIC. The colour profile is kept, and the place where the photo was taken is removed unless you ask to keep it. |
| **Engine manager** | Every engine is optional. Install, import, test, repair or remove it, and see its size and licence before any download. |

### Screenshots

| Start screen | Restore and enlarge |
|---|---|
| ![Start screen with six jobs](docs/screenshots/horizon-home-en.webp) | ![A blurred photo before and after VOSR 2.0](docs/screenshots/horizon-enhance-en.webp) |
| Six jobs, or drop a photo anywhere | Before and after, one line to drag |
| **Cut out, with fine hair** | **Smart selection** |
| ![Background removed around long curly hair](docs/screenshots/horizon-cutout-en.webp) | ![A cat selected with one click](docs/screenshots/horizon-select-en.webp) |
| BiRefNet Matting keeps fine hair | One click selects the whole cat |
| **Compare side by side** | **Many photos** |
| ![Original and result next to each other](docs/screenshots/horizon-compare-en.webp) | ![Eight photos ready for one job](docs/screenshots/horizon-batch-en.webp) |
| Original and result next to each other | One job for all, or own settings for one photo |
| **Engine manager** | **Export** |
| ![List of engines with size and state](docs/screenshots/horizon-engines-en.webp) | ![Export panel with format, size and privacy options](docs/screenshots/horizon-export-en.webp) |
| Size and state of every engine | Format, size, quality, photo information |

<sub>Taken from version 0.6.2. The photos were generated for testing and show no real person. Every result shown was made by the engines named above, on an NVIDIA RTX 4070 Ti. Results differ from photo to photo.</sub>

### ⬇️ Install (new users)
1. Download [**ZLM_Photo_AI_Full_Setup.exe**](https://github.com/z3yim/ZLM-Photo-AI/releases/latest/download/ZLM_Photo_AI_Full_Setup.exe).
2. Run it. It installs for the current user, without administrator rights.
3. On first start the app looks at your graphics card and offers the engines that suit it. You decide what to download.

> [!NOTE]
> The installers have no Windows code-signing certificate, so SmartScreen may show a warning. Check the SHA-256
> (see [Security](#security)) rather than turning your protection off.

### 🔄 Update (existing users)
- In the app: **Updates › Download & install**. Settings, engines and models are kept.
- Or run the Full setup over the version you have. An update that does not finish puts that version back.
- [ZLM_Photo_AI_Setup.exe](https://github.com/z3yim/ZLM-Photo-AI/releases/latest/download/ZLM_Photo_AI_Setup.exe) is the update file the app uses. It needs an installed app.

<a id="requirements"></a>

### 📋 Requirements

| | |
|---|---|
| **System** | Windows 10 (1809) or Windows 11, 64-bit, 1 GB free for the app. Engines need more space; the app shows how much before any download. |
| **Restore, enlarge, clean, cut out** | **NVIDIA** GTX 16, RTX 20 or newer. **Without a suitable card**, the standard method works on every PC, and Real-ESRGAN Vulkan on cards with a Vulkan driver. |
| **Edit by description** | NVIDIA GTX 16, RTX 20 or newer, and about 16.3 GB for the models, downloaded once. |
| **HEIC photos** | The HEIF and HEVC extensions of the Microsoft Store. |

**What was tested:** real processing was tested on an **NVIDIA RTX 4070 Ti** only. GTX 900 and GTX 10 support is experimental and was not
tried on a real card. AMD (Radeon RX 7000 and 9000) and Intel (Arc, Core Ultra) runtimes are offered, but were not tested on
real cards; the app tests them on your PC before it uses them.

### Privacy
Everything is processed on your PC. There is no telemetry, no advertising and no account. The app goes online only to check for
updates and for downloads you confirm. [Privacy policy](docs/legal/PRIVACY_POLICY_EN.md)

### Known limits
- Generative engines can invent details. The original details cannot be guaranteed.
- Edit only photos that you have the right to edit. Requests for explicit content are refused.

<a id="license"></a>

### ⚖️ License and credits
- **ZLM Photo AI** is free. © 2026 ZLM Software. The installers may be redistributed only unmodified and complete.
  Full terms: [LICENSE.txt](https://github.com/z3yim/ZLM-Photo-AI/releases/latest/download/LICENSE.txt).
- **No AI model is inside the installers.** Each one is downloaded from its authors' source after you confirm.
- FLUX.2 [klein] 4B, VOSR 2.0, SAM 2.1 and ViTMatte are licensed Apache-2.0, and BiRefNet MIT.
- The authors of Real-ESRGAN, SwinIR, FBCNN, SCUNet and NAFNet state no licence for their **weights**. The app says so before the
  download. Commercial use of these is not confirmed.
- Notices and sources: [THIRD_PARTY_NOTICES.txt](https://github.com/z3yim/ZLM-Photo-AI/releases/latest/download/THIRD_PARTY_NOTICES.txt) and
  [SOURCE_DISTRIBUTION.txt](https://github.com/z3yim/ZLM-Photo-AI/releases/latest/download/SOURCE_DISTRIBUTION.txt).

This repository holds the official [releases](https://github.com/z3yim/ZLM-Photo-AI/releases) and the update channel of the app, not its source code.

---

<a id="arabic"></a>

## العربية

<div dir="rtl" lang="ar">

![واجهة ZLM Photo AI 0.6.2 Horizon: تعديل صورة بالوصف مع ثلاث نتائج للاختيار](docs/screenshots/horizon-ai-edit-ar.webp)

### نظرة عامة
يضع ZLM Photo AI 0.6.2 بتصميم **Horizon** الصورة في الوسط، وتحتها شريط واحد بستة أعمال: **ترميم، وتكبير، وتنقية، وإزالة الاهتزاز، وإزالة الخلفية، وتعديل بالوصف**. تعمل محركات الذكاء على جهازك، ولا تُرفع أي صورة أو وصف.

### المميزات

| الميزة | ما تقدمه |
|---|---|
| **الترميم والتكبير** | محركات VOSR 2.0 وReal-ESRGAN وReal-ESRGAN Vulkan وSwinIR Large، أو الطريقة القياسية دون ذكاء. بحجم 1× أو 2× أو 4× أو 8×، مع التحكم بالقوة والحدة والضوضاء والألوان. |
| **التنقية وإزالة الاهتزاز** | محرك FBCNN لآثار ضغط JPEG، وSCUNet للضوضاء، وNAFNet لاهتزاز الحركة، مع بقاء مقاس الصورة. |
| **التعديل بالوصف** | اكتب التعديل **بالعربية أو الإنجليزية** واحصل على **1 إلى 5 نتائج** من FLUX.2 [klein] 4B على كرت NVIDIA لديك. أزل عنصراً، أو عدّل جزءاً فقط، أو أضف حتى 3 صور مرجعية، أو ابدأ من 100 وصف جاهز. |
| **إزالة الخلفية** | يزيل BiRefNet الخلفية، ويحافظ BiRefNet Matting مع ViTMatte على الشعر الدقيق والفرو والحواف الشفافة. |
| **التحديد الذكي** | انقر على العنصر فيحدده SAM 2.1. ومعه الفرشاة والمستطيل ومنطقة لا تتغير. |
| **الحماية** | حماية الوجه، وقفل الألوان، والتجربة على جزء صغير قبل الصورة كاملة. |
| **تحليل الصورة** | يفحص الصورة على جهازك ويقترح محركاً ويذكر السبب، ولا يغيّر شيئاً بنفسه. |
| **مجموعة صور** | مهمة واحدة لصور كثيرة، مع إيقاف مؤقت وإلغاء وإعادة للفاشلة وتقرير. |
| **السجل** | تراجع وإعادة وعودة إلى أي مرحلة. لا تتغير الصورة الأصلية، ولا تُحذف نتيجة غير محفوظة دون سؤالك. |
| **التصدير** | بصيغ PNG وJPG وWebP وTIFF وAVIF وBMP وHEIC. تبقى ملفات الألوان، ويُحذف موقع التصوير إلا إذا طلبت إبقاءه. |
| **مدير المحركات** | كل محرك اختياري. ثبّته أو استورده أو اختبره أو أصلحه أو أزله، ويظهر حجمه وترخيصه قبل أي تنزيل. |

### الصور

| شاشة البداية | الترميم والتكبير |
|---|---|
| ![شاشة البداية بستة أعمال](docs/screenshots/horizon-home-ar.webp) | ![صورة ضبابية قبل VOSR 2.0 وبعده](docs/screenshots/horizon-enhance-ar.webp) |
| ستة أعمال، أو اسحب صورة إلى أي مكان | قبل وبعد، بخط واحد تسحبه |
| **إزالة الخلفية مع الشعر الدقيق** | **التحديد الذكي** |
| ![إزالة الخلفية حول شعر طويل مجعد](docs/screenshots/horizon-cutout-ar.webp) | ![تحديد قطة بنقرة واحدة](docs/screenshots/horizon-select-ar.webp) |
| يحافظ BiRefNet Matting على الشعر الدقيق | نقرة واحدة تحدد القطة كاملة |
| **المقارنة جنباً إلى جنب** | **مجموعة صور** |
| ![الأصل والنتيجة متجاوران](docs/screenshots/horizon-compare-ar.webp) | ![ثماني صور جاهزة لمهمة واحدة](docs/screenshots/horizon-batch-ar.webp) |
| الأصل والنتيجة متجاوران | مهمة واحدة للكل، أو إعدادات خاصة بصورة |
| **مدير المحركات** | **التصدير** |
| ![قائمة المحركات بالحجم والحالة](docs/screenshots/horizon-engines-ar.webp) | ![لوحة التصدير بالصيغة والمقاس وخيارات الخصوصية](docs/screenshots/horizon-export-ar.webp) |
| حجم كل محرك وحالته | الصيغة والمقاس والجودة ومعلومات الصورة |

<sub>اللقطات من الإصدار 0.6.2. الصور مولّدة للاختبار ولا يظهر فيها شخص حقيقي. كل نتيجة ظاهرة أنتجتها المحركات المذكورة على كرت NVIDIA RTX 4070 Ti. تختلف النتائج من صورة إلى أخرى.</sub>

### ⬇️ التثبيت للمستخدم الجديد
1. نزّل الملف [**ZLM_Photo_AI_Full_Setup.exe**](https://github.com/z3yim/ZLM-Photo-AI/releases/latest/download/ZLM_Photo_AI_Full_Setup.exe).
2. شغّله. يُثبَّت للمستخدم الحالي دون صلاحيات المسؤول.
3. عند أول تشغيل يتعرف التطبيق على كرت الشاشة ويعرض المحركات المناسبة له، وأنت تختار ما يُنزَّل.

</div>

> [!NOTE]
> لا يحمل المثبتان شهادة توقيع من Windows، فقد يظهر تحذير SmartScreen. تحقق من البصمة في [قسم الأمان](#security) بدل تعطيل الحماية.

<div dir="rtl" lang="ar">

### 🔄 التحديث للمستخدم الحالي
- من داخل التطبيق: **التحديثات ‹ تنزيل وتثبيت**. تبقى الإعدادات والمحركات والنماذج.
- أو شغّل المثبت الكامل فوق النسخة الموجودة. وإذا لم يكتمل التحديث يعود الإصدار الذي كان لديك.
- الملف [ZLM_Photo_AI_Setup.exe](https://github.com/z3yim/ZLM-Photo-AI/releases/latest/download/ZLM_Photo_AI_Setup.exe) هو مثبت التحديث الذي يستخدمه التطبيق، ويحتاج إلى نسخة مثبتة.

### 📋 المتطلبات

| | |
|---|---|
| **النظام** | ويندوز 10 (1809) أو ويندوز 11 بنظام 64 بت، ومساحة 1 غيغابايت للتطبيق. تحتاج المحركات مساحة إضافية يعرضها التطبيق قبل أي تنزيل. |
| **الترميم والتكبير والتنقية وإزالة الخلفية** | كرت **NVIDIA** من GTX 16 أو RTX 20 أو أحدث. **ودون كرت مناسب** تعمل الطريقة القياسية على كل جهاز، ويعمل Real-ESRGAN Vulkan على الكروت التي تدعم Vulkan. |
| **التعديل بالوصف** | كرت NVIDIA من GTX 16 أو RTX 20 أو أحدث، ونحو 16.3 غيغابايت للنماذج تُنزَّل مرة واحدة. |
| **صور HEIC** | إضافتا HEIF وHEVC من متجر Microsoft. |

**ما اختُبر فعلاً:** اختُبرت المعالجة الفعلية على كرت **NVIDIA RTX 4070 Ti** فقط. دعم GTX 900 وGTX 10 تجريبي ولم يُجرَّب على كرت حقيقي. تتوفر بيئات لكروت AMD ‏(Radeon RX 7000 و9000) وIntel ‏(Arc وCore Ultra) ولم تُختبر على كروت حقيقية، ويختبرها التطبيق على جهازك قبل استخدامها.

### الخصوصية
كل المعالجة على جهازك، دون تتبع ولا إعلانات ولا حساب. لا يتصل التطبيق بالإنترنت إلا لفحص التحديثات وللتنزيلات التي توافق عليها. [سياسة الخصوصية](docs/legal/PRIVACY_POLICY_AR.md)

### قيود معروفة
- قد تضيف المحركات التوليدية تفاصيل غير حقيقية، ولا يمكن ضمان استعادة التفاصيل الأصلية.
- عدّل فقط الصور التي يحق لك تعديلها. وتُرفض طلبات المحتوى الصريح.

### ⚖️ الترخيص والحقوق
- تطبيق **ZLM Photo AI** مجاني، وحقوقه لـ ZLM Software ‏© 2026. لا يجوز إعادة توزيع المثبتات إلا كاملة ودون تعديل. النص الكامل في [LICENSE.txt](https://github.com/z3yim/ZLM-Photo-AI/releases/latest/download/LICENSE.txt).
- **لا يحتوي المثبتان على أي نموذج ذكاء.** يُنزَّل كل نموذج من مصدر مؤلفيه بعد موافقتك.
- نماذج FLUX.2 [klein] 4B وVOSR 2.0 وSAM 2.1 وViTMatte مرخّصة بـ Apache-2.0، ونموذج BiRefNet مرخّص بـ MIT.
- لم يعلن مؤلفو Real-ESRGAN وSwinIR وFBCNN وSCUNet وNAFNet ترخيصاً **لأوزانهم**. يوضح التطبيق ذلك قبل التنزيل، والاستخدام التجاري لها غير مؤكد.
- الإشعارات والمصادر في [THIRD_PARTY_NOTICES.txt](https://github.com/z3yim/ZLM-Photo-AI/releases/latest/download/THIRD_PARTY_NOTICES.txt) و[SOURCE_DISTRIBUTION.txt](https://github.com/z3yim/ZLM-Photo-AI/releases/latest/download/SOURCE_DISTRIBUTION.txt).

يضم هذا المستودع [الإصدارات الرسمية](https://github.com/z3yim/ZLM-Photo-AI/releases) وقناة تحديث التطبيق، ولا يضم كوده المصدري.

</div>

---

<a id="security"></a>

## 🛡️ Security and verification

- **Signed updates:** `ZLM_Photo_AI_Setup.exe` and `ZLM_Photo_AI_Full_Setup.exe` each have a `.zlmsig` publisher
  signature (ECDSA P-256, key `zlm-update-2026-01`). The app installs an update only if the signature and the SHA-256 match.
  This is ZLM Software's own update signature, not a Windows certificate.
- **Check a download yourself:** compare the result with
  [SHA256SUMS.txt](https://github.com/z3yim/ZLM-Photo-AI/releases/latest/download/SHA256SUMS.txt).
  ```powershell
  Get-FileHash .\ZLM_Photo_AI_Full_Setup.exe -Algorithm SHA256
  ```
- **Report a vulnerability privately:** see the [security policy](https://github.com/z3yim/.github/blob/main/SECURITY.md).

<div dir="rtl" lang="ar">

- **تحديثات موقّعة:** لكل من المثبتين توقيع ناشر `.zlmsig`، ولا يثبّت التطبيق أي تحديث إلا إذا طابق التوقيع وبصمة SHA-256. هذا توقيع خاص بتحديثات ZLM Software، وليس شهادة من Windows.
- **للتحقق بنفسك:** شغّل الأمر أعلاه في PowerShell، وطابق النتيجة مع ملف `SHA256SUMS.txt` في الإصدار.
- **للإبلاغ عن ثغرة بشكل خاص:** راجع [سياسة الأمان](https://github.com/z3yim/.github/blob/main/SECURITY.md).

</div>
