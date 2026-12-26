# reading-rail-sidebar-plus

إضافة Obsidian لشريط تقدم القراءة في السايدبار، فورك من `reading-rail-sidebar` الأصلي. (المصدر: مشروع 09-إضافات-Obsidian، بند ١)

- **الريبو:** `Geno12415/reading-rail-sidebar-plus` (عام، JavaScript)
- **آخر إصدار:** 0.3.38 — 26 ديسمبر 2026، عليه علامات العناوين (heading marks) و7 ملفات في الـrelease.

## Features

- شريط تقدم القراءة مع علامات للعناوين داخل البار.
- تعدد لغات (i18n) — ملفات `locales.js` و`i18n.js`.
- زرار دعم (`sponsor.js`) وسيرفر مساعد (`server.js`) جوه الـrelease.

## Setup

انسخ ملفات الإصدار إلى `.obsidian/plugins/reading-rail-sidebar-plus/`:
`main.js` · `manifest.json` · `styles.css` · `locales.js` · `i18n.js` (و`server.js` / `sponsor.js` لو محتاجينهم). (المصدر: مشروع 09-إضافات-Obsidian، بند ١)

## Usage

افتح الإضافة من إعدادات Obsidian، والشريط يظهر في السايدبار ويتحرك مع السكرول. (المصدر: مشروع 09-إضافات-Obsidian، بند ١)

## Project structure

```
reading-rail-sidebar-plus/
├── main.js          # كود الإضافة
├── manifest.json    # بيانات الإضافة والإصدار
├── styles.css       # التنسيق
├── locales.js       # الترجمات
├── i18n.js          # طبقة الترجمة
├── server.js        # سيرفر مساعد (من الإصدار)
├── sponsor.js       # زرار الدعم
├── package.json     # ملفات توافق AI Studio (متضافة، مش من الأصل)
└── preview/index.html
```

## UNKNOWN

- أوامر التشغيل والـbuild من المصدر (الريبو بيتنشر بالملفات الجاهزة، مفيش build موثق).
- سبب توست «The dev server didn't start» في تطبيق AI Studio.

## قواعد مشتركة بين إضافات Obsidian الأربعة

1. **التوزيع:** كل إضافة بتتوزع بملفاتها الجاهزة (main.js / manifest.json / styles.css) — مفيش متجر هنا، والريبو هو المصدر.
2. **BRAT:** أداة معروفة في مجتمع Obsidian بتثبّت إضافة من ريبو GitHub مباشرة وتحدّثها منه. (معلومة عامة عن Obsidian، مش من مصادر المشروع — لو استخدمناها تتوثق هنا بتاريخها.)
3. **الـplugin id:** أي فورك بيحل محل نسخة مثبتة يحافظ على نفس الـid، وإلا إعدادات المستخدم (`data.json`) بتتصفّر.
4. **التوثيق:** كل ريبو مستقل وبياخد نسخته من الملفات دي؛ والمكرر جوه الريبو الواحد ممنوع. (إجابات الجرلنج، 26 ديسمبر)
