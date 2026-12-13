# Privacy policy: MobileShield

*Last updated: 13 December 2026*

MobileShield is an on-device firewall and privacy monitor. It has no account, no server of its own, no analytics, and no ads.

## What the app reads, and where it stays

| Data | Why | Where it goes |
|---|---|---|
| Network traffic (which app connects to which domain or address) | To block trackers, ads and apps you choose, and show you the log | Stays on the phone. The log is kept for 7 days, then deleted |
| List of installed apps | To set rules per app and show which app made each connection | Stays on the phone |
| App usage, permission use and data usage statistics | To show which apps used the microphone, camera, location and data | Stays on the phone |
| Notifications (only if you grant notification access) | To keep a notification log and clear notifications on request | Stays on the phone |
| Location setting | To keep location off and open it only for the time you choose | Stays on the phone. The app never reads your GPS position |
| Nearby cell towers (only if you grant the location permission) | To show the Cellular network screen and spot suspicious towers | Stays on the phone |

Nothing above is sent to the developer or to anyone else. The "Save logs" button writes a ZIP file to your phone; you decide whether to share it.

## Network requests the app makes itself

The app downloads public block lists (AdGuard, StevenBlack, Peter Lowe's list) and public spyware indicators (MVT project) from GitHub and the lists' own websites. These requests carry no personal data.

## VPN

MobileShield uses Android's VpnService to filter traffic **on the phone**. Traffic is not routed through any outside server. Domain-name (DNS) lookups are sent to the public DNS service you pick in Settings: Cloudflare (the default), Google, Quad9 or AdGuard. That service sees which domain names your phone looks up, as your network's DNS normally would; the app sends it nothing else.

## Children

The app is not directed at children.

## Contact

Open an issue at https://github.com/ahmedezz33/MobileShield/issues

---

<div dir="rtl">

# سياسة الخصوصية: درع الجوال

درع الجوال جدار حماية ومراقب خصوصية يعمل على الجوال نفسه. لا حساب فيه، ولا خادم خاص به، ولا تحليلات، ولا إعلانات.

- **حركة الشبكة** (أي تطبيق يتصل بأي موقع): تبقى على الجوال، وتُحذف بعد 7 أيام.
- **قائمة التطبيقات وإحصاءات الاستخدام والصلاحيات والبيانات**: تبقى على الجوال.
- **الإشعارات** (إذا منحت الإذن): تبقى على الجوال.
- **إعداد الموقع**: يتحكم التطبيق في تشغيله وإيقافه فقط، ولا يقرأ موقعك من GPS أبدًا.
- **أبراج الاتصال القريبة** (إذا منحت إذن الموقع): لعرض شاشة الشبكة الخلوية وكشف الأبراج المشبوهة، وتبقى على الجوال.

لا يُرسَل شيء من ذلك إلى المطوّر أو إلى أي جهة. زر «حفظ السجلات» يحفظ ملفًا على جوالك، وأنت تقرر مشاركته.

يحمّل التطبيق قوائم حجب عامة ومؤشرات برامج تجسس عامة من GitHub ومواقع القوائم نفسها، دون أي بيانات شخصية.

يستخدم التطبيق خدمة VPN في أندرويد لتصفية الحركة **على الجوال**، ولا تمر الحركة عبر أي خادم خارجي. أسماء المواقع (DNS) تُسأل عنها خدمة DNS عامة تختارها من الإعدادات: Cloudflare (الافتراضية) أو Google أو Quad9 أو AdGuard. هذه الخدمة ترى أسماء المواقع التي يطلبها جوالك فقط، كما يحدث عادة مع DNS شبكتك.

</div>
