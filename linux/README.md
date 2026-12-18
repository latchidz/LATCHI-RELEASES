> تحديث TV وIPTV: استُبدلت نسختاهما القديمتان بإصدار Linux 0.2.0 المترجم. الهدف Ubuntu 24.04 / Mint 22.x amd64 مع Python 3.12. مصدر هذين التطبيقين ومواد الحماية محفوظة خصوصيًا؛ بقية التطبيقات لم تتغير.

## تحديث Mirror Linux — alpha2

**[تنزيل Mirror alpha2 مباشرة](https://github.com/latchidz/LATCHI-RELEASES/releases/download/latchi-mirror-linux-v0.1.0-alpha2/latchi-mirror-linux_0.1.0-alpha2+doc1_amd64.deb)** · [تعليمات التحديث والحدود](https://github.com/latchidz/LATCHI-RELEASES/releases/download/latchi-mirror-linux-v0.1.0-alpha2/DOWNLOAD-INSTALL-AR-doc1.md)

الحزمة الشاملة R2 أدناه ما زالت تحتوي Mirror alpha1؛ حدّث Mirror منفردًا من الرابط أعلاه. بقية التطبيقات لم تتغير. المحرك والخادم لم يتغيرا، ولا APK جديد ولا توليد إطارات.

---

# LATCHI Linux Desktop — عشرة تطبيقات مستقلة في مكان واحد

**نسخ أولية alpha1 لـLinux x86_64 — ليست EXE أو APK، وليست شهادة توافق كاملة لكل وظائف Windows.**

## تحديث R2

تتضمن الحزمة لوحة الإدارة **alpha2** بحماية إضافية: لا يقبل حقل خادم الإدارة رابطًا بمعاملات query أو fragment، منعًا لإعادة استعمال action/secret من رابط منسوخ. أدخل رابط HTTPS الخام، ثم السر في حقله المنفصل. نجحت64اختبارًا لهذه النسخة؛ بقية التطبيقات بإصداراتها الموضحة في الحزم. جميع أصولalpha1السابقة محفوظة.

## رابط واحد للجميع

**[تنزيل حزمة كل التطبيقات مباشرة](https://github.com/latchidz/LATCHI-RELEASES/releases/download/linux-desktop-v0.1.0-alpha1/LATCHI-Linux-Desktop-v0.1.0-alpha1-All-Apps-r2.zip)**

[صفحة الإصدار العامة](https://github.com/latchidz/LATCHI-RELEASES/releases/tag/linux-desktop-v0.1.0-alpha1) · [فهرس بصري قابل للتنزيل](https://github.com/latchidz/LATCHI-RELEASES/releases/download/linux-desktop-v0.1.0-alpha1/LATCHI-Linux-Downloads-r2.html)

التنزيل عام ولا يحتاج حساب GitHub. الحزمة تضم10مثبّتاتDEB مستقلة ومصدرها المراجع، ولا تتضمن حسابات المطوّر أو مفاتيح التوقيع أو مذكراته. بعض التطبيقات تحتاج إدخال حساب/خادم تملكه عند التشغيل. إتاحة التنزيل لا تجعل مستودعات Windows الخاصة أو تاريخها عامة؛ لم نغيّر خصوصيتها.

## التثبيت على Mint

الهدف Mint22.x XFCE / Ubuntu24.04+، Intel/AMD64. البناء واختبار الواجهة هنا على Debian13/Xvfb، وليس جهازك. قبل أي أمر تثبيت تأكد أنك دخلت سطح مكتب Mint فعلًا؛ اختيار قسم أثناء التثبيت لا يثبت أن التثبيت اكتمل. لا حاجة لتغيير الأقسام أو GRUB.

1. فك ZIP من مدير الملفات.
2. افتح الطرفية داخل المجلد `LATCHI-Linux-Desktop-v0.1.0-alpha1`.
3. لتثبيت الجميع:

```bash
sudo apt install ./installers/*.deb
```

أو نزّل DEB واحدًا من الجدول وثبّته بـ `sudo apt install ./اسم-الملف.deb`.

التبعيات من مستودعات التوزيعة، وقد تبلغ مئاتMBإذا لم تكن مثبتة. المثبتات الصغيرة لا تضم WebKit/mpv/GStreamer، وMirrorيطلب تنزيل محركه الرسمي مرة واحدة (~18MB). هذه ليست حزمة offline كاملة. لا تشغّل واجهات التطبيقات بـsudo.

## التنزيلات الفردية والوظائف الفعلية

| التطبيق | المثبت | المصدر | الإعداد/الحد الأساسي |
|---|---|---|---|
| LATCHI WATCHING | [DEB](https://github.com/latchidz/LATCHI-RELEASES/releases/download/linux-desktop-v0.1.0-alpha1/latchi-watching-linux_0.1.0-alpha1_amd64.deb) | [المصدر المطابق](https://github.com/latchidz/LATCHI-RELEASES/releases/download/linux-desktop-v0.1.0-alpha1/LATCHI-WATCHING-LINUX-v0.1.0-alpha1-source.tar.xz) | مواقع المصادر داخل WebKitGTK، لا محرك إضافات .cs3. عناوين المواقع قابلة للتعديل. |
| LATCHI PLAY | [DEB](https://github.com/latchidz/LATCHI-RELEASES/releases/download/linux-desktop-v0.1.0-alpha1/latchi-play-linux_0.1.0-alpha1_amd64.deb) | [المصدر المطابق](https://github.com/latchidz/LATCHI-RELEASES/releases/download/linux-desktop-v0.1.0-alpha1/LATCHI-PLAY-LINUX-v0.1.0-alpha1-source.tar.xz) | كتالوغ TMDB يحتاج مفتاحك، وقالب مشغّل مصدر مسموح للتشغيل من الكتالوغ؛ ملفات محلية دون مفتاح. ليست نسخة JVM/.cs3 أو CDP. |
| LATCHI IPTV | [DEB](https://github.com/latchidz/LATCHI-RELEASES/releases/download/latchi-iptv-linux-v0.2.0/latchi-iptv-linux_0.2.0_amd64.deb) | المصدر خاص؛ [تفاصيل الإصدار](https://github.com/latchidz/LATCHI-RELEASES/releases/tag/latchi-iptv-linux-v0.2.0) | M3U/Xtream وحلقات ومفضلة ومشغل mpv؛ كود التفعيل حسب سكريبت التحقق. لا اشتراك مضمّن. |
| LATCHI TV DESKTOP | [DEB](https://github.com/latchidz/LATCHI-RELEASES/releases/download/latchi-tv-linux-v0.2.0/latchi-tv-linux_0.2.0_amd64.deb) | المصدر خاص؛ [تفاصيل الإصدار](https://github.com/latchidz/LATCHI-RELEASES/releases/tag/latchi-tv-linux-v0.2.0) | تطبيق مستقل بملف إعدادات منفصل؛ ريموت تحكم أساسي اختياري LAN مع PIN، وليس إدارة حسابات الريموت الكاملة. |
| LATCHI HUB PRO | [DEB](https://github.com/latchidz/LATCHI-RELEASES/releases/download/linux-desktop-v0.1.0-alpha1/latchi-hub-pro-linux_0.1.0-alpha1_amd64.deb) | [المصدر المطابق](https://github.com/latchidz/LATCHI-RELEASES/releases/download/linux-desktop-v0.1.0-alpha1/LATCHI-HUB-PRO-LINUX-v0.1.0-alpha1-source.tar.xz) | مدير تخزين GitHub بتوكنك للجلسة، رفع/تنزيل حتى20MBللملف؛ لا توكن مطور مضمّن. |
| LATCHI BROWSER | [DEB](https://github.com/latchidz/LATCHI-RELEASES/releases/download/linux-desktop-v0.1.0-alpha1/latchi-browser-linux_0.1.0-alpha1_amd64.deb) | [المصدر المطابق](https://github.com/latchidz/LATCHI-RELEASES/releases/download/linux-desktop-v0.1.0-alpha1/LATCHI-BROWSER-LINUX-v0.1.0-alpha1-source.tar.xz) | تصفح WebKitGTK بجلسة مؤقتة ومفضلة وتنزيل يدوي؛ ليس Chromium ولا يشمل Widevine. |
| LATCHI UNINSTALLER | [DEB](https://github.com/latchidz/LATCHI-RELEASES/releases/download/linux-desktop-v0.1.0-alpha1/latchi-uninstaller-linux_0.1.0-alpha1_amd64.deb) | [المصدر المطابق](https://github.com/latchidz/LATCHI-RELEASES/releases/download/linux-desktop-v0.1.0-alpha1/LATCHI-UNINSTALLER-LINUX-v0.1.0-alpha1-source.tar.xz) | تطبيقات APT فقط؛ مراجعة الإزالة في الطرفية مع sudo، لا حذف صامت ولا Flatpak/Snap. |
| LATCHI ANDROID TOOLS | [DEB](https://github.com/latchidz/LATCHI-RELEASES/releases/download/linux-desktop-v0.1.0-alpha1/latchi-android-tools-linux_0.1.0-alpha1_amd64.deb) | [المصدر المطابق](https://github.com/latchidz/LATCHI-RELEASES/releases/download/linux-desktop-v0.1.0-alpha1/LATCHI-ANDROID-TOOLS-LINUX-v0.1.0-alpha1-source.tar.xz) | قراءة حالة Linux وADB وتثبيت APK على هاتف مصرح به. ليس تشغيل Android أو WSA على Linux. |
| LATCHI DASHBOARD | [DEB](https://github.com/latchidz/LATCHI-RELEASES/releases/download/linux-desktop-v0.1.0-alpha1/latchi-dashboard-linux_0.1.0-alpha2_amd64.deb) | [المصدر المطابق](https://github.com/latchidz/LATCHI-RELEASES/releases/download/linux-desktop-v0.1.0-alpha1/LATCHI-DASHBOARD-LINUX-v0.1.0-alpha2-source.tar.xz) | إدارة مستخدمين أساسية بإدخال سكريبتك وسره؛ لا نشر APK أو تعديل كود الخادم أو حذف جماعي. |
| LATCHI MIRROR | [DEB](https://github.com/latchidz/LATCHI-RELEASES/releases/download/latchi-mirror-linux-v0.1.0-alpha2/latchi-mirror-linux_0.1.0-alpha2+doc1_amd64.deb) | [المصدر المطابق](https://github.com/latchidz/LATCHI-RELEASES/releases/download/latchi-mirror-linux-v0.1.0-alpha2/LATCHI-Mirror-Linux-v0.1.0-alpha2-doc1-source-portable.tar.xz) | النسخة الموحّدة USB/Wi-Fi alpha2 المحدّثة؛ محرك رسمي (~18MB) يُجهّز مرة واحدة، وتبديل النقل قد يقطع الصورة. |

## للأجهزة محدودة الموارد

- ابدأ بتطبيق فيديو واحد، ولا تفتح جميع البرامج في الخلفية. لا خدمة تشغّلها كلها تلقائيًا.
- للتجربة الأولى في Mirror اختر ملفUSBالخفيف1280بدل الدقة الأصلية120fps؛ يمكنك رفع الجودة بعد قياس فعلي. هذا اختيار يدوي مستقل، لا تطبيق سياسة Wi-Fi على الكابل.
- لـPLAYأدخل TMDB APIkey أو ReadAccessToken خاصًا بك وقالب مشغّل مصدر تملك حق الوصول إليه. هذه النسخة لا تنسخ المفتاح الخاص المضمّن في مصدر Windows.
- لـIPTV/TVأدخل حسابك أو قائمتك؛ كلمة مرورHTTPقدتكونغيرمشفرةعلىالشبكة. المفضلة/السجلروابطمحليةغيرمشفرة،ولا تشارك ملفات الإعدادات.
- لـHUBوالإدارة: الأسرار تدخل من الواجهة وتبقى للجلسة فقط. لوحة الإدارة لا تتصل تلقائيًا بخادم حقيقي ولا تنفذ تغييرات عند الإقلاع.
- معدل تحديث شاشة الهاتف ليس وعدًا بمعدل إطارات مطابق على الحاسوب. دعم فك الفيديو العتادي يحتاج التحقق من البطاقة والتعريف والاختبار.

## ماذا عن أدوات Windows الأخرى؟

- WSA/WSA Lite وAndroid Setup وBoost/Retry هي أدوات Windows؛ **لم تتحول إلى محاكي Linux**. أدواتAndroidالجديدةتغطيالفحصوتثبيتAPKعلىهاتفمصرحبهفقط.
- SecretoBoot/BootMenu ليس له منفذ إدارة إقلاع مكافئ في هذه الدفعة. لا تعديلGRUB/EFI/أقسام دون خطة خاصة ونسخة استرجاع.
- دمج تنزيلات التطبيق في صفحة واحدة لا يعني دمج مشاهدة وPLAYوIPTVأواللوحاتوالريموت في تطبيق واحد. كل واحدة لها عملية وإعدادات مستقلة.
- الإصدارات القديمة ونسخ Windows وAndroid وروابط OTA محفوظة. لم نغيّر APK أو توقيعه، ولم نستأنف محاكي الألعاب أو ROOFA.

## ما تحقق فعلًا؟

**63اختبار وحدة/مكوّن مشترك ناجح**، وتشغيل المشغّل الفعلي لكل واحدة من الحزم التسع الجديدة بعد استخراجDEB، ومطابقة جميع ملفات المصدر مع الحزم. mpvفكّ وعرض فيديوH.264مولدًا للاختبار داخلX11معاختبارإيقاف/بحث، وWebKitGTKشغّلVP8محليًا مولدًا للاختبار. اختباراتAPIاستعملتfixtures، لاحساباتكالحقيقية.

Mirrorله تقريره السابق:57اختبارPythonو120014تأكيدًا اصطناعيًا لسياسة البتريت وبناء خادمAndroid. **لم يُختبر هاتف حقيقي أو GPU/صوت فعلي أو تثبيت Mint عندك أو انتقالUSB/Wi-Fiأوأيخادمإدارةحي.** نجاح الاختبار لا يعني أن كل موقع/اشتراك أو ترميز سيعمل. راجع `LINUX-VERIFICATION-r2.json` ودليل كل مصدر.
