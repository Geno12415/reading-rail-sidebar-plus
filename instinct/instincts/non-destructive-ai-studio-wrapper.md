---
id: non-destructive-ai-studio-wrapper
type: instinct
domain: workflow
confidence: medium
scope: أي ريبو إضافة بيستورد في Google AI Studio
---
**Trigger:** قبل ما أستورد ريبو إضافة في تطبيق AI Studio أو أضيف ملفات توافق له.

**Action:** أضيف ملفات التوافق (`package.json`، `preview/index.html`) في الجذر من غير لمس ملفات الإضافة الأصلية، وأتحقق إن كود الإضافة ما اتغيرش بايت ببايت.

**Evidence:** استيراد `reading-rail-sidebar-plus` في AI Studio (26 ديسمبر): اتأكد إن الكود مطابق للأصل بايت ببايت بعد إضافة الملفين. (المصدر: مشروع 09-إضافات-Obsidian، بند ١)
