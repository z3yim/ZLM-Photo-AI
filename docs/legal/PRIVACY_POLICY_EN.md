# ZLM Photo AI — Privacy Policy

Terms version 1.4 • Effective 2026-12-27

Copyright © 2026 ZLM Software

This policy describes what ZLM Photo AI actually does with your data. It was written from the app's source code (version 0.5.3 and later) and is checked again for every release.

## 1. Summary

- Your photos are processed **only on your PC**. No image, file name, prompt or personal data is uploaded by the app.
- There is **no telemetry**, no analytics, no advertising, no account and no tracking identifier.
- The app connects to the internet only to check for updates and to download the updates, AI engines and models that you confirm.
- ZLM Software does not receive, collect or sell any data about you.

## 2. Your photos, prompts and metadata

- Images you open are read from your disk and processed in memory and by the local AI engine. The local engine (ComfyUI) is started by the app and listens only on 127.0.0.1 (your own PC, port 8190 or the next free one); it is not reachable from the network.
- During a job, a working copy of the image is written to the app's private folder `%LOCALAPPDATA%\ZLM\PhotoAI\engine-io` and deleted after the job.
- Your original file is never changed. An export never replaces a file that exists: the new file gets a number.
- Exported images (PNG, JPG, WebP, TIFF, AVIF, HEIC) keep the colour profile and, unless you turn it off when you export, the photo's information (EXIF, for example the camera model, the date and the exposure). The location (GPS) and the maker's private data are removed. The location is kept only if you turn on "Keep the location (GPS)" for that export; the switch is off every time. The image is rotated according to its EXIF orientation when it is opened.
- Your editing steps stay in memory while the photo is open. When there are many, the older ones are kept in the app's private folder `%LOCALAPPDATA%\ZLM\PhotoAI\temp` (at most 4 GB) and deleted when you close that photo or the app. When several photos are open, the ones you are not looking at are kept there too, and are removed in the same way.
- The photo analysis and the face protection run on your PC only. The app uses the face finder that is part of Windows to learn where faces are in the open photo, not who they belong to. These positions stay in memory while the photo is open; they are not saved or sent. When a local text finder is installed, the app also learns where written text is, to protect it; it does not read the text.
- When you process many photos, the app keeps the list of their file paths and settings in `%LOCALAPPDATA%\ZLM\PhotoAI\batch.json`, so that you can continue after an interruption. The photos themselves are not copied. The list is removed when the work is finished or when you clear it.
- AI Edit prompts are processed locally. Your favourites, your own prompts and the 20 most recent prompts are saved in `%LOCALAPPDATA%\ZLM\PhotoAI\ai-edit\prompts.json`.

## 3. Network connections

| Destination | Why | When | Can it be turned off? |
|---|---|---|---|
| api.github.com (repository z3yim/ZLM-Photo-AI) | Look up the latest release and its signature; look up the previous release for "Restore previous version" | At start-up (about 2.5 s after the window opens) if "Check for updates on startup" is on (default), and when you press Updates or Restore | Yes: Settings › Updates. Manual checks happen only when you ask |
| github.com, objects.githubusercontent.com, release-assets.githubusercontent.com | Download an update or previous version you chose; the ComfyUI runtime (Comfy-Org/ComfyUI); Real-ESRGAN, SwinIR, FBCNN and SCUNet weights; Real-ESRGAN ncnn Vulkan; stable-diffusion.cpp | Only after you confirm the download | Yes: do not confirm; the CPU engine needs no download |
| raw.githubusercontent.com (repository ylchen333/ComfyUI-VOSR2) | Download the VOSR 2.0 node source files (about 110 KB, pinned commit and SHA-256) | During the AI runtime installation you confirmed, or a Repair you start, when no copy of the node is already on your PC | Yes: do not install the AI runtime |
| huggingface.co and its download servers (*.hf.co) | FLUX.2 [klein] 4B and the safety classifier for AI Edit; VOSR 2.0 model files (CSWRY/VOSR), downloaded by the app on the first use of VOSR; BiRefNet, BiRefNet HR-matting, ViTMatte, SAM 2.1, Depth Anything 3, PP-OCRv6 and Kandinsky ImageSR 2.0 weights; on cards that need them, the Q4 files of FLUX.2 [klein] and Qwen3 | Only after you confirm the AI Edit installation, the first VOSR use or the download of the model | Yes: do not install AI Edit or use these engines |
| drive.usercontent.google.com (Google Drive) | NAFNet weights, from the link its authors publish | Only after you confirm the download | Yes: do not install NAFNet |
| files.pythonhosted.org (PyPI) | Five Python packages that AI Edit needs | During the AI Edit installation you confirmed | Yes: do not install AI Edit |

What these services can see: your **IP address**, the time of the request, the file requested, and a user-agent header (the app sends "ZLM-Photo-AI"; the VOSR download uses the Hugging Face library's header with software version numbers). Under the UAE Personal Data Protection Law (Federal Decree-Law No. 45 of 2021) an IP address can be personal data. The app sends no account, cookie, image or device identifier. These services are run by third parties, may store data outside the UAE and have their own privacy policies:

- GitHub: https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement
- Hugging Face: https://huggingface.co/privacy
- Google: https://policies.google.com/privacy
- PyPI (Python Software Foundation): https://policies.python.org/pypi.org/Privacy-Notice/

Links you click in the app (for example "Official releases" or links in these documents) open in your web browser. Nothing else connects to the internet.

## 4. Data stored on your PC

- **Settings**: Windows registry, `HKEY_CURRENT_USER\Software\ZLM\PhotoAI` (language, theme, update and engine options, Storage & Cleanup options, AI Edit options, and `legal_accepted_version` / `legal_accepted_at` when you accept these Terms).
- **App data**: `%LOCALAPPDATA%\ZLM\PhotoAI`:
  - `engines.json`: engine test results, hardware check cache, update history and start-up status, and, while "Learn from this PC" is on, the time and the errors of each engine on your PC (no photos, file names or descriptions). You can turn this off and clear it in Settings › Performance;
  - `engines\` and `shared-models\`: downloaded AI runtimes and models;
  - `ai-edit\`: AI Edit packages and your prompts;
  - `engine_folder_approvals.json`: AI engine folders you chose to keep using although other Windows accounts can change them, with a fingerprint of their permissions (no file contents);
  - `logs\`: error and engine logs; your user folder is replaced by `%USERPROFILE%`; kept at most 7 days / 50 MB;
  - `cache\` (at most 30 days / 512 MB), `temp\`, `engine-io\`, `downloads\` (partial downloads) and `updates\` (installer copies for rollback).
- To check compatibility, the app reads your graphics card, driver, memory and Windows version locally. This is shown in the System report and is not sent anywhere. If you copy the report and share it, you decide what to share. The report of "Check my PC" holds no photos, descriptions, names or folders, and is saved only where you choose.
- To make sure the AI engine is the one you chose, the app reads locally which program answers on its port and who can change the engine folder. It changes nothing and sends nothing.

## 5. Deleting your data

- Settings › Maintenance › Storage & Cleanup removes temporary files, logs and cache.
- Uninstalling (Windows Settings › Apps) asks whether to delete the app data too (default: No). Your images and an external ComfyUI folder are never deleted.
- You can also delete the folder `%LOCALAPPDATA%\ZLM\PhotoAI` and the registry key `HKEY_CURRENT_USER\Software\ZLM\PhotoAI` yourself.

## 6. What the app does not do

No telemetry, no crash reports sent automatically, no advertising, no sale of data, no background service, no start with Windows, no change to Windows settings, and no access to browser data.

## 7. Your rights and contact

Because ZLM Software does not receive your data, there is normally nothing it holds about you to access, correct or delete. For any privacy question: https://github.com/z3yim/ZLM-Photo-AI/issues (do not post private data there). Security reports: https://github.com/z3yim/ZLM-Photo-AI/security/policy

ZLM Photo AI • Terms version 1.4 • Copyright © 2026 ZLM Software
