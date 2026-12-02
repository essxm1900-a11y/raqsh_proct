# مشروع APK Builder

تم ترتيب هذا المشروع تلقائياً بواسطة APK Builder.

## معلومات المشروع
- **الاسم:** raqsh_project
- **النوع:** android
- **الحجم:** 24793 بايت
- **عدد الملفات:** 20
- **لغات البرمجة:** Kotlin
- **درجة التحليل الذكي:** 65%
- **نظام البناء المختار:** Gradle
- **سبب الاختيار:** تم العثور على ملفات Gradle وإضافة Android

## خطة الفحص قبل البناء
- التحقق من نوع المشروع وملفات التعريف
- التحقق من AndroidManifest.xml وإعدادات Gradle
- تحديد نسخة Java وGradle وAndroid SDK المناسبة
- البناء ثم التحقق من سلامة APK
- استبعاد أسماء ملفات الاعتماد المعروفة قبل الرفع

## التنظيم
- `APKBUILDER_PROJECT.md`: ملخص المشروع وطريقة تنظيمه.
- `.apkbuilder/project-info.json`: بيانات قابلة للقراءة آلياً.
- `.apkbuilder/analysis-report.md`: تقرير الفحص والاعتماديات والاختبارات.
- `.github/workflows/apk-builder.yml`: سير عمل البناء على GitHub Actions.

## أمر البناء المقترح
`gradle assembleDebug`
