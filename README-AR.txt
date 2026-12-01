Chess Mentor - مشروع أندرويد لبناء APK

المشروع يحوّل نسخة الويب الحالية إلى تطبيق Android بسيط يستخدم WebView.
ملف APK غير مضمّن هنا؛ يجب تشغيل عملية البناء في GitHub Actions لأن بيئة Android SDK غير متوفرة في جلسة الإنشاء الحالية.

طريقة البناء من هاتف Android:
1. فك ضغط ChessMentor-Android.zip.
2. افتح github.com وسجّل الدخول أو أنشئ حساباً.
3. أنشئ مستودعاً جديداً باسم ChessMentor، واجعله Private أو Public.
4. ارفع جميع محتويات المجلد إلى المستودع (وليس ملف ZIP نفسه).
5. افتح تبويب Actions وفعّل workflows إذا طلب GitHub ذلك.
6. اختر Build Chess Mentor APK ثم Run workflow.
7. بعد نجاح البناء، افتح نتيجة التشغيل وانزل إلى Artifacts.
8. نزّل Chess-Mentor-APK.zip، ثم فك ضغطه وثبّت app-debug.apk.

ملاحظات:
- هذا APK تجريبي موقّع بمفتاح debug، مناسب للتجربة وليس للنشر في المتجر.
- تحميل مكتبة chess.js في نسخة الويب يتم من CDN، لذلك تحتاج اللعبة إلى الإنترنت عند التشغيل.
- الخصم الحالي بسيط وليس Stockfish. إضافة Stockfish وقاعدة افتتاحيات واسعة مرحلة لاحقة.
