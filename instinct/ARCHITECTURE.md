# ARCHITECTURE — reading-rail-sidebar-plus

## Overview

إضافة Obsidian (JavaScript، بدون build موثق) بتضيف شريط تقدم قراءة في السايدبار. الفورك مبني على `reading-rail-sidebar` الأصلي، وبيضيف علامات العناوين وطبقة ترجمة. (المصدر: مشروع 09-إضافات-Obsidian، بند ١ + إصدار 0.3.38، 26 ديسمبر)

## Components

| المكوّن | المسؤولية | الملف |
|---|---|---|
| Entry / lifecycle | تسجيل الإضافة وربطها بدورة حياة Obsidian | `main.js` |
| Manifest | الاسم والإصدار والحد الأدنى لإصدار Obsidian | `manifest.json` |
| Styles | شكل الشريط وعلامات العناوين | `styles.css` |
| i18n | تحميل الترجمات واختيار اللغة | `i18n.js` + `locales.js` |
| Sponsor | زرار دعم داخل الإعدادات | `sponsor.js` |
| Dev server helper | سيرفر مساعد بيستخدمه تطبيق AI Studio | `server.js` |

## Data flow

```
نص النوت في العارض
   → main.js يحسب نسبة التقدم وموضع العناوين
   → styles.css يرسم البار والعلامات
   → i18n.js يختار نص الواجهة حسب اللغة
```
(المصدر: تجميع من مكونات الإصدار 0.3.38. تفاصيل داخل الكود = **UNKNOWN**)

## External services

- **GitHub** — `Geno12415/reading-rail-sidebar-plus`، والـreleases هي قناة التوزيع (7 ملفات في 0.3.38).
- **Google AI Studio** — تطبيق مستورد على حساب «adolf» بمعرّف `bd019694-8a2c-4f03-aa2a-b3ab90ac0713`، مربوط بالريبو، ومتضاف له `package.json` و`preview/index.html` كملفات توافق. (المصدر: مشروع 09-إضافات-Obsidian، بند ١)

## Constraints

1. الإضافة عامة (Public) ومتاحة على GitHub.
2. مفيش مجلد `docs/` ولا Issues على الريبو — الملفات دي أول توثيق.
3. الاحتفاظ بنفس الـplugin id مطلوب لأي فورك بيحل محل نسخة مثبتة (قاعدة مشتركة بين الإضافات الأربعة).
4. ملفات التوافق (`package.json`، `preview/`) ممنوع تلمس كود الإضافة نفسه.

## UNKNOWN

- بنية الـclasses/الوحدات جوه `main.js`.
- طريقة حساب مواضع العناوين بالتفصيل.
- سبب فشل dev server في AI Studio.
