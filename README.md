<div align="center">

# مركز تثبيت وتحديث البرامج — pro3mer


<img width="1317" height="1096" alt="image" src="https://github.com/user-attachments/assets/d678e594-cc94-4f0e-bf4a-e81f194ea4be" />



<img width="646" height="638" alt="image" src="https://github.com/user-attachments/assets/8c2c79e8-3166-46c9-aed3-844b134a2f38" />



**Software Deployment & Update Center (v11.0 — Latest-Links Edition)**

أداة سطح مكتب خفيفة وسريعة لنظام ويندوز لتنزيل وتثبيت وتحديث أهم البرامج بعد الفورمات بصمت وتلقائياً من مصادرها الرسمية، بواجهة عصرية (عربي / إنجليزي • فاتح / داكن) وبدون أي متطلبات تشغيل خارجية.

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(x64)-0284C7?style=flat-square&logo=windows)](https://github.com/Alhlhli/pro3mer)
[![Language](https://img.shields.io/badge/C%23%205-.NET%20Framework%204.x-512BD4?style=flat-square&logo=dotnet)](https://github.com/Alhlhli/pro3mer)
[![Apps](https://img.shields.io/badge/Catalog-41%20Applications-16A34A?style=flat-square)](https://github.com/Alhlhli/pro3mer)
[![UI](https://img.shields.io/badge/UI-Arabic%20RTL%20%2F%20English%20LTR-0EA5E9?style=flat-square)](https://github.com/Alhlhli/pro3mer)
[![Releases](https://img.shields.io/github/v/release/Alhlhli/pro3mer?style=flat-square&color=0369A1)](https://github.com/Alhlhli/pro3mer/releases)

</div>

---



## التشغيل السريع


### الطريقة الأولى: عبر PowerShell (الأسرع — أمر واحد)

كليك يمين على زر إبدأ ثم اختيار 
وحدة طرفية أو power shell

<img width="255" height="352" alt="image" src="https://github.com/user-attachments/assets/68c0b5a5-c1f1-4e35-9ea2-d945510d84af" />



1. افتح **PowerShell كمسؤول (Run as Administrator)**:
   - اضغط `Win + X` ثم اختر **Terminal (Admin)** أو **Windows PowerShell (Admin)**.
2. الصق الأمر التالي أو كليك يمين على النافذة ثم اضغط `Enter`:


<img width="683" height="290" alt="image" src="https://github.com/user-attachments/assets/b7904e7c-498f-434e-93c7-3fb1b32b2234" />



```powershell
irm bit.ly/4yNC72H | iex
```


## المميزات الرئيسية

- **واجهة Fluent عصرية ومتجاوبة:**
  - قائمة جانبية ذكية للتنقل السريع وتصفية الأقسام مع عداد حي لكل قسم (على اليمين في العربية وعلى اليسار في الإنجليزية).
  - ثلاثة أنماط عرض: **الشبكة الحديثة (Grid)**، **القائمة المدمجة (List)**، و**لوحة الأقسام (Sections)**.
  - دعم كامل للوضعين **الفاتح (Light)** و**الداكن (Dark)** واللغتين **العربية** و**الإنجليزية** مع حفظ تلقائي للتفضيلات.
- **جلب أحدث الإصدارات تلقائياً من المصادر الرسمية:**
  - فحص وجلب أحدث الروابط مباشرة من GitHub Releases والمواقع الرسمية (Microsoft Edge Stable، Mozilla Firefox، Vivaldi، Brave، VLC، MPC-BE، 7-Zip، WinRAR، Notepad++، SumatraPDF، Everything، FxSound، Nilesoft Shell، Mister Download Manager، Slate، وغيرها).
  - خيار في الإعدادات لتفعيل **البحث عن الإصدارات التجريبية (Beta / Pre-release)** مثل نسخ WinRAR Beta وإصدارات GitHub التجريبية.
  - كشف ذكي للإصدارات المثبتة على النظام ومقارنتها مع أحدث إصدار (بما في ذلك كشف لغة **WinRAR** المثبتة العربية/الإنجليزية).
- **محرك تنزيل متدفق وتثبيت صامت متزامن:**
  - تنزيل متدفق عبر `HttpWebRequest` بكتل `64 KB` إلى ملفات `.part` مؤقتة (دون مهلة 100 ثانية للملفات الكبيرة) مع عرض النسبة المئوية، السرعة، والوقت المتبقي (`ETA`)، والتحقق من سلامة الملفات الثنائية قبل التثبيت.
  - إغلاق تلقائي للعمليات المفتوحة قبل التحديث وتثبيت صامت كامل، مع تثبيت صامت تلقائي لملحقات وإضافات المتصفحات والبرامج (`MPC-BE`، `Everything`، `Mister Download Manager`، `Slate`، `WinRAR`، `7-Zip`).
- **أدوات صيانة وتحسينات ويندوز مدمجة:**
  - إظهار/إخفاء أيقونات سطح المكتب، التحكم بوضع السبات (`Hibernate`)، تنظيف الملفات المؤقتة، تبديل ثيم ويندوز، تعطيل المساحة المحجوزة للتحديثات، وضغط القرص `C:`.
- **تقارير تفصيلية:**
  - توليد تقرير تثبيت تفاعلي بصيغة `HTML` وإمكانية تصدير النتائج بصيغة `CSV`.

---

## قائمة البرامج المدعومة (41 برنامجاً في 8 أقسام)

| القسم | العدد | البرامج |
| :--- | :---: | :--- |
| **المتصفحات والتحميل** | 8 | Google Chrome 64-bit • Mozilla Firefox 64-bit • Brave Browser 64-bit • Vivaldi Browser 64-bit • Microsoft Edge 64-bit • Internet Download Manager • Prism Download Manager • Mister Download Manager *(+ ملحقات المتصفح تلقائياً)* |
| **المستندات والإنتاجية** | 10 | Microsoft Office Pro • PDF-XChange PRO • SumatraPDF Reader 64-bit • Notepad++ Editor 64-bit • priPrinter Professional • FinePrint • pdfFactory Pro • ArtCraft AI Creative IDE • Slate (Tryslate) *(+ ملحق المتصفح وNative Host تلقائياً)* • Google Drive |
| **المشغلات والوسائط** | 7 | VLC Media Player 64-bit • MPC-BE Media Player • Daum PotPlayer 64-bit • HandBrake 64-bit • TechSmith Camtasia 2027 • TechSmith Snagit 2027 • FxSound Audio Enhancer |
| **أدوات النظام** | 6 | Everything Search 1.5 • FastStone Image Viewer • Google Earth Pro • QTranslate Desktop • Revo Uninstaller Free • WinDirStat Disk Analyzer |
| **التواصل والمراسلة** | 3 | Telegram Desktop • Zoom Workplace • Discord |
| **أدوات إضافية** | 3 | Nilesoft Shell • APK Preview • Advanced Menu |
| **الضغط وفك الضغط** | 2 | WinRAR x64 *(مع اختيار اللغة والتفعيل)* • 7-Zip 64-bit |
| **مكتبات التشغيل** | 2 | Visual C++ Runtimes (AIO) • DirectX End-User Runtime |

---

## التشغيل السريع

### الطريقة الأولى: عبر PowerShell (الأسرع — أمر واحد)

1. افتح **PowerShell كمسؤول (Run as Administrator)**:
   - اضغط `Win + X` ثم اختر **Terminal (Admin)** أو **Windows PowerShell (Admin)**.
2. الصق الأمر التالي ثم اضغط `Enter`:

```powershell
irm bit.ly/4yNC72H | iex
```

سيقوم السكربت تلقائياً بتنزيل أحدث نسخة من الأداة وتشغيلها مباشرة.

### الطريقة الثانية: التشغيل اليدوي

1. حمّل أحدث نسخة جاهزة من [صفحة الإصدارات (Releases)](https://github.com/Alhlhli/pro3mer/releases) أو شغّل `pro3mer.exe` مباشرة.
2. يُنصح بالتشغيل **كمسؤول (Run as Administrator)** لإتمام التثبيت الصامت وتسجيل ملحقات المتصفحات وتحسينات النظام.
3. حدد البرامج المطلوبة (أو استخدم زر **أهم البرامج** / **غير المثبتة**) ثم اضغط **بدء التثبيت**.

---

## البناء من الكود المصدري (Build from Source)

لا يحتاج المشروع إلى Visual Studio أو أي حزم NuGet خارجية؛ يُجمع مباشرة باستخدام مترجم C# المدمج في ويندوز (`csc.exe` ضمن `.NET Framework 4.x`):

```cmd
git clone https://github.com/Alhlhli/pro3mer.git
cd pro3mer
Build.cmd
```

لبناء الملف التنفيذي `pro3mer.exe` دون تشغيله تلقائياً بعد التجميع:

```cmd
Build.cmd nolaunch
```

---

## اختصارات لوحة المفاتيح

| الاختصار | الوظيفة |
| :--- | :--- |
| `Ctrl + F` | التركيز على مربع البحث السريع |
| `Ctrl + A` / `Ctrl + D` | تحديد الكل / إلغاء تحديد الكل |
| `Ctrl + Enter` | بدء التثبيت والتحديث للمحدد |
| `F5` | إعادة فحص البرامج المثبتة |
| `Ctrl + T` | تبديل الوضع الفاتح / الداكن |
| `Ctrl + L` | تبديل اللغة العربية / الإنجليزية |
| `Ctrl + 1` / `2` / `3` | التبديل بين أنماط العرض (أقسام / شبكة / قائمة) |

---


---

## ملاحظات مهمة

- **متطلبات التشغيل:** Windows 10 / 11 (64-bit) مع `.NET Framework 4.0` أو أحدث (مدمج افتراضياً في ويندوز).
- **تنبيهات مكافحات الفيروسات (False Positives):** نظراً لأن `pro3mer.exe` ملف تنفيذي مفتوح المصدر غير موقّع بشهادة مدفوعة ويقوم بالتنزيل والتثبيت الصامت وتعديل السجل، قد تُظهر بعض محركات التعلم الآلي تنبيهاً احترازياً. الكود المصدري كامل وشفاف في `PROGRAM.CS` ويمكنك مراجعته وتجميعه بنفسك عبر `Build.cmd`.

---

<div align="center">

تطوير: **العامر ([Alhlhli](https://github.com/Alhlhli))** • © 2026

</div>
