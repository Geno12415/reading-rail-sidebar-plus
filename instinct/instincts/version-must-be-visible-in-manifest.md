---
id: version-must-be-visible-in-manifest
type: instinct
domain: release
confidence: high
scope: أي إضافة بتتوزع كملفات جاهزة (Obsidian / Chrome)
---
**Trigger:** قبل أي إصدار جديد لإضافة.

**Action:** أتأكد إن رقم الإصدار في `manifest.json` اتغيّر فعلاً قبل عمل tag/release، وأتأكد إن الملفات المنشورة هي نفس نسخة الكود اللي اتاختبرت.

**Evidence:** إصدار 0.3.38 (26 ديسمبر) اتعمل بعد ما اتأكد إن الكود الجديد (heading marks) موجود في الملفات المنشورة، وإن الرقم اتغيّر من 0.3.37. (المصدر: الريبو + إجابات الجرلنج بند 55)
