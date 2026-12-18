## TV وIPTV ولوحة التحكم — التنزيلات الحالية

| التطبيق | المنصة | الإصدار | تحميل مباشر |
|---|---|---|---|
| LATCHI IPTV | Android — هاتف / Android TV / Google TV | 1.6.0 | [تنزيل](https://github.com/latchidz/LATCHI-RELEASES/releases/download/latchi-iptv-android-v1.6.0/LATCHI-IPTV-1.6.0.apk) |
| LATCHI TV | Android — هاتف / Android TV / Google TV | 1.6.0 | [تنزيل](https://github.com/latchidz/LATCHI-RELEASES/releases/download/latchi-tv-android-v1.6.0/LATCHI-TV-1.6.0.apk) |
| LTC Dashboard | Android | 4.0.0 | [تنزيل](https://github.com/latchidz/LATCHI-RELEASES/releases/download/ltc-dashboard-android-v4.0.0/LTC-Dashboard-4.0.0.apk) |
| LATCHI TV | Linux amd64 — Ubuntu24.04 / Mint22.x | 0.2.0 | [تنزيل](https://github.com/latchidz/LATCHI-RELEASES/releases/download/latchi-tv-linux-v0.2.0/latchi-tv-linux_0.2.0_amd64.deb) |
| LATCHI IPTV | Linux amd64 — Ubuntu24.04 / Mint22.x | 0.2.0 | [تنزيل](https://github.com/latchidz/LATCHI-RELEASES/releases/download/latchi-iptv-linux-v0.2.0/latchi-iptv-linux_0.2.0_amd64.deb) |

قنوات التحديث منفصلة لكل تطبيق ومنصة، دون توكن في العملاء. يُفحص SHA-256 وهوية الحزمة والتوقيع، ثم يُفتح مثبت النظام بموافقتك؛ ليس تثبيتًا صامتًا. لا تحذف التطبيق القديم أو تمسح بياناته. التطبيقان Android TV/IPTV لهما هويتان مستقلتان؛ النسخ القديمة المسماة TV ذات com.latchi.iptv تُحدّث بملف IPTV نفسه.

اختبار هاتف Android API30 نجح للثلاثة، مع ترقية IPTV ولوحة التحكم فوق النسخ الأصلية. اختبار صورة Android TV لم يكتمل بسبب إقلاع المحاكي؛ لا ادعاء باختبار هاتف/تلفاز حقيقي أو كل اشتراك. Linux اجتاز اختبار GTK وmpv محليًا في CI؛ المصدر ومواد التوقيع/الحماية ليست أصول تنزيل عامة.

---

## Mirror Linux — alpha2

**[تنزيل عام مباشر لـMirror Linux المحدّث](https://github.com/latchidz/LATCHI-RELEASES/releases/download/latchi-mirror-linux-v0.1.0-alpha2/latchi-mirror-linux_0.1.0-alpha2+doc1_amd64.deb)** · [الجديد وطريقة التحديث](linux/mirror/README.md)

الكابل أولًا، أداة ملء شاشة عائمة، قوائم مقروءة، بطاريات ومنع سكون مؤقت؛ المحرك والخادم كما هما.

---

## Linux — الحزمة الأحدث R2

**[تنزيل جميع تطبيقات Linux مباشرة — R2](https://github.com/latchidz/LATCHI-RELEASES/releases/download/linux-desktop-v0.1.0-alpha1/LATCHI-Linux-Desktop-v0.1.0-alpha1-All-Apps-r2.zip)** · [الدليل والتنزيلات الفردية](linux/README.md)

لوحة الإدارة alpha2: حماية إضافية لحقل عنوان الخادم. جميع أصول الإصدار الأول محفوظة.

---

## Linux Mint / Ubuntu — LATCHI Desktop

**[تحميل جميع تطبيقات Linux مباشرة](https://github.com/latchidz/LATCHI-RELEASES/releases/download/linux-desktop-v0.1.0-alpha1/LATCHI-Linux-Desktop-v0.1.0-alpha1-All-Apps.zip)** · [دليل Linux والتنزيلات الفردية](linux/README.md)

---

# LATCHI-RELEASES — القناة العامة للتحديثات

المستودع العام الوحيد: منه تتلقى تطبيقات LATCHI تحديثاتها **بدون أي توكن داخل العميل**، مع الاعتماد على توفر GitHub والاتصال.

| التطبيق | أحدث نسخة | التحميل المباشر (بدون تسجيل دخول) |
|---|---|---|
| LATCHI-WATCHING (المشاهدة) | 1.0.16 | [LATCHI-WATCHING-v1.0.16.apk](raw/main/LATCHI-WATCHING-v1.0.16.apk) |
| Follow Cleaner (UNFOLLOW) | 1.2.2 | [LATCHI-UNFOLLOW-v1.2.2.apk](raw/main/LATCHI-UNFOLLOW-v1.2.2.apk) |

- `latchi_update.json` → تحديثات تطبيق المشاهدة (تصله داخل التطبيق تلقائياً)
- `iptv_update.json` → تحديثات تطبيق IPTV (تصله داخل التطبيق تلقائياً)
