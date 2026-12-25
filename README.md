# محوّل الملفات

موقع عربي (PWA) لتحويل الملفات من أي نوع لأوسع مخرجات ممكنة، بلا حد للصفحات.
التحويل محلي بالكامل في المتصفح، ولا تُرفع الملفات لأي خادم.

## ما يدعمه

- **PDF (كل الصفحات):** Excel XLSX، Word DOCX، صور PNG/JPG/WEBP، HTML، Markdown، CSV، JSON، TXT، PDF مضغوط، فصل الصفحات ZIP، وحزمة ZIP فيها النص والصور وExcel وWord. استخراج الجداول بمواضع الكلمات تقريبي وقد يحتاج مراجعة في الجداول المعقدة، وPDF المصوّر بلا طبقة نص يخرج نصه فارغًا (الصور تعمل).
- **مستندات:** DOCX وODT وRTF وEPUB وDOC (استخراج نص) ← PDF/DOCX/HTML/MD/TXT/XLSX/CSV/JSON/ZIP.
- **عروض:** PPTX وODP وPPT (استخراج نص) ← PDF/DOCX/HTML/MD/TXT/XLSX/CSV/JSON/ZIP مع الصور المستخرجة.
- **جداول وبيانات:** XLSX/XLS/ODS وCSV وTSV وJSON وXML ← XLSX/CSV/TSV/JSON/XML/HTML/MD/TXT/PDF/DOCX.
- **نصوص وأكواد وHTML:** ← PDF/DOCX/HTML/MD/TXT/EPUB/XLSX/CSV/JSON/ZIP.
- **صور:** PNG/JPG/WEBP/GIF/BMP/ICO/SVG/TIFF/AVIF/HEIC ← PNG/JPG/WEBP/AVIF/BMP/TIFF/ICO/PDF/DOCX/HTML/ZIP (AVIF حسب دعم المتصفح).
- **أرشيف:** ZIP/RAR/7Z/TAR/GZ/BZ2/XZ ← ZIP أو قائمة محتويات أو فك ضغط (عبر 7z-wasm).
- **خطوط:** TTF/OTF/WOFF/WOFF2 ← معلومات TXT/JSON ومعاينة HTML/PDF.
- **صوت:** MP3/WAV/OGG/M4A/AAC/FLAC/OPUS/WMA تبادلًا عبر ffmpeg.wasm.
- **فيديو:** MP4/WEBM/MOV/MKV/AVI/WMV/FLV/GIF واستخراج الصوت MP3/WAV/AAC/FLAC.
- **ملفات متعددة:** دمج صور أو PDF في PDF واحد، أو ZIP، أو TAR.

قيود صريحة: صيغ مغلقة بلا مكتبة متصفح (مثل DOC/PPT القديمة) استخراجها نصي تقريبي فقط،
والملفات الكبيرة خصوصًا الفيديو تعتمد على ذاكرة الجهاز، وأول تحويل وسائط يحمّل محرك ffmpeg.wasm.

## PWA

- قابل للتثبيت على الجوال كتطبيق (`manifest.webmanifest` + أيقونات 192/512/maskable و180 لآيفون).
- يعمل دون اتصال بعد أول زيارة عبر `sw.js` (الواجهة مخزّنة، ومكتبات CDN شبكة أولًا ثم كاش).
- زر تثبيت يظهر عند توفر `beforeinstallprompt`، وشرح تثبيت آيفون من سفاري داخل الصفحة.
- وضع داكن/فاتح بزر ◐ في الترويسة.

## الملفات

`index.html`، `manifest.webmanifest`، `sw.js`، `icon-192.png`، `icon-512.png`،
`icon-maskable-512.png`، `apple-touch-icon.png` — كلها في الجذر، نشر ثابت بلا بناء.
