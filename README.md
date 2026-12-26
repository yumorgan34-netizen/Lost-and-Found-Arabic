<div dir="rtl" align="center">

# تعريب Lost & Found: A This Bed We Made Story — العربية

تعريب عربي كامل لِـ Lost & Found: A This Bed We Made Story: النصوص والقوائم والإعدادات والحوارات والرسائل والصحف، مع خط عربي واتجاه صحيح.

![الإصدار](https://img.shields.io/github/v/release/yumorgan34-netizen/Lost-and-Found-Arabic?style=flat-square&label=version&color=2ea44f)
![المنصة](https://img.shields.io/badge/platform-Windows-0b6fc2?style=flat-square)
![السعر](https://img.shields.io/badge/price-free-2ea44f?style=flat-square)

[**⬇️ تحميل التعريب v1.0.4**](https://github.com/yumorgan34-netizen/Lost-and-Found-Arabic/releases/latest) · [سجل الإصدارات](https://github.com/yumorgan34-netizen/Lost-and-Found-Arabic/releases) · [الإبلاغ عن مشكلة](https://github.com/yumorgan34-netizen/Lost-and-Found-Arabic/issues/new) · [ملاحظات الحقوق](NOTICE.md)

</div>

<div dir="rtl">

## عن التعريب

قصة قصيرة مستقلة على متن سفينة عبر المحيط في ستينيات القرن الماضي: تلعب دور صوفي روي في عملها الجديد كمضيفة، وتحل لغز سلسلة سرقات. التعريب يغطّي **2,034 نصًا** (1,566 نصًا فريدًا): القوائم والإعدادات وتلميحات اللعب والرسائل والحوارات ويوميات صوفي وأوصاف الأغراض والصحف والاعتمادات، مع ترجمة شريحتَي القائمة الرئيسية، بخط عربي (Noto Sans Arabic) واتجاه صحيح.

| | |
|---|---|
| **اللعبة** | Lost & Found: A This Bed We Made Story |
| **المعرّف على Steam** | [4333200](https://store.steampowered.com/app/4333200) |
| **المنصة** | Steam · Windows |
| **الإصدار** | v1.0.4 — 2026-12-26 |
| **حجم الحزمة** | 44.2 م.ب |
| **صيغة التوزيع** | حزمة ZIP — برنامج تثبيت + ملفات ترجمة |

## ما الذي يشمله

- القوائم والإعدادات وتلميحات اللعب والرسائل.
- الحوارات وأسماء المتحدثين ويوميات صوفي وأوصاف الأغراض.
- الرسائل والبرقيات والصحف والمنشورات والاعتمادات.
- شريحتا «شكرًا لك!» و«المساعدة والدعم» في القائمة الرئيسية.
- خط عربي مدمج واتجاه صحيح للنصوص.

## قبل التثبيت

- نسخة أصلية من **Lost & Found: A This Bed We Made Story** على Steam (رقم اللعبة 4333200) — Windows.
- إغلاق اللعبة تمامًا قبل التثبيت.

## التثبيت

1. أغلق اللعبة تمامًا من Steam.
2. فك ضغط الحزمة في مجلد فارغ.
3. انقر نقرًا مزدوجًا على `LostAndFoundArabic.exe`.
4. تأكّد من مجلد اللعبة (المجلد الذي فيه `LostAndFound.exe`). يكتشف البرنامج المجلد تلقائيًا من Steam عادةً؛ إن لم يظهر فاضغط **استعراض**.
5. اضغط **ثبّت التعريب**.
6. افتح اللعبة: الإعدادات ← الإعدادات العامة ← «لغة النص» ← اختر **Ar** ← **حفظ**.

بديل بسطر الأوامر من داخل مجلد الحزمة:

```bat
LostAndFoundArabic.exe --install --game "مسار مجلد اللعبة"
```

البرنامج لا يحتاج Python ولا اتصالًا بالإنترنت. يتحقق من ملفات اللعبة، ويأخذ نسخة احتياطية من كل ملف أصلي، ثم يثبّت التعريب. لا تُلمس ملفات الحفظ.

## الإزالة والاستعادة

1. أغلق اللعبة.
2. شغّل `LostAndFoundArabic.exe` نفسه واضغط **أزل التعريب**، أو نفّذ من موجه الأوامر داخل مجلد الحزمة:

```bat
LostAndFoundArabic.exe --uninstall --game "مسار مجلد اللعبة"
```

3. بديل دائم: Steam ← خصائص اللعبة ← الملفات المثبّتة ← **التحقق من سلامة ملفات اللعبة**.

> النسخ الاحتياطية داخل مجلد اللعبة تُستخدم للاستعادة عند الإزالة. ملفات الحفظ والإعدادات الشخصية لا تُلمس.

## التحقق من الحزمة

```bat
certutil -hashfile LostAndFound_Arabic_v1.0.4.zip SHA256
```

البصمة الصحيحة موجودة في `SHA256SUMS.txt`.

## تحذير برامج الحماية

البرنامج لا يتصل بالإنترنت، ولا يحتاج صلاحيات مدير، ولا يكتب في سجل النظام. بعض برامج الحماية تنبّه على البرامج غير الموقّعة. لا تعطّل الحماية: استثنِ مجلد الحزمة أو افحص الملف في VirusTotal أو قارن البصمة في `SHA256SUMS.txt`.

## حدود التعريب

- لغة الصوت تبقى الإنجليزية (English)؛ الدبلجة الأصلية لا تتغير.
- اسم اللغة في قائمة الاختيار يظهر **Ar** بدل «العربية».
- اتجاه تسميات بعض شاشات الإعدادات يبقى من اليسار لليمين كما صُمّم في اللعبة، بينما النصوص العربية تُقرأ وتُعرض بشكل صحيح.
- الصور والشعارات واسم اللعبة تبقى كما هي.
- عنوان «One Month Later» ثلاثي الأبعاد في بداية اللعبة يظهر بالإنجليزية (خط العنوان ثلاثي الأبعاد في اللعبة لا يحتوي حروفًا عربية).
- الترجمة غير رسمية، أُعدّت لهذه اللعبة وحدها؛ وأي تحديث من المطوّر قد يحتاج نسخة جديدة.
- صفحة التعريب لا تقدّم دعمًا لأي نسخة مقرصنة.

## سجل التغييرات

### v1.0.4 — 2026-12-26

- **إصلاح قص النصوص في الأعلى:** الشريط العلوي (تلميحات الحوار وتخطي الحوار واللعب) كان مقصوصًا من الأسفل؛ ضُبطت مقاييس الخطوط الرأسية لتطابق خطوط اللعبة الأصلية.
- **إصلاح تداخل وقص وصف الأغراض والصحف:** صفحة إعلان «سيراتين» (سيريتين/أوكسازيبام) وواجهة الفحص أصبحت تُعرض كاملة بدون تداخل.
- **إصلاح المربعات في العنوان السينمائي:** «One Month Later» في بداية اللعبة يظهر الآن نصًا سليمًا كما صمّمه المطوّر (بالإنجليزية لأن خط العنوان ثلاثي الأبعاد لا يحتوي حروفًا عربية).
- النصوص العربية (2,034 نصًا) كما هي بلا تغيير.

### v1.0.3 — 2026-12-25

- حزمة جديدة ببرنامج تثبيت محدّث (إصلاحات في البرنامج).
- التعريب نفسه بلا تغيير في النصوص.

### v1.0.2 — 2026-12-25

- حزمة جديدة (44.2 م.ب) ببرنامج تثبيت بنقرة مزدوجة: يكتشف مجلد اللعبة، وفيه **ثبّت التعريب** و**أزل التعريب**، ولا يحتاج Python ولا اتصالًا بالإنترنت.
- التعريب نفسه (2,034 نصًا) بلا تغيير في النصوص.

### v1.0.1 — 2026-12-23

- حزمة جديدة بأداة تثبيت تعمل بـ Python 3.10+، وحجم أصغر (7.5 م.ب)، ونفس التعريب (2,034 نصًا).

### v1.0 — 2026-12-23

- الإصدار الأول: النصوص والقوائم والإعدادات والحوارات والرسائل والصحف وشريحتا القائمة الرئيسية بالعربية، بخط عربي واتجاه صحيح.

## الاعتمادات والحقوق

- **اللعبة:** Lost & Found: A This Bed We Made Story — تطوير ونشر Lowbirth Games.
- **القناة:** The Missing Level — ألعبني بالعربي · [يوتيوب](https://www.youtube.com/@TheMissingLevel) · [ريديت](https://www.reddit.com/user/playonarabic/)
- **التوزيع:** مجاني، ويُمنع بيعه أو الانتفاع منه ماديًا.
- **البلاغات:** Issues في المستودع

> [!NOTE]
> أسماء اللعبة وشعارها وأصولها ملك لأصحابها وناشريها. هذا المستودع يوزّع ملفات ترجمة من إنتاجنا فقط،
> ولا يحتوي أي أصل من أصول اللعبة. التفاصيل في [NOTICE.md](NOTICE.md).

</div>

---

## English

An Arabic localization for Lost & Found: A This Bed We Made Story: menus, settings, dialogue, messages, journals, item descriptions, newspapers, credits and the two main-menu slides, with an Arabic font (Noto Sans Arabic) and correct direction.

Install: close the game, unzip the pack, run `LostAndFoundArabic.exe`, check the game folder (found automatically) and press **ثبّت التعريب** (install). No Python needed. Then open Settings → General Settings → Text Language → **Ar** → Save. Remove with the same tool; Steam → Verify integrity of game files also works. Save files and personal settings are never touched.

Download the latest version from [Releases](https://github.com/yumorgan34-netizen/Lost-and-Found-Arabic/releases).
This pack contains translation files only — no game assets. The game and its assets belong to their owners.
