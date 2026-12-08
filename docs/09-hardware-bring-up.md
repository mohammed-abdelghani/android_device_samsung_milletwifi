<!-- SPDX-License-Identifier: Apache-2.0 -->

# Hardware bring-up — android_device_samsung_milletwifi

<a id="english"></a>
## English

This checklist covers the verification steps that could not be executed during documentation because no physical device was attached. Every command below is **not executed**; run them only on a device you are prepared to wipe.

## Preconditions

- Unlocked bootloader on the target `milletwifi` device (unlocking wipes userdata).
- A bootable image set built from a synced Pixel Experience Plus tree with the vendor blobs extracted.
- `adb` and `fastboot` binaries from the Android SDK platform-tools.

## Flashing (not executed)

```bash
fastboot flash boot boot.img
fastboot flash system system.img
fastboot flash vendor vendor.img
fastboot -w reboot        # wipes userdata; required on first flash
```

Expected result: device boots into the Pixel Experience Plus setup wizard. AVB may reject unsigned images; the expected failure mode is a reboot loop or a verification error on the bootloader screen.

## Serial console (not executed)

If a UART adapter is attached to the tablet's service points, the kernel command line in the device tree (`chosen`/`bootargs` in the kernel repository DTS) determines the console device. Capture the boot log from power-on to `init` start and check for:

- kernel version banner matching Linux 3.4.x,
- successful mount of `/system`, `/vendor`, and `/data`,
- SELinux status line (`SELinux: permissive` or `enforcing`).

## Functional spot checks (not executed)

| Area | Check | Expected result |
| ---- | ----- | --------------- |
| Wi-Fi | Settings → Wi-Fi → join a network | Connection and internet access |
| Bluetooth | Pair a peripheral | Successful pairing |
| Display | Default resolution and rotation | 800x1280 panel, auto-rotation |
| Touch | Edge and center touch input | Responsive input without dead zones |
| IR blaster | IR tester app emitting a known code | Emission verified against a receiver |
| Audio | Media playback and call-less output | Audible output through speakers |
| Camera | Photo and video capture | Working front and rear cameras |
| Storage | `adb shell df -h /data` | `/data` mounted with expected capacity |

## Regression checks after changes

- `adb shell getprop ro.build.fingerprint` should report a `aosp_milletwifi` build.
- `adb shell getenforce` should report `Enforcing` unless permissive mode was intentionally set.
- `adb shell dumpsys package android.hardware.consumerir` confirms the IR permission feature is declared.

---

<a id="arabic"></a>

<div dir="rtl" lang="ar">

## العربية

تغطي قائمة التحقق هذه الخطوات التي تعذّر تنفيذها أثناء كتابة الوثائق لعدم توصيل أي جهاز فعلي. كل أمر أدناه **غير منفَّذ**؛ شغّله فقط على جهاز مستعد لمسح بياناته.

## المتطلبات المسبقة

- مُحمِّل إقلاع مفتوح (unlocked) على جهاز `milletwifi` المستهدف (فتح المُحمِّل يمحو بيانات المستخدم).
- مجموعة صور قابلة للإقلاع مبنية من شجرة Pixel Experience Plus متزامَنة مع استخراج ملفات المورد.
- أداتا `adb` و`fastboot` من حزمة Android SDK platform-tools.

## الفلاش (غير منفَّذ)

```bash
fastboot flash boot boot.img
fastboot flash system system.img
fastboot flash vendor vendor.img
fastboot -w reboot        # يمسح بيانات المستخدم؛ مطلوب عند أول فلاش
```

النتيجة المتوقعة: يقلع الجهاز إلى معالج إعداد Pixel Experience Plus. قد يرفض AVB الصور غير الموقعة؛ ونمط الفشل المتوقع هو حلقة إعادة إقلاع أو خطأ تحقق في شاشة المُحمِّل.

## وحدة التحكم التسلسلية (غير منفَّذة)

إذا وُصِلت محوّل UART بنقاط الخدمة في الجهاز اللوحي، فإن سطر أوامر النواة في شجرة الأجهزة (`chosen`/`bootargs` في ملفات DTS بمستودع النواة) يحدد جهاز وحدة التحكم. التقط سجل الإقلاع من لحظة التشغيل حتى بدء `init` وتحقق من:

- لافتة إصدار النواة تطابق Linux 3.4.x،
- نجاح تركيب `/system` و`/vendor` و`/data`،
- سطر حالة SELinux (`SELinux: permissive` أو `enforcing`).

## فحوصات وظيفية سريعة (غير منفَّذة)

| المجال | الفحص | النتيجة المتوقعة |
| ------ | ----- | ---------------- |
| Wi-Fi | الإعدادات ← Wi-Fi ← الاتصال بشبكة | اتصال ووصول إلى الإنترنت |
| Bluetooth | إقران جهاز ملحق | إقران ناجح |
| الشاشة | الدقة الافتراضية وتدوير الشاشة | لوحة 800x1280 وتدوير تلقائي |
| اللمس | إدخال اللمس في الأطراف والمركز | استجابة دون مناطق ميتة |
| ناقل IR | تطبيق اختبار IR يبث رمزًا معروفًا | انبعاث مؤكد بمستقبل |
| الصوت | تشغيل وسائط وإخراج دون مكالمات | صوت مسموع عبر مكبرات الصوت |
| الكاميرا | التقاط صور وفيديو | عمل الكاميرا الأمامية والخلفية |
| التخزين | `adb shell df -h /data` | تركيب `/data` بالسعة المتوقعة |

## فحوصات انحدار بعد التغييرات

- يجب أن يُظهر `adb shell getprop ro.build.fingerprint` بناءً باسم `aosp_milletwifi`.
- يجب أن يُظهر `adb shell getenforce` القيمة `Enforcing` ما لم يُفعَّل الوضع المتساهل عمدًا.
- يؤكد `adb shell dumpsys package android.hardware.consumerir` أن صلاحية IR مُعلنة.

</div>
