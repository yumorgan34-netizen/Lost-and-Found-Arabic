<div dir="rtl" align="center">

# تعريب Lost & Found: A This Bed We Made Story — العربية

تعريب عربي كامل لِـ Lost & Found: A This Bed We Made Story: النصوص والقوائم والإعدادات والحوارات والرسائل والصحف، مع خط عربي واتجاه صحيح.

![الإصدار](https://img.shields.io/github/v/release/yumorgan34-netizen/Lost-and-Found-Arabic?style=flat-square&label=version&color=2ea44f)
![المنصة](https://img.shields.io/badge/platform-Windows-0b6fc2?style=flat-square)
![السعر](https://img.shields.io/badge/price-free-2ea44f?style=flat-square)

[**⬇️ تحميل التعريب v1.0.1**](https://github.com/yumorgan34-netizen/Lost-and-Found-Arabic/releases/latest) · [سجل الإصدارات](https://github.com/yumorgan34-netizen/Lost-and-Found-Arabic/releases) · [الإبلاغ عن مشكلة](https://github.com/yumorgan34-netizen/Lost-and-Found-Arabic/issues/new) · [ملاحظات الحقوق](NOTICE.md)

</div>

<div dir="rtl">

## عن التعريب

قصة قصيرة مستقلة على متن سفينة عبر المحيط في ستينيات القرن الماضي: تلعب دور صوفي روي في عملها الجديد كمضيفة، وتحل لغز سلسلة سرقات. التعريب يغطّي **2,034 نصًا** (1,566 نصًا فريدًا): القوائم والإعدادات وتلميحات اللعب والرسائل والحوارات ويوميات صوفي وأوصاف الأغراض والصحف والاعتمادات، مع ترجمة شريحتَي القائمة الرئيسية، بخط عربي (Noto Sans Arabic) واتجاه صحيح.

| | |
|---|---|
| **اللعبة** | Lost & Found: A This Bed We Made Story |
| **المعرّف على Steam** | [4333200](https://store.steampowered.com/app/4333200) |
| **المنصة** | Steam · Windows |
| **الإصدار** | v1.0.1 — 2026-12-23 |
| **حجم الحزمة** | 7.5 م.ب |
| **صيغة التوزيع** | حزمة ZIP — ملفات ترجمة فقط |

## ما الذي يشمله

- القوائم والإعدادات وتلميحات اللعب والرسائل.
- الحوارات وأسماء المتحدثين ويوميات صوفي وأوصاف الأغراض.
- الرسائل والبرقيات والصحف والمنشورات والاعتمادات.
- شريحتا «شكرًا لك!» و«المساعدة والدعم» في القائمة الرئيسية.
- خط عربي مدمج واتجاه صحيح للنصوص.

## قبل التثبيت

- نسخة أصلية من **Lost & Found: A This Bed We Made Story** على Steam (رقم اللعبة 4333200) — Windows.
- إغلاق اللعبة تمامًا قبل التثبيت.
- **Python 3.10 أو أحدث** لتشغيل أداة التثبيت (من python.org). لا تحتاج اتصالًا بالإنترنت.

## التثبيت

1. أغلق اللعبة تمامًا من Steam.
2. فك ضغط الحزمة في مجلد فارغ، وانقر نقرًا مزدوجًا على `TML_Launcher.pyw`.
3. اختر مجلد اللعبة (المجلد الذي فيه `LostAndFound.exe`)، ثم اضغط **تثبيت التعريب**.
4. افتح اللعبة: الإعدادات ← الإعدادات العامة ← «لغة النص» ← اختر **Ar** ← **حفظ**.

بديل بسطر الأوامر من داخل مجلد الحزمة:

```bat
python apply_patch.py "مسار مجلد اللعبة"
```

الأداة تضيف ملفات التعريب إلى مجلد اللعبة فقط، وتتحقق من الملفات قبل النسخ، ولا تلمس ملفات الحفظ.

## الإزالة والاستعادة

1. أغلق اللعبة.
2. شغّل الأداة نفسها واضغط **إزالة التعريب**، أو نفّذ:

```bat
python remove_patch.py "مسار مجلد اللعبة"
```

فتُحذف ملفات التعريب ويعود المجلد إلى حالته الأصلية.
3. بديل دائم: Steam ← خصائص اللعبة ← الملفات المثبّتة ← **التحقق من سلامة ملفات اللعبة**.

> ملفات الحفظ والإعدادات الشخصية لا تُلمس.

## التحقق من الحزمة

```bat
certutil -hashfile LostAndFound_Arabic_v1.0.1.zip SHA256
```

البصمة الصحيحة موجودة في `SHA256SUMS.txt`. وللتحقق من ملفات الحزمة بعد فك الضغط:

```bat
python verify_patch.py
```

## تحذير برامج الحماية

الأداة لا تتصل بالإنترنت، ولا تحتاج صلاحيات مدير. بعض برامج الحماية تنبّه على سكربتات Python غير الموقّعة. لا تعطّل الحماية: استثنِ مجلد الحزمة أو افحص الملف في VirusTotal أو قارن البصمة في `SHA256SUMS.txt`.

## حدود التعريب

- لغة الصوت تبقى الإنجليزية (English)؛ الدبلجة الأصلية لا تتغير.
- اسم اللغة في قائمة الاختيار يظهر **Ar** بدل «العربية».
- اتجاه تسميات بعض شاشات الإعدادات يبقى من اليسار لليمين كما صُمّم في اللعبة، بينما النصوص العربية تُقرأ وتُعرض بشكل صحيح.
- الصور والشعارات واسم اللعبة تبقى كما هي.
- الترجمة غير رسمية، أُعدّت لهذه اللعبة وحدها؛ وأي تحديث من المطوّر قد يحتاج نسخة جديدة.
- صفحة التعريب لا تقدّم دعمًا لأي نسخة مقرصنة.

## سجل التغييرات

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

Install: close the game, unzip the pack, double-click `TML_Launcher.pyw`, pick the game folder (the one with `LostAndFound.exe`) and press **تثبيت التعريب** (install). Requires Python 3.10 or newer. Then open Settings → General Settings → Text Language → **Ar** → Save. Remove with the same tool; Steam → Verify integrity of game files also works. Save files and personal settings are never touched.

Download the latest version from [Releases](https://github.com/yumorgan34-netizen/Lost-and-Found-Arabic/releases).
This pack contains translation files only — no game assets. The game and its assets belong to their owners.
