# HIND VIDEO AI (v3)

مشروع Android Studio محدث يضم خط أنابيب استدلال محلي (TFLite/LiteRT Tile Runner) + Media3 Transformer + OpenGL ES.

- المطور: Mohanad Al-Aidi
- الاستوديو: HIND GAME STUDIO
- بدون API Key أو اشتراك مدفوع.

## ملاحظات مهمة جداً
1. **الأوزان الخارجية**: لأسباب تقنية وقانونية (عدم توفر إنترنت لتحميل أوزان مدرّبة مسبقاً في بيئة التوليد)، لا يحتوي الملف على أوزان Real-ESRGAN/RIFE مدمجة. ضع ملف `.tflite` حقيقي داخل `app/src/main/assets/models/` (مثل `esrgan_x2.tflite`).
2. **المعالجة بالـ Tiles**: `TileProcessor.kt` يقسم الإطار إلى أجزاء مع هامش تداخل (Overlap) ويعيد تركيبه لتقليل استهلاك RAM.
3. **120 FPS**: لا يتم استخدام Frame Dropping؛ يُمنع التصدير بـ 120 FPS ما لم يتوفر نموذج Interpolation مدمج.
