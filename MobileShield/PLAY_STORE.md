<div dir="rtl">

# نشر درع الجوال على Google Play

## نسختان من التطبيق

| | النسخة الكاملة (GitHub) | نسخة Google Play |
|---|---|---|
| حجب الإعلانات | نعم | **لا.** سياسة Play تمنع تطبيقات VPN من حجب إعلانات التطبيقات الأخرى |
| حجب المتتبعات والبرمجيات الضارة | نعم | نعم (قائمتا EasyPrivacy وURLhaus) |
| سجل المكالمات والرسائل | نعم | لا. Play يسمح بها لتطبيق الاتصال أو الرسائل الافتراضي فقط |
| الإتلاف الكامل والاسترجاع (كل الملفات) | نعم | إتلاف الملفات التي تختارها فقط |
| جدار الحماية لكل تطبيق، والسجل، وقفل الموقع، وفحص التجسس | نعم | نعم |
| إصدار Android المستهدف | 34 | 36 |

## الخطوات

### 1. حساب المطوّر (عليك أنت)
افتح https://play.google.com/console وأنشئ حسابًا شخصيًا. رسوم Google لمرة واحدة 25 دولارًا، وتطلب توثيق الهوية.

### 2. مفتاح الرفع (مرة واحدة، على جهازك)
شغّل هذا الأمر في PowerShell. سيطلب كلمة مرور تختارها أنت، واسمك وبلدك:

```powershell
& "C:\Users\ahmed\AppData\Local\MSTools\jdk\jdk-17.0.21+9\bin\keytool.exe" -genkeypair -v -keystore "D:\app protection\MobileShield\upload.jks" -alias upload -keyalg RSA -keysize 4096 -validity 10000
```

ثم أنشئ الملف `D:\app protection\MobileShield\keystore.properties` بهذا المحتوى، وضع كلمة المرور بنفسك:

```
storeFile=upload.jks
storePassword=كلمة_المرور
keyAlias=upload
keyPassword=كلمة_المرور
```

الملفان لا يُرفعان إلى GitHub. **احفظ نسخة من `upload.jks` وكلمة المرور في مكان آمن.**

### 3. البناء
```powershell
& "C:\Users\ahmed\AppData\Local\MSTools\build.ps1" -Task bundlePlayRelease
```
الملف الناتج: `MSTools\w\app\build\outputs\bundle\playRelease\app-play-release.aab`

### 4. في Play Console
1. أنشئ التطبيق: الاسم «درع الجوال - MobileShield»، تطبيق مجاني.
2. فعّل **Play App Signing** (الخيار الافتراضي).
3. ارفع ملف `.aab` في **الاختبار المغلق** أولًا. الحسابات الشخصية الجديدة تحتاج 12 مختبرًا مدة 14 يومًا قبل النشر العام.
4. املأ النماذج بالإجابات في القسم الإنجليزي أدناه (Google تعرضها بالإنجليزية).
5. رابط سياسة الخصوصية: https://github.com/ahmedezz33/MobileShield/blob/main/PRIVACY.md

</div>

---

# Google Play submission notes

## Store listing

**App name:** MobileShield - Firewall & Privacy

**Short description (≤ 80 chars):**
On-device firewall: block trackers, see which app connects where, no root.

**Full description:**

MobileShield is a firewall and privacy monitor that runs entirely on your phone. No account, no cloud, no analytics.

• Firewall per app: cut any app off Wi-Fi, mobile data, or both, or only while the screen is locked.
• Tracker and malware blocking with EasyPrivacy and URLhaus lists, plus switches for Microsoft, Google Analytics, Samsung and Chrome usage reports.
• Live log: which app connected to which server, kept for 7 days on the phone.
• Microphone and camera alerts, sensitive-permission use, data usage per app.
• Location lock: keeps location off and opens it only for the minutes you choose.
• Spyware check against the public MVT indicators, with live blocking of known spyware servers.
• Secure delete for files you choose.
• Arabic and English.

All filtering happens on the device through Android's VPN service. Your traffic is not sent to any server of ours; we don't have one.

**Category:** Tools. **Contact:** GitHub issues page.

## App content answers

**Privacy policy URL:** https://github.com/ahmedezz33/MobileShield/blob/main/PRIVACY.md

**Ads:** No ads.

**Data safety:**
- Does your app collect or share any of the required user data types? **No.** Everything is processed on the device and never leaves it. Google's definition of "collect" covers data sent off the device only.
- The app downloads public block lists and does not send user data with those requests.

**Target audience:** 18+ (not directed at children).

## Permission declarations

**VpnService (Device and network abuse → VPN declaration).**
Core functionality: on-device network firewall and tracker/malware blocking (permitted category "device security"). Traffic is filtered locally and never routed to a remote server. The app does not block or modify ads in other apps, collect user data, or redirect traffic for monetization.

**QUERY_ALL_PACKAGES.**
The core feature is a per-app firewall: the user picks which installed apps may reach the internet, and the log names the app behind each connection. This needs the full list of installed apps.

**Foreground service: specialUse.**
Subtype "On-device firewall and tracker blocker". The VPN must run continuously in the foreground to filter traffic; Android's VPN service requires an ongoing notification.

**Notification listener (optional, user-enabled).**
Keeps an on-device notification log so the user can see which apps posted notifications, and clears notifications on request.

**PACKAGE_USAGE_STATS (optional, user-enabled).**
Shows per-app data usage and which apps were in use.

**Location (ACCESS_FINE_LOCATION, optional, foreground only).**
Android requires it to read nearby cell tower details on the "Cellular network" screen, used to spot suspicious towers. The app does not read GPS position.

**Permissions granted only through a computer (WRITE_SECURE_SETTINGS, READ_LOGS, GET_APP_OPS_STATS).**
Optional advanced features (location lock, Private DNS guard, system log view) that the user enables with adb. The app works without them.

## Reviewer notes (App access)

No login is needed. Tap the switch at the top to start the firewall and accept Android's VPN prompt.
