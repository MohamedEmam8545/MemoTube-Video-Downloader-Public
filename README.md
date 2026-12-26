<div align="center">

# 🎬 MemoTube

### محمّل فيديو وصوت لأندرويد — بحث سريع، تحميل متوازٍ، ومشغّل مدمج

![Platform](https://img.shields.io/badge/Platform-Android%207%2B-3DDC84?logo=android&logoColor=white)
![ABI](https://img.shields.io/badge/ABI-arm64--v8a-0EA5E9)
![Version](https://img.shields.io/badge/Version-V%201.0-F43F5E)
![Engine](https://img.shields.io/badge/Engine-yt--dlp%20%2B%20FFmpeg-8B5CF6)
![Languages](https://img.shields.io/badge/Languages-AR%20%7C%20EN%20%7C%20FR-F59E0B)

**تصميم: Mohamed Emam**

</div>

---

## ✨ نبذة

**MemoTube** تطبيق أندرويد لتحميل الفيديو والصوت من يوتيوب وفيسبوك وإنستجرام وتيك توك وغيرها،
مع بحث مباشر داخل التطبيق، ومشغّل مدمج، وإدارة كاملة للتحميلات.

> ⚠️ استخدم التطبيق فقط لتحميل محتوى يحق لك تحميله، والتزم بشروط كل منصة وبحقوق المؤلف.

---

## 📸 لقطات من التطبيق

<table>
<tr>
<td align="center"><img src="docs/screenshots/home.jpg" width="220"><br><sub>🏠 الشاشة الرئيسية</sub></td>
<td align="center"><img src="docs/screenshots/search.jpg" width="220"><br><sub>🔎 البحث في YouTube</sub></td>
<td align="center"><img src="docs/screenshots/soundcloud.jpg" width="220"><br><sub>🎵 البحث في SoundCloud</sub></td>
</tr>
<tr>
<td align="center"><img src="docs/screenshots/lists.jpg" width="220"><br><sub>📃 نتائج القوائم</sub></td>
<td align="center"><img src="docs/screenshots/playlist.jpg" width="220"><br><sub>☑️ اختيار ملفات القائمة</sub></td>
<td align="center"><img src="docs/screenshots/quality.jpg" width="220"><br><sub>🎚️ اختيار الجودة</sub></td>
</tr>
<tr>
<td align="center"><img src="docs/screenshots/google.jpg" width="220"><br><sub>🌐 بحث Google لكل المنصات</sub></td>
<td align="center"><img src="docs/screenshots/browse.jpg" width="220"><br><sub>📘 نتائج فيديو داخل المتصفح</sub></td>
<td align="center"><img src="docs/screenshots/youtube.jpg" width="220"><br><sub>▶️ تبويب YouTube</sub></td>
</tr>
<tr>
<td align="center"><img src="docs/screenshots/favorites.jpg" width="220"><br><sub>⭐ المفضلة</sub></td>
<td align="center"><img src="docs/screenshots/platforms.jpg" width="220"><br><sub>🧩 المنصات المدعومة</sub></td>
<td align="center"><img src="docs/screenshots/settings.jpg" width="220"><br><sub>⚙️ الإعدادات</sub></td>
</tr>
</table>

---

## 🚀 المميزات

### 🔎 البحث والاكتشاف
- بحث مباشر في **YouTube** و**SoundCloud** وتبويب **قوائم** لقوائم التشغيل.
- بحث **Google** مع فلاتر لكل منصة (TikTok، Facebook، Instagram، X…) على نتائج الفيديو.
- تبويب **YouTube** يعرض المحتوى المصري أولاً ثم العربي ثم العالمي.
- **عرض المزيد** لتحميل دفعات جديدة من النتائج دون إبطاء الشاشة.
- التقاط الروابط تلقائياً من الحافظة عند فتح التطبيق.

### ⬇️ التحميل
- قائمة جودات بأحجام تقريبية: **M4A و MP3 (128/192/320) و MP4 من 144p حتى 1080p**.
- **استخراج مسبق** للروابط أثناء اختيارك الجودة لتقليل زمن البدء.
- تحميل متعدد الاتصالات (**aria2c**) لتسريع الملفات.
- **إيقاف مؤقت واستكمال** للملفات وللقوائم كاملة.
- المهام لا تضيع عند إغلاق التطبيق أو تحديثه، وتعود جاهزة للاستكمال.
- سطر تشخيص **⏱** يبيّن زمن البدء والنقل والمعالجة لكل ملف.
- بعد الاكتمال: الصيغة والحجم الفعلي والجودة.
- **✂️ تحميل جزء من الفيديو أو الصوت** بتحديد وقت البداية والنهاية.
- غلاف وبيانات **MP3** تلقائياً (اختياري).

### 📃 القوائم
- تحميل قائمة كاملة أو ملفات محددة منها.
- **فحص الجديد**: يحدد الفيديوهات الجديدة فقط في القائمة.
- **منع التكرار**: يستبعد تلقائياً ما حُمّل سابقاً حتى بعد مسح السجل.
- **تشغيل الكل** وتشغيل أي عنصر مكتمل بالضغط عليه.

### ▶️ المشغّل المدمج
- **صوت:** شريط تمرير، تشغيل وإيقاف، السابق والتالي، خلط وتكرار، يعمل في **الخلفية** مع أزرار في الإشعار.
- **فيديو (على نمط MX Player):** إيماءات للتقديم والصوت والإضاءة، نقر مزدوج للقفز 10 ثوانٍ، قفل الشاشة، تكبير، نافذة مصغرة.

### 🗂️ التنظيم والمزيد
- الحفظ في `Download/MemoTube/Sound` و`Download/MemoTube/Video`.
- حالات **واتساب** (العادي والأعمال) مع حفظ ومشاهدة.
- مفضلة، وحذف سجل كل ملف على حدة أو السجل كله.
- ثيمات: **MemoTube 1** و**MemoTube 2** و**Black**، مع وضع ليلي ونهاري، وواجهة عربية وإنجليزية وفرنسية، مع اختيار اللغة عند أول تشغيل.
- ملفا إعدادات جاهزان: **المميزة** و**الافتراضية**.
- **تحديث مباشر** عند صدور إصدار جديد على GitHub.

---

## 📲 التثبيت

1. من صفحة [**Releases**](../../releases) نزّل أحدث ملف `.apk`.
2. فعّل "التثبيت من مصادر غير معروفة" لمتصفحك أو مدير الملفات.
3. ثبّت الملف، وللتحديث ثبّت فوق النسخة الحالية.

## 🛠️ البناء من المصدر

```bash
git clone https://github.com/MohamedEmam8545/MemoTube-Video-Downloader
cd MemoTube-Video-Downloader
gradle assembleDebug        # الناتج: app/build/outputs/apk/debug/
```

يعتمد على: **Kotlin** و**youtubedl-android 0.18** و**FFmpeg** و**aria2c**.

## 🔒 الأمان

- يُقبل فقط رابط `http/https` بلا مسافات قبل تمريره إلى المحرك.
- لا نسخ احتياطي لبيانات التطبيق، والنسخة غير قابلة للتصحيح (debuggable = false).
- ملفات الدخول (الكوكيز) مؤقتة وتُحذف عند التشغيل التالي.
- روابط التحديث تُقبل من إصدارات هذا المستودع فقط عبر https.

## 🗺️ خارطة الطريق

- [ ] مُستخرج مكتوب داخل التطبيق لتقليل زمن بدء يوتيوب.
- [ ] تنبيه تلقائي بفيديوهات القوائم الجديدة.
- [ ] تحميل الترجمة وتضمينها.

## 📄 الترخيص

_يُحدَّد لاحقاً._

---

<div align="center">

صُنع بـ ❤️ بواسطة **Mohamed Emam** · © MemoTube 2027

</div>
