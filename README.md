<div align="center">

# 🪐 Orbit

**A light, private replacement for Google services. It installs next to Google Play services, with no root.**

**خدمات Google بديلة، خفيفة وتحترم خصوصيتك. تُثبَّت بجانب خدمات Google الأصلية، بدون روت.**

[![Orbit Services](https://img.shields.io/badge/Download-Orbit_Services-5b4bff?style=for-the-badge)](https://github.com/TweaksDev22/Orbit/releases/latest)
[![Orbit Manager](https://img.shields.io/badge/Download-Orbit_Manager-7c3aed?style=for-the-badge)](https://github.com/TweaksDev22/Orbit/releases/tag/manager-1.0)

[English](#english) · [العربية](#arabic)

</div>

---

<a id="english"></a>

## 🇬🇧 English

### What is Orbit?

Orbit gives patched apps the Google services they need: Google sign-in, push notifications, location and maps.
It works the way ReVanced and Vanced apps do.

- ✅ **No root,** no signature spoofing and no custom ROM.
- ✅ **Installs next to Google Play services** without any conflict.
- ✅ **Runs on the latest Android versions** and on Huawei devices (HarmonyOS / 卓易通).
- ⚠️ Only **apps patched for Orbit** use it. Your other apps keep using Google's own services.

Orbit is built on the open-source [microG](https://github.com/microg/GmsCore) project.

### The apps

| App | What it does |
|---|---|
| **Orbit Services** | The core services: account, notifications, location and maps |
| **Orbit Companion** | Licenses and in-app purchases |
| **Orbit Manager** | Patches your apps so they work with Orbit |

### Orbit Manager

Orbit Manager patches apps such as YouTube and TikTok so they run on Orbit.

- 🔗 **Linked to Orbit only.** Every patched app uses Orbit. Links to any other MicroG are removed for you.
- 🧩 **Patches from many developers.** Add any GitHub repository (`developer/repository`) or a direct link to a patch file.
- ⚙️ **Two patch engines.** It reads Orbit patches and Morphe patches, and picks the right engine for each source.
- 🗂️ **Repository icons.** In the Apps tab, tap a developer's icon to see the apps their patches support.
- 📱 **My apps.** Find your patched apps and get an alert when a new version is ready.
- 📦 **APK, APKM and XAPK files.**
- 🪐 **Orbit status.** Check Orbit and update it from inside the manager.

### Orbit Services features

| Feature | What it does |
|---|---|
| 🩺 **Orbit health** | Checks your account, notifications, battery and permissions, and fixes problems with one tap. |
| 🔔 **Reliable notifications** | Stays connected in sleep mode and reconnects as soon as the network changes. |
| 👤 **Apps and accounts** | Choose which account each app uses, and switch with one tap. |
| 🛡️ **Privacy dashboard** | See which app used your account or location, and when. The log stays on your device. |
| 💾 **Backup** | Save your settings to a file and restore them at any time. |
| 📋 **Export logs** | A report ready to share when something goes wrong, with your private data hidden. |
| ⬆️ **Automatic updates** | Tells you about a new version and installs it after checking its signature. |

### Install

1. Download **Orbit Services**, **Orbit Companion** and **Orbit Manager** from the [releases page](https://github.com/TweaksDev22/Orbit/releases).
2. Install Orbit Services first, then Orbit Companion.
3. Open Orbit, go to **Orbit health** and tap any item that isn't green to fix it.
4. Add your Google account from **Accounts** in Orbit.
5. Install Orbit Manager, pick an app and patch it.

### Keep notifications working

- Let Orbit ignore **battery optimization** (the persistent notification asks you to).
- **Huawei / HarmonyOS:** Settings → Apps → Orbit (or 卓易通) → **App launch**. Turn off automatic management, then turn on auto-launch, secondary launch and run in background.
- **Xiaomi:** turn on **Autostart** and set battery saver to **No restrictions**.
- **Samsung:** add Orbit to **Never sleeping apps**.
- Lock Orbit in the recent apps screen (pull the card down 🔒).

### For developers

Orbit uses the same GmsCore system as ReVanced, with the prefix **`app.orbit`** instead of `app.revanced`.

- **Orbit Manager** does this for you.
- **Other patching tools:** turn on the **GmsCore support** patch and set the GmsCore vendor to `app.orbit`.
- Every name in the app that starts with `com.google.android.gms` (the package, permissions and authorities) becomes `app.orbit.android.gms`.

| | Package |
|---|---|
| Services | `app.orbit.android.gms` |
| Companion | `app.orbit.android.vending` |
| Manager | `app.orbit.manager` |

### Check your download

Every Orbit app is signed with the same certificate. Its SHA-256 fingerprint:

```
85:12:99:d3:34:07:23:3d:50:21:44:c4:9e:bf:97:61:14:b8:1b:b6:03:fa:2b:e7:0a:4a:ef:45:0b:e5:d3:77
```

If the fingerprint is different, the app is **not** from Orbit. Don't install it.

### FAQ

**Do I need to remove Google services?** No. Orbit installs next to them.

**Why doesn't my app from the Play Store use Orbit?** Orbit only works with apps patched for it. Patch the app with Orbit Manager.

**Does Orbit send my data anywhere?** No. Your privacy log and settings stay on your device. Orbit talks to Google's servers
only for the services your apps ask for (sign-in, notifications…), and checks for updates on this page.

**Found a problem?** Open Orbit → **Export logs**, then send the report in [Issues](https://github.com/TweaksDev22/Orbit/issues).

---

<a id="arabic"></a>

<div dir="rtl">

## 🇸🇦 العربية

### ما هو Orbit؟

Orbit يقدّم للتطبيقات المعدّلة خدمات Google التي تحتاجها: تسجيل الدخول بحساب Google، والإشعارات الفورية، والموقع، والخرائط.
يعمل بنفس فكرة تطبيقات ReVanced وVanced.

- ✅ **لا يحتاج روت،** ولا signature spoofing، ولا ROM معدّل.
- ✅ **يُثبَّت بجانب Google Play Services** بدون أي تعارض.
- ✅ **يعمل على أحدث إصدارات أندرويد،** وعلى أجهزة هواوي (HarmonyOS / 卓易通).
- ⚠️ يستخدمه فقط **التطبيقات المعدّلة لتعمل مع Orbit**. باقي تطبيقاتك تستمر في استخدام خدمات Google الأصلية.

Orbit مبني على مشروع [microG](https://github.com/microg/GmsCore) مفتوح المصدر.

### التطبيقات

| التطبيق | الوظيفة |
|---|---|
| **Orbit Services** | الخدمات الأساسية: الحساب، والإشعارات، والموقع، والخرائط |
| **Orbit Companion** | التراخيص والمشتريات داخل التطبيقات |
| **Orbit Manager** | يعدّل تطبيقاتك لتعمل مع Orbit |

### Orbit Manager

Orbit Manager يعدّل تطبيقات مثل يوتيوب وتيك توك لتعمل مع Orbit.

- 🔗 **مرتبط بـ Orbit فقط:** كل تطبيق تعدّله يستخدم Orbit، والمدير يزيل الارتباط بأي MicroG آخر تلقائياً.
- 🧩 **باتشات من مطورين مختلفين:** أضف أي مستودع GitHub بصيغة (`مطور/مستودع`)، أو رابط ملف باتشات مباشر.
- ⚙️ **محركا باتش:** يقرأ باتشات Orbit وباتشات Morphe، ويختار المحرك المناسب لكل مصدر.
- 🗂️ **أيقونات المستودعات:** في تبويب التطبيقات اضغط أيقونة المطور لترى التطبيقات التي تدعمها باتشاته.
- 📱 **تطبيقاتي:** تجد تطبيقاتك المعدّلة، ويصلك تنبيه عند صدور نسخة جديدة منها.
- 📦 **ملفات APK وAPKM وXAPK.**
- 🪐 **حالة Orbit:** افحص Orbit وحدّثه من داخل المدير.

### مزايا Orbit Services

| الميزة | ماذا تفعل |
|---|---|
| 🩺 **صحة Orbit** | تفحص الحساب والإشعارات والبطارية والأذونات، وتصلح أي مشكلة بضغطة. |
| 🔔 **إشعارات بدون انقطاع** | يبقى متصلاً حتى في وضع السكون، ويعيد الاتصال فوراً عند تغيّر الشبكة. |
| 👤 **التطبيقات والحسابات** | اختر الحساب الذي يستخدمه كل تطبيق، وبدّله بضغطة. |
| 🛡️ **لوحة الخصوصية** | شاهد أي تطبيق استخدم حسابك أو موقعك ومتى. السجل يبقى على جهازك فقط. |
| 💾 **النسخ الاحتياطي** | احفظ إعداداتك في ملف واستعدها في أي وقت. |
| 📋 **تصدير السجلات** | تقرير جاهز للمشاركة عند وجود مشكلة، مع إخفاء بياناتك الحساسة. |
| ⬆️ **تحديثات تلقائية** | يخبرك بالنسخة الجديدة ويثبّتها بعد التحقق من توقيعها. |

### التثبيت

1. حمّل **Orbit Services** و**Orbit Companion** و**Orbit Manager** من [صفحة النسخ](https://github.com/TweaksDev22/Orbit/releases).
2. ثبّت Orbit Services أولاً، ثم Orbit Companion.
3. افتح Orbit وادخل **صحة Orbit**، واضغط على أي بند غير أخضر لإصلاحه.
4. أضف حساب Google من **الحسابات** داخل Orbit.
5. ثبّت Orbit Manager، واختر تطبيقاً وعدّله.

### حتى لا تتوقف الإشعارات

- اسمح لـ Orbit بتجاهل **تحسين البطارية** (يطلبه منك الإشعار الثابت).
- **هواوي / HarmonyOS:** الإعدادات ← التطبيقات ← Orbit (أو 卓易通) ← **تشغيل التطبيقات**. أوقف الإدارة التلقائية، ثم فعّل التشغيل التلقائي والتشغيل الثانوي والتشغيل في الخلفية.
- **شاومي:** فعّل **التشغيل التلقائي** واختر **بلا قيود** في توفير البطارية.
- **سامسونج:** أضف Orbit إلى **التطبيقات التي لا تنام أبداً**.
- اقفل Orbit في قائمة التطبيقات الأخيرة (اسحب البطاقة للأسفل 🔒).

### للمطوّرين

Orbit يستخدم نفس نظام GmsCore في ReVanced، لكن بالبادئة **`app.orbit`** بدل `app.revanced`.

- **Orbit Manager** يقوم بذلك تلقائياً.
- **أدوات الباتش الأخرى:** فعّل باتش **GmsCore support**، واجعل مزوّد GmsCore هو `app.orbit`.
- كل اسم في التطبيق يبدأ بـ `com.google.android.gms` (الحزمة، والأذونات، والـ authorities) يصبح `app.orbit.android.gms`.

| | الحزمة |
|---|---|
| الخدمات | `app.orbit.android.gms` |
| التطبيق المرافق | `app.orbit.android.vending` |
| المدير | `app.orbit.manager` |

### التحقق من النسخة

كل تطبيقات Orbit موقّعة بنفس الشهادة. بصمة SHA-256 هي:

</div>

```
85:12:99:d3:34:07:23:3d:50:21:44:c4:9e:bf:97:61:14:b8:1b:b6:03:fa:2b:e7:0a:4a:ef:45:0b:e5:d3:77
```

<div dir="rtl">

إذا كانت البصمة مختلفة، فالتطبيق **ليس** من Orbit، فلا تثبّته.

### أسئلة شائعة

**هل أحتاج حذف خدمات Google؟** لا. Orbit يُثبَّت بجانبها.

**لماذا لا يستخدم تطبيقي من المتجر Orbit؟** لأن Orbit يعمل فقط مع التطبيقات المعدّلة له. عدّل التطبيق بـ Orbit Manager.

**هل يرسل Orbit بياناتي لأحد؟** لا. سجل الخصوصية والإعدادات يبقيان على جهازك. يتصل Orbit بخوادم Google
فقط للخدمات التي تطلبها التطبيقات (تسجيل الدخول، والإشعارات…)، ويتحقق من التحديثات من هذه الصفحة.

**وجدت مشكلة؟** افتح Orbit ← **تصدير السجلات**، وأرسل التقرير في [Issues](https://github.com/TweaksDev22/Orbit/issues).

</div>

---

<div align="center">

**License · الرخصة**

Orbit is built on [microG GmsCore](https://github.com/microg/GmsCore) (Apache 2.0). Orbit Manager is built on ReVanced Manager (GPLv3), with the Morphe patcher (GPLv3).
Thanks to the microG, ReVanced and Morphe teams.

Orbit مبني على microG GmsCore (رخصة Apache 2.0). Orbit Manager مبني على ReVanced Manager (رخصة GPLv3) مع محرك Morphe (رخصة GPLv3).
شكراً لفرق microG وReVanced وMorphe.

Orbit is an independent project, **not affiliated with or endorsed by Google**. Google and Android are trademarks of Google LLC.

Orbit مشروع مستقل، **غير تابع لشركة Google** ولا مدعوم منها. Google وأندرويد علامتان تجاريتان لشركة Google LLC.

</div>
