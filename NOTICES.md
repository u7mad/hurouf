# المصادر والحقوق · Credits and notices

[العربية](README.md#arabic) · [English](README.en.md)

<div dir="rtl">

طوّر أحمد (Ahmad) حروف. تتضمن كل حزمة ٩٥ عائلة. تضم مجموعة حروف ٤٨ عائلة و١٧٤ ملفًا، وتضم المجموعة المفتوحة ٤٧ عائلة و٩٣ ملفًا. تختلف رخص الخطوط عن رخص مكوّنات البرنامج. راجع شروط كل عائلة قبل التعديل أو إعادة التوزيع أو الاستخدام التجاري.

تجد تفاصيل المصدر في ملف `SOURCES.md` داخل موارد التطبيق، ونص رخصة كل عائلة مفتوحة في `OFL.txt` بجانب ملفاتها. حقوق الخطوط محفوظة لأصحابها.

</div>

## Fonts

The Hurouf collection contains 48 families in 174 OTF files. These are distributed with Hurouf by permission, separately from the open font collection. The 47 families in the open collection come from [Google Fonts](https://github.com/google/fonts/tree/d50d12f162efc7bde4ce60f64b03949c56c9f317/ofl). Each carries its own copyright and SIL Open Font License in `OFL.txt`. See the packaged `SOURCES.md` for family and designer credits. Check the terms for the specific family before modifying, redistributing or using it commercially.

## Software

Both packages retain their third-party notices. The application resources are under `Hurouf.app/Contents/Resources/app` on macOS and `Hurouf/resources/app` on Windows.

| Component | Notices and acknowledgments |
| --- | --- |
| Electron and Chromium | `LICENSE` and `LICENSES.chromium.html` in the Mac Resources folder or the Windows Hurouf folder |
| Font parsing and archives | fontkit, yauzl, yazl and their runtime dependencies in `node_modules` |
| Image processing and OCR | OpenCV.js, Tesseract.js, Tesseract Core and Arabic and English language data in `vendor` |
| Image comparison | Pixelmatch by Mapbox, with its notice in `vendor/pixelmatch.js` |
| Icons | Lucide, see `LICENSE-Lucide.txt` |
| Duplicate review | Cicero, see `vendor/LICENSE-Cicero.txt` |
| File monitoring and font pairing | Chokidar and Font Intelligence contributors, with notices preserved in the corresponding distribution files |

Made by [Ahmad](https://github.com/u7mad) · [X](https://x.com/u7madx)
