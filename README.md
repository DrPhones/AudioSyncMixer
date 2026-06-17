# AudioSyncMixer
AudioSyncMixer
# 🎚️ Audio Sync Mixer — Android App

تطبيق أندرويد احترافي لدمج صوت المغني مع الموسيقى تلقائياً مع مزامنة BPM كاملة.

---

## 📁 هيكل المشروع

```
AudioSyncMixer/
├── app/
│   ├── src/main/
│   │   ├── java/com/audiosync/mixer/
│   │   │   ├── audio/
│   │   │   │   └── BpmDetector.kt          ← تحليل BPM بـ TarsosDSP
│   │   │   ├── processing/
│   │   │   │   ├── AudioProcessor.kt       ← معالجة FFmpeg (extract/stretch/mix/export)
│   │   │   │   └── MixingPipeline.kt       ← تنسيق خطوات المعالجة كاملة
│   │   │   ├── ui/
│   │   │   │   └── MainActivity.kt         ← الواجهة الرئيسية
│   │   │   ├── utils/
│   │   │   │   └── FileUtils.kt            ← أدوات مساعدة للملفات
│   │   │   └── viewmodel/
│   │   │       └── MainViewModel.kt        ← إدارة الحالة (MVVM)
│   │   ├── res/
│   │   │   ├── layout/activity_main.xml    ← واجهة المستخدم
│   │   │   ├── values/strings.xml
│   │   │   ├── values/colors.xml
│   │   │   ├── values/themes.xml
│   │   │   └── xml/file_paths.xml
│   │   └── AndroidManifest.xml
│   └── build.gradle.kts
├── gradle/libs.versions.toml               ← جميع الإصدارات هنا
├── build.gradle.kts
├── settings.gradle.kts
└── gradle.properties
```

---

## ⚙️ Pipeline المعالجة (الخطوات التسعة)

```
URI Input (Vocal + Music)
        │
        ▼
[1] resolveInputPath()     ← نسخ الملف من URI إلى cache
        │
        ▼
[2] extractAudio()         ← FFmpeg: استخراج WAV 44100Hz stereo
        │
        ▼
[3] applyNoiseReduction()  ← FFmpeg afftdn: إزالة الضوضاء
        │
        ▼
[4] BpmDetector.detect()   ← TarsosDSP ComplexOnsetDetector + Energy Fallback
        │
        ▼
[5] trimLeadingSilence()   ← FFmpeg silenceremove: مزامنة نقطة البداية
        │
        ▼
[6] timeStretchToMatchBpm()← FFmpeg atempo chain: تمدد زمني بدون تغيير pitch
        │
        ▼
[7] normalizeLoudness()    ← FFmpeg loudnorm EBU R128: -16 LUFS
        │
        ▼
[8] mixTracks()            ← FFmpeg amix + acompressor + aecho + alimiter
        │
        ▼
[9] exportFinalMix()       ← MP3 320kbps output → /files/outputs/
```

---

## 🚀 تشغيل المشروع على Android Studio

### المتطلبات الأساسية
- Android Studio Hedgehog (2023.1.1) أو أحدث
- JDK 17
- Android SDK 34
- جهاز/محاكي Android API 26+ (Android 8.0 Oreo)

### الخطوات

**1. فتح المشروع**
```
File → Open → اختر مجلد AudioSyncMixer
```

**2. مزامنة Gradle**
```
انتظر حتى تنتهي مزامنة Gradle تلقائياً
أو: File → Sync Project with Gradle Files
```

**3. قبول الـ NDK (إن طُلب)**
```
SDK Manager → SDK Tools → NDK (Side by side) → تثبيت
```

**4. تشغيل على جهاز حقيقي (موصى به)**
```
Run → Run 'app'   أو Shift+F10
```

> **ملاحظة مهمة:** FFmpegKit يعمل بشكل أفضل على جهاز حقيقي.
> المحاكي يعمل لكن المعالجة قد تكون أبطأ بكثير.

---

## 📦 Dependencies الرئيسية

| المكتبة | الإصدار | الاستخدام |
|---------|---------|-----------|
| `ffmpeg-kit-full` | 6.0-2 | معالجة الصوت والفيديو |
| `TarsosDSP` | 2.4 | كشف BPM وتحليل الصوت |
| `lifecycle-viewmodel-ktx` | 2.8.2 | MVVM ViewModel |
| `kotlinx-coroutines-android` | 1.8.1 | معالجة async |
| `material` | 1.12.0 | Material 3 UI |
| `documentfile` | 1.0.1 | التعامل مع URIs |

---

## 🎛️ تخصيص الإعدادات

### تغيير مستوى الصوت (في MixingPipeline.kt):
```kotlin
vocalGain = 0.95f,   // صوت المغني: 0.0 → 1.0
musicGain = 0.82f,   // الموسيقى:   0.0 → 1.0
```

### تغيير جودة الإخراج (في MixingPipeline.kt):
```kotlin
processor.exportFinalMix(mixedWav, AudioProcessor.OutputFormat.MP3)  // MP3 320k
// أو:
processor.exportFinalMix(mixedWav, AudioProcessor.OutputFormat.AAC)  // AAC 256k
processor.exportFinalMix(mixedWav, AudioProcessor.OutputFormat.WAV)  // WAV Lossless
```

### تغيير قوة إزالة الضوضاء (في AudioProcessor.kt):
```kotlin
// nr=12: قوة الإزالة (1-97), nf=-25: حد الضوضاء بالـ dB
"-af \"afftdn=nr=12:nf=-25:tn=1\""
```

---

## 📱 الصيغ المدعومة

**مدخلات:**
- فيديو: MP4, MKV, AVI, MOV, WebM
- صوت: MP3, WAV, AAC, OGG, FLAC, M4A, OPUS

**مخرجات:**
- MP3 (320 kbps) — الافتراضي
- AAC (256 kbps)
- WAV (Lossless)

---

## 🔧 حل المشاكل الشائعة

**مشكلة: "INSTALL_FAILED_NO_MATCHING_ABIS"**
```
تأكد من إضافة ABI الصحيح في build.gradle.kts:
abiFilters += listOf("arm64-v8a", "armeabi-v7a", "x86_64")
```

**مشكلة: FFmpeg يفشل مع خطأ "No such file"**
```
الملفات يجب نسخها من URI إلى cache قبل المعالجة.
resolveInputPath() تتولى هذا تلقائياً.
```

**مشكلة: BPM detection غير دقيق**
```
- تأكد أن الملف يحتوي على إيقاع واضح
- الحد الأدنى المدعوم: 40 BPM
- الحد الأقصى المدعوم: 250 BPM
- الفولباك التلقائي: 120 BPM
```

**مشكلة: الذاكرة تنفد أثناء المعالجة**
```
android:largeHeap="true" مضاف في AndroidManifest
إن استمرت المشكلة: قلل BUFFER_SIZE في BpmDetector من 2048 إلى 1024
```

---

## 📄 الترخيص

MIT License — للاستخدام الحر في مشاريع شخصية وتجارية.

---

> **ملاحظة:** يستخدم ffmpeg-kit-full الذي يشمل جميع codecs.
> إن أردت حجماً أصغر، استبدله بـ `ffmpeg-kit-audio` (صوت فقط بدون فيديو).
