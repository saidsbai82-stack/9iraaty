# عالم الحروف — Android (Capacitor) · الستايل المغربي

مشروع Android Studio مبني على تطبيق «عالم الحروف» (`com.huroofi.world` · النسخة 2.1.0 · versionCode 40).
المحتوى والوظائف نفسها، والتغيير فقط في **التصميم**: ألوان كريمية، شريط خشبي، إطارات ذهبية، نقش زليج، أقواس، خط Cairo، وشخصيتا يامين وسلمى.

## البنية
- `www/` : ملفات الويب (النسخة المبنية، لا يوجد كود المصدر الأصلي). التصميم كله في `www/theme.css`.
- `www/characters/` : صور يامين وسلمى (WebP شفاف). `www/fonts/` : خط Cairo (رخصة OFL).
- `android/` : مشروع Android Studio (Capacitor 9 · AGP 9 · compileSdk 37 · minSdk 26).
- `design/` : نسختان قديمتان من التصميم (بنفسجي وتيل) للرجوع إليهما عند الحاجة.

## أول تشغيل
```bash
npm install            # يتطلب Node 24+
npx cap sync android   # ينسخ www/ إلى android ويحدّث الإضافات
npx cap open android   # يفتح Android Studio
```

## قبل البناء
1. **Firebase / الإشعارات**: ضع ملف `google-services.json` الخاص بمشروعك فـ `android/app/` (الملف مستثنى من git). بدونه التطبيق يعمل، لكن الإشعارات لا.
2. **applicationId**: `com.huroofi.world`. إذا كان التطبيق منشورا على Google Play بحساب مطور آخر، غيّره في `capacitor.config.json` و`android/app/build.gradle`.
3. **التوقيع والنشر**: أنشئ مفتاحك الخاص (Build > Generate Signed Bundle) وارفع ملف AAB. لا ترفع ملفات `.jks` إلى GitHub.

## تعديل التصميم
عدّل `www/theme.css` ثم `npx cap sync android`. غيّر اسم الكاش في `www/sw.js` (`huroofi-v9-dialogs`) عند كل تعديل ليظهر التحديث.

## ملاحظات
- لم يُختبر المشروع على جهاز أندرويد؛ التجربة الوحيدة كانت فمتصفح بحجم هاتف.
- خط Cairo: SIL Open Font License 1.1 (`www/fonts/Cairo-OFL-LICENSE.txt`).
