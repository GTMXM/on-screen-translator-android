# مترجم الشاشة | Screen Translator

## العربية

تطبيق أندرويد مجاني لترجمة النصوص الظاهرة على الشاشة، مع أوضاع لترجمة الشاشة والنص والصوت والكاميرا. هذا المستودع يوفّر معلومات التطبيق وملف APK للتثبيت المباشر؛ لا يحتوي على ملفات المشروع أو الشيفرة الأصلية.

### المميزات

- ترجمة النص الظاهر فوق التطبيقات والألعاب باستخدام زر عائم.
- ترجمة الشاشة كاملة أو مناطق يحددها المستخدم.
- ترجمة النص والصوت والصور بالكاميرا.
- ترجمة دون اتصال للغات التي تتوفر حزمها على الجهاز، إضافة إلى محركات ترجمة عبر الإنترنت.
- إرسال بلاغ عن مشكلة أو اقتراح تحسين اختياريًا.
- مجاني، بلا إعلانات أو مشتريات أو اشتراكات.

### التنزيل والتثبيت

1. افتح [أحدث إصدار](https://github.com/GTMXM/on-screen-translator-android/releases/latest) ونزّل ملف APK.
2. افتح الملف على هاتف أندرويد واسمح لمتصفحك أو مدير الملفات بتثبيت التطبيقات من هذا المصدر عند طلب ذلك.
3. افتح التطبيق وامنحه الأذونات المطلوبة عند استخدام الميزات المعنية، مثل الظهور فوق التطبيقات والتقاط الشاشة. الكاميرا والميكروفون مطلوبان عند استخدام الترجمة بهما.

يتطلب Android 8.0 (API 26) أو أحدث. ملف APK الحالي يدعم معمارية `arm64-v8a`.

**عن الإصدار 1.0:** APK مبني بإعداد Release من ملفات المصدر الحالية نفسها التي أُنتجت منها نسخة الهاتف 1.0، دون تعديل وظائف التطبيق. ليس الملف نفسه بايتًا ببايت؛ إنه موقّع كتطبيق Release وغير قابل للتصحيح.

### لقطات من التطبيق

| الشاشة الرئيسية | ترجمة النص والصوت والكاميرا |
|---|---|
| ![الشاشة الرئيسية](assets/screenshots/01_home_screen_translation.png) | ![ترجمة النص والصوت والكاميرا](assets/screenshots/02_text_voice_camera_translation.png) |

| اللغات دون اتصال | الإعدادات |
|---|---|
| ![اللغات دون اتصال](assets/screenshots/03_free_offline_languages.png) | ![الإعدادات](assets/screenshots/04_clean_settings.png) |

### الخصوصية والدعم

- [سياسة الخصوصية باللغتين](PRIVACY-POLICY.html) توضّح الأذونات ومعالجة البيانات.
- عند إرسال بلاغ اختياري، يُرسل نص الرسالة ونوعها، وقد تُرفق معلومات تشخيصية. يمر البلاغ عبر Cloudflare ويُوجّه إلى المطوّر عبر بوت Telegram. لا تضع معلومات حساسة في البلاغ.
- لا تُرفع صور الشاشة أو صور الكاميرا ضمن ميزة الترجمة وفق سياسة الخصوصية.

راجع [سجل التغييرات](CHANGELOG.md) وبصمة SHA-256 المرفقة مع الإصدار.

---

## English

Screen Translator is a free Android app for translating on-screen text, with screen, text, voice, and camera translation modes. This repository provides app information and a direct-install APK; it does not contain the source project or original source code.

### Features

- Translate text displayed over other apps and games with a floating button.
- Translate the full screen or user-selected regions.
- Translate typed text, voice, and text found in camera images.
- Use offline translation for language packs available on the device, as well as online translation engines.
- Optionally send a bug report or feature suggestion.
- Free, with no ads, purchases, or subscriptions.

### Download and install

1. Open the [latest release](https://github.com/GTMXM/on-screen-translator-android/releases/latest) and download the APK.
2. Open the file on your Android phone. If prompted, allow your browser or file manager to install apps from this source.
3. Open the app and grant permissions when using the related features, such as display over other apps and screen capture. Camera and microphone permissions are needed only for those translation modes.

Requires Android 8.0 (API 26) or later. The current APK supports `arm64-v8a` devices.

**About version 1.0:** This APK is a Release build made from the same current source files as the phone's version 1.0, with no app functionality changes. It is not byte-for-byte the same APK; it is signed as a non-debuggable Release build.

### Screenshots

| Home screen | Text, voice, and camera translation |
|---|---|
| ![Home screen](assets/screenshots/01_home_screen_translation.png) | ![Text, voice, and camera translation](assets/screenshots/02_text_voice_camera_translation.png) |

| Offline languages | Settings |
|---|---|
| ![Offline languages](assets/screenshots/03_free_offline_languages.png) | ![Settings](assets/screenshots/04_clean_settings.png) |

### Privacy and support

- The [bilingual privacy policy](PRIVACY-POLICY.html) explains permissions and data handling.
- If you choose to send feedback, the message and category are sent, with diagnostic details that may include app and Android versions, device model, UI language, and capture mode. Reports pass through Cloudflare and are forwarded to the developer through a Telegram bot. Do not include sensitive information.
- Screen captures and camera images are not uploaded as part of translation, as described in the privacy policy.

See the [changelog](CHANGELOG.md) and verify the APK with the SHA-256 checksum included with the release.
