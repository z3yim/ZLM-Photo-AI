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

[![Download for Windows](https://img.shields.io/badge/%E2%AC%87_Download_for_Windows-0.7.1-0E7C86?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/z3yim/ZLM-Photo-AI/releases/latest/download/ZLM_Photo_AI_Full_Setup.exe)

[English](#english) · [العربية](#arabic) · [Security](#security)

</div>

![ZLM Photo AI 0.7.1: the start screen, with a noisy photo before and after the Smart job](docs/screenshots/lens-smart-en.webp)

---

<a id="english"></a>

## English

### Overview
ZLM Photo AI 0.7.1 **LENS Edition** fills the window with your photo: the jobs are on one side of it, the values of the open job on the
other. Press **Smart** and the app chooses the engines for your photo and your PC, or choose the job yourself: **Restore, Enlarge,
Clean, Steady, Light, Cut out, Background** and **Edit**. The AI engines run on your own PC. Photos and descriptions are never uploaded.

### Features

| Feature | What it does |
|---|---|
| **Smart** | One button. It chooses the engines and their order for each photo, says why, and leaves a photo that is fine as it is. Quality first, maximum quality, maximum speed or eco. |
| **Background Studio** | Soft blur, lens blur from f/1.2 to f/8 with a focus point, motion blur, light and colour, black and white behind people in colour, shadow, vignette, or another background. Each change is seen at once. |
| **Restore and enlarge** | VOSR 2.0, Kandinsky ImageSR 2.0, Real-ESRGAN, Real-ESRGAN Vulkan, SwinIR Large, or the standard method without AI. 1×, 2×, 4×, 8× or an exact size, with strength, sharpness, noise and colour controls. |
| **Old photos** | Repairs scratches and damage, restores contrast, and adds colour if you ask for it. The colours are a guess. |
| **Clean and steady** | FBCNN for JPEG compression damage, SCUNet for noise, NAFNet for motion blur. The photo keeps its size. |
| **Edit by description** | Write the change in **English or Arabic** and get **1 to 5 results** from FLUX.2 [klein] 4B. Remove an object, change only one part, widen the photo, add up to 3 reference photos, or start from 100 ready descriptions. |
| **Create a picture** | From a description, with no photo at all. |
| **Cut out** | BiRefNet removes the background. BiRefNet Matting with ViTMatte keeps fine hair, fur and see-through edges. |
| **Smart selection** | Click an object and SAM 2.1 selects it. Also brush, rectangle, and an area that must not change. |
| **Protection** | Faces, hair, clothes, colours and written text can be protected. Compare the engines on a small part before the whole photo. |
| **Many photos** | Several photos in tabs, or one job for a whole set that can go on after an interruption, with pause, cancel, retry of the failed ones and a report. |
| **History** | Undo and Redo are always in view and name their step. A film shows a small picture of every step, and returns to any of them. The original is never changed, and an unsaved result is never dropped without asking. |
| **Export** | PNG, JPG, WebP, TIFF, AVIF, BMP and HEIC. The colour profile is kept, and the place where the photo was taken is removed unless you ask to keep it. |
| **Check my PC** | Runs every installed engine and says why something is slow or fails. The report holds no photos or names. |
| **Engine manager** | Every engine is optional. Install, import, test, repair or remove it, and see its size and licence before any download. |

### Screenshots

| Restore | Cut out |
|---|---|
| ![A soft portrait before and after restoring](docs/screenshots/lens-restore-en.webp) | ![A portrait before and after its background was removed](docs/screenshots/lens-cut-en.webp) |
| VOSR 2.0 brings detail back | Fine strands of hair are kept |
| **Background Studio** | **Edit by description** |
| ![A portrait before and after a lens blur behind the person](docs/screenshots/lens-back-en.webp) | ![A portrait whose dress and background were changed by a sentence](docs/screenshots/lens-edit-en.webp) |
| Lens depth behind the person | Write what should change |
| **Light** | **Create a picture** |
| ![A dark portrait before and after balancing the light](docs/screenshots/lens-light-en.webp) | ![A picture made from the description beside it](docs/screenshots/lens-create-en.webp) |
| Shadows, light and colour | Made from your words |
| **Smart** | **Undo and Redo** |
| ![A photo with the plan of the Smart job below it](docs/screenshots/lens-plan-en.webp) | ![A photo with Undo and Redo buttons that name their steps](docs/screenshots/lens-undo-en.webp) |
| The plan and the time, before anything runs | Each button names its step |
| **Engine manager** | **Export** |
| ![List of engines with size and state](docs/screenshots/lens-engines-en.webp) | ![Export panel with format, size and privacy options](docs/screenshots/lens-export-en.webp) |
| Size and state of every engine | Format, size, quality, photo information |

<sub>Taken from version 0.7.1. Every person shown was generated; none is real. The before and after pictures of the start screen are results of the app's own engines on an NVIDIA RTX 4070 Ti. The last four screenshots show the interface with example content. Results differ from photo to photo.</sub>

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
| **Edit by description, create a picture** | NVIDIA GTX 16, RTX 20 or newer, and about 16.3 GB for the models, downloaded once. The app chooses another way for GTX 10, AMD and Intel cards with 6 GB of memory or more: about 5.7 GB, slower, and not yet tried on a real card of these. |
| **HEIC photos** | The HEIF and HEVC extensions of the Microsoft Store. |

**What was tested:** real processing was tested on an **NVIDIA RTX 4070 Ti** only. GTX 900 and GTX 10 support is experimental and was not
tried on a real card: the way for older cards was only simulated on the RTX 4070 Ti. AMD (Radeon RX 7000 and 9000) and Intel (Arc,
Core Ultra) runtimes are offered, but were not tested on real cards; the app tests them on your PC before it uses them.

### Privacy
Everything is processed on your PC. There is no telemetry, no advertising and no account. The app goes online only to check for
updates and for downloads you confirm. [Privacy policy](docs/legal/PRIVACY_POLICY_EN.md)

### Known limits
- Generative engines can invent details. The original details cannot be guaranteed.
- Strong motion blur cannot always be removed. If the result is damaged, the app keeps your photo and says so.
- Edit only photos that you have the right to edit. Requests for explicit content are refused.

<a id="license"></a>

### ⚖️ License and credits
- **ZLM Photo AI** is free. © 2026 ZLM Software. The installers may be redistributed only unmodified and complete.
  Full terms: [LICENSE.txt](https://github.com/z3yim/ZLM-Photo-AI/releases/latest/download/LICENSE.txt).
- **No AI model is inside the installers.** Each one is downloaded from its authors' source after you confirm.
- FLUX.2 [klein] 4B, VOSR 2.0, SAM 2.1, ViTMatte, Depth Anything 3 Small and PP-OCRv6 are licensed Apache-2.0, and BiRefNet and
  Kandinsky ImageSR 2.0 MIT.
- The authors of Real-ESRGAN, SwinIR, FBCNN, SCUNet and NAFNet state no licence for their **weights**. The app says so before the
  download. Commercial use of these is not confirmed.
- Notices and sources: [THIRD_PARTY_NOTICES.txt](https://github.com/z3yim/ZLM-Photo-AI/releases/latest/download/THIRD_PARTY_NOTICES.txt) and
  [SOURCE_DISTRIBUTION.txt](https://github.com/z3yim/ZLM-Photo-AI/releases/latest/download/SOURCE_DISTRIBUTION.txt).

This repository holds the official [releases](https://github.com/z3yim/ZLM-Photo-AI/releases) and the update channel of the app, not its source code.

---

<a id="arabic"></a>

## العربية

<div dir="rtl" lang="ar">

![شاشة البداية في ZLM Photo AI 0.7.1: صورة قبل الوضع الذكي وبعده](docs/screenshots/lens-smart-ar.webp)

### نظرة عامة
يملأ ZLM Photo AI 0.7.1 ‏**LENS** النافذة بصورتك: المهام في جهة منها، وقيم المهمة المفتوحة في الجهة الأخرى. اضغط **ذكي** فيختار التطبيق المحركات المناسبة لصورتك وجهازك، أو اختر العمل بنفسك: **ترميم، وتكبير، وتنقية، وإزالة الاهتزاز، وإضاءة، وإزالة الخلفية، والخلفية، وتعديل بالوصف**. تعمل محركات الذكاء على جهازك، ولا تُرفع أي صورة أو وصف.

### المميزات

| الميزة | ما تقدمه |
|---|---|
| **الوضع الذكي** | زر واحد يختار المحركات وترتيبها لكل صورة ويذكر السبب، ويترك الصورة السليمة كما هي. الجودة أولاً، أو أقصى جودة، أو أقصى سرعة، أو توفير. |
| **استوديو الخلفيات** | ضبابية ناعمة، وعدسة من f/1.2 إلى f/8 مع نقطة تركيز، وضبابية حركة، وضوء وألوان، وأبيض وأسود مع بقاء الأشخاص بالألوان، وظل، وتعتيم الأطراف، أو خلفية أخرى. يظهر كل تغيير فوراً. |
| **الترميم والتكبير** | محركات VOSR 2.0 وKandinsky ImageSR 2.0 وReal-ESRGAN وReal-ESRGAN Vulkan وSwinIR Large، أو الطريقة القياسية دون ذكاء. بحجم 1× أو 2× أو 4× أو 8× أو بمقاس محدد، مع التحكم بالقوة والحدة والضوضاء والألوان. |
| **الصور القديمة** | إصلاح الخدوش والتلف، واستعادة التباين، والتلوين إذا طلبته. والألوان مقدَّرة. |
| **التنقية وإزالة الاهتزاز** | محرك FBCNN لآثار ضغط JPEG، وSCUNet للضوضاء، وNAFNet لاهتزاز الحركة، مع بقاء مقاس الصورة. |
| **التعديل بالوصف** | اكتب التعديل **بالعربية أو الإنجليزية** واحصل على **1 إلى 5 نتائج** من FLUX.2 [klein] 4B. أزل عنصراً، أو عدّل جزءاً فقط، أو وسّع الصورة، أو أضف حتى 3 صور مرجعية، أو ابدأ من 100 وصف جاهز. |
| **إنشاء صورة** | من وصف فقط، دون أي صورة. |
| **إزالة الخلفية** | يزيل BiRefNet الخلفية، ويحافظ BiRefNet Matting مع ViTMatte على الشعر الدقيق والفرو والحواف الشفافة. |
| **التحديد الذكي** | انقر على العنصر فيحدده SAM 2.1. ومعه الفرشاة والمستطيل ومنطقة لا تتغير. |
| **الحماية** | حماية الوجوه والشعر والملابس والألوان والنصوص المكتوبة. وقارن المحركات على جزء صغير قبل الصورة كاملة. |
| **مجموعة صور** | عدة صور في تبويبات، أو مهمة واحدة لصور كثيرة تتابع عملها بعد الانقطاع، مع إيقاف مؤقت وإلغاء وإعادة للفاشلة وتقرير. |
| **السجل** | التراجع والإعادة ظاهران دائماً باسم الخطوة، وشريط يعرض صورة صغيرة لكل خطوة ويعيدك إلى أي منها. لا تتغير الصورة الأصلية، ولا تُحذف نتيجة غير محفوظة دون سؤالك. |
| **التصدير** | بصيغ PNG وJPG وWebP وTIFF وAVIF وBMP وHEIC. تبقى ملفات الألوان، ويُحذف موقع التصوير إلا إذا طلبت إبقاءه. |
| **تشخيص جهازي** | يشغّل كل محرك مثبت ويوضح سبب البطء أو الفشل. ولا يحتوي تقريره على صور أو أسماء. |
| **مدير المحركات** | كل محرك اختياري. ثبّته أو استورده أو اختبره أو أصلحه أو أزله، ويظهر حجمه وترخيصه قبل أي تنزيل. |

### الصور

| الترميم | إزالة الخلفية |
|---|---|
| ![صورة وجه قبل الترميم وبعده](docs/screenshots/lens-restore-ar.webp) | ![صورة قبل إزالة خلفيتها وبعدها](docs/screenshots/lens-cut-ar.webp) |
| يعيد VOSR 2.0 التفاصيل | تبقى خصلات الشعر الدقيقة |
| **استوديو الخلفيات** | **التعديل بالوصف** |
| ![صورة قبل ضبابية العدسة خلف الشخص وبعدها](docs/screenshots/lens-back-ar.webp) | ![صورة تغيّر ثوبها وخلفيتها بجملة](docs/screenshots/lens-edit-ar.webp) |
| عمق عدسة خلف الشخص | اكتب ما تريد تغييره |
| **الإضاءة** | **إنشاء صورة** |
| ![صورة معتمة قبل ضبط الإضاءة وبعده](docs/screenshots/lens-light-ar.webp) | ![صورة أُنشئت من الوصف الظاهر بجانبها](docs/screenshots/lens-create-ar.webp) |
| الظلال والإضاءة والألوان | من كلماتك |
| **الوضع الذكي** | **التراجع والإعادة** |
| ![صورة وتحتها خطة الوضع الذكي](docs/screenshots/lens-plan-ar.webp) | ![صورة مع زري التراجع والإعادة وعليهما اسم الخطوة](docs/screenshots/lens-undo-ar.webp) |
| الخطة والوقت قبل بدء أي عمل | يذكر كل زر اسم خطوته |
| **مدير المحركات** | **التصدير** |
| ![قائمة المحركات بالحجم والحالة](docs/screenshots/lens-engines-ar.webp) | ![لوحة التصدير بالصيغة والمقاس وخيارات الخصوصية](docs/screenshots/lens-export-ar.webp) |
| حجم كل محرك وحالته | الصيغة والمقاس والجودة ومعلومات الصورة |

<sub>اللقطات من الإصدار 0.7.1. كل شخص ظاهر فيها مولّد وليس حقيقياً. صور قبل وبعد في شاشة البداية نتائج محركات التطبيق نفسها على كرت NVIDIA RTX 4070 Ti. اللقطات الأربع الأخيرة تعرض الواجهة بمحتوى للتوضيح. تختلف النتائج من صورة إلى أخرى.</sub>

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
| **التعديل بالوصف وإنشاء صورة** | كرت NVIDIA من GTX 16 أو RTX 20 أو أحدث، ونحو 16.3 غيغابايت للنماذج تُنزَّل مرة واحدة. ويختار التطبيق مساراً آخر لكروت GTX 10 وAMD وIntel بذاكرة 6 غيغابايت أو أكثر: نحو 5.7 غيغابايت، وهو أبطأ، ولم يُجرَّب بعد على كرت فعلي منها. |
| **صور HEIC** | إضافتا HEIF وHEVC من متجر Microsoft. |

**ما اختُبر فعلاً:** اختُبرت المعالجة الفعلية على كرت **NVIDIA RTX 4070 Ti** فقط. دعم GTX 900 وGTX 10 تجريبي ولم يُجرَّب على كرت حقيقي، ومسار الكروت الأقدم اختُبر بالمحاكاة فقط على RTX 4070 Ti. تتوفر بيئات لكروت AMD ‏(Radeon RX 7000 و9000) وIntel ‏(Arc وCore Ultra) ولم تُختبر على كروت حقيقية، ويختبرها التطبيق على جهازك قبل استخدامها.

### الخصوصية
كل المعالجة على جهازك، دون تتبع ولا إعلانات ولا حساب. لا يتصل التطبيق بالإنترنت إلا لفحص التحديثات وللتنزيلات التي توافق عليها. [سياسة الخصوصية](docs/legal/PRIVACY_POLICY_AR.md)

### قيود معروفة
- قد تضيف المحركات التوليدية تفاصيل غير حقيقية، ولا يمكن ضمان استعادة التفاصيل الأصلية.
- لا يمكن دائماً إزالة الاهتزاز الشديد. وإذا كانت النتيجة تالفة يُبقي التطبيق صورتك ويخبرك.
- عدّل فقط الصور التي يحق لك تعديلها. وتُرفض طلبات المحتوى الصريح.

### ⚖️ الترخيص والحقوق
- تطبيق **ZLM Photo AI** مجاني، وحقوقه لـ ZLM Software ‏© 2026. لا يجوز إعادة توزيع المثبتات إلا كاملة ودون تعديل. النص الكامل في [LICENSE.txt](https://github.com/z3yim/ZLM-Photo-AI/releases/latest/download/LICENSE.txt).
- **لا يحتوي المثبتان على أي نموذج ذكاء.** يُنزَّل كل نموذج من مصدر مؤلفيه بعد موافقتك.
- نماذج FLUX.2 [klein] 4B وVOSR 2.0 وSAM 2.1 وViTMatte وDepth Anything 3 Small وPP-OCRv6 مرخّصة بـ Apache-2.0، ونموذجا BiRefNet وKandinsky ImageSR 2.0 مرخّصان بـ MIT.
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
