<!-- SPDX-License-Identifier: Apache-2.0 -->

# android_device_samsung_milletwifi

<a id="english"></a>
## English

Device tree for the Samsung Galaxy Tab 4 8.0 Wi-Fi (milletwifi) running LineageOS 18.1.

[العربية](#arabic)

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](LICENSE)

## Overview

This repository is the LineageOS 18.1 (Android 11) device tree for the Samsung Galaxy Tab 4 8.0 Wi-Fi, internally named `milletwifi` (model SM-T330, Qualcomm Snapdragon 400 / MSM8226). It provides the BoardConfig, product makefiles, device overlays, SELinux policy additions, and the IR blaster HIDL manifest required to build a `lineage_milletwifi` target inside a synced LineageOS source tree.

The tree is intentionally narrow: it supports only the Wi-Fi-only tablet variant. Telephony and SMS features are disabled in the device overlays, and all proprietary blobs are expected to come from the companion `android_device_samsung_milletwifi-common` and `android_vendor_samsung_milletwifi` repositories rather than this repository.

## Status and verification scope

- Verified in this repository: file contents, script syntax (`bash -n`), and the failure mode of the helper scripts when run outside a LineageOS source tree (`./setup-makefiles.sh` exits 1 with "Unable to find helper script").
- Not verified: a full image build (requires a complete LineageOS 18.1 source tree plus extracted vendor blobs) and any on-device boot or functionality test. No hardware was attached or modified during documentation.

## Features

- Wi-Fi-only tablet product configuration (`config_sms_capable` and `config_voice_capable` set to `false`).
- IR blaster support through the `android.hardware.ir@1.0` HIDL service, with matching SELinux policy.
- SystemUI quick-settings tile configuration for the tablet form factor.
- Delegation of blob extraction and common board configuration to `milletwifi-common` and the vendor repository.

See [docs/01-architecture.md](docs/01-architecture.md) for the build-time role of each file.

## Architecture

```
+------------------+     +---------------------+     +----------------------+
|  Bootloader      | --> |  boot / vendor_boot | --> |  Kernel (zImage-dtb) |
|  (device stock)  |     |  + dtbo (if used)   |     |  lineage_milletwifi  |
+------------------+     +---------------------+     +----------+-----------+
                                                                |
                          +-------------------------------------+-------------------------------------+
                          |                                     |                                     |
                  +-------v--------+                    +-------v--------+                    +-------v--------+
                  |  DTB per SKU   |                    | Android        |                    | Vendor blobs   |
                  |  (kernel repo) |                    | userspace      |                    | + sepolicy     |
                  +----------------+                    | (this repo +   |                    | + IR HAL       |
                                                        |  common tree)  |                    +----------------+
                                                        +----------------+
```

This repository sits in the device-tree layer of the build: it describes the product (`lineage_milletwifi`) and contributes makefiles, overlays, SELinux rules, and the HIDL manifest. The kernel and its device-tree blobs live in `android_kernel_samsung_milletwifi`; proprietary binaries live in the vendor repositories produced by `extract-files.sh`.

## Devices

| Device (codename / model)      | SoC                  | Architecture | DTS file (kernel repo)                                  | defconfig (kernel repo)                    | UART / console            | Storage      | Build verified | Runtime verified | Hardware status        |
| ------------------------------ | -------------------- | ------------ | ------------------------------------------------------- | ------------------------------------------ | ------------------------- | ------------ | -------------- | ---------------- | ---------------------- |
| milletwifi / SM-T330 (Tab 4 8.0 Wi-Fi) | Qualcomm Snapdragon 400 (MSM8226) | ARM          | `arch/arm/boot/dts/msm8226/msm8226-sec-milletwifieur-r00.dts` (SKU variants r00–r05) | `arch/arm/configs/lineage_milletwifi_defconfig` | Not documented in this repository | eMMC (per device spec; not re-verified) | No — full tree not available | No — no emulator target | Not tested on hardware |

## Getting started

Prerequisites: a synced LineageOS 18.1 source tree, this repository at `device/samsung/milletwifi`, the companion tree at `device/samsung/milletwifi-common`, and the vendor repositories at `vendor/samsung/milletwifi*` produced by blob extraction.

The repository provides two scripts that are meant to run from inside the source tree:

```bash
# From device/samsung/milletwifi inside the LineageOS tree:
./extract-files.sh            # pulls blobs from a connected device via adb, or pass an expanded ROM path
./setup-makefiles.sh          # regenerates vendor makefiles without extracting blobs
```

Both scripts require `tools/extract-utils/extract_utils.sh` from the LineageOS tree; run outside the tree they exit with status 1 and the message `Unable to find helper script`. The full image build itself was not executed in this repository; the standard Android build flow is described in the [Android source build documentation](https://source.android.com/docs/setup/build/building).

## Repository layout

```
android_device_samsung_milletwifi/
├── AndroidProducts.mk        # lunch target choices (lineage_milletwifi-user/-userdebug/-eng)
├── BoardConfig.mk            # kernel config names, SELinux include, OTA assert devices
├── device.mk                 # product packages, overlays, permissions, vendor inherit
├── lineage_milletwifi.mk     # lineage product definition (PRODUCT_NAME/DEVICE)
├── full_milletwifi.mk        # full product definition (PRODUCT_MODEL SM-T330)
├── manifest.xml              # HIDL manifest: android.hardware.ir 1.0
├── device-proprietary-files.txt  # blob list for this tree ("# No Blobs")
├── extract-files.sh          # blob extraction entry point (chains to milletwifi-common)
├── setup-makefiles.sh        # vendor makefile generation entry point
├── sepolicy/                 # SELinux policy additions for the IR service
├── overlay/                  # resource overlays (SMS/voice capability, SystemUI tiles)
├── docs/                     # project documentation
└── scripts/                  # repository tooling (check-docs.sh)
```

## Customizing the device configuration

To change board-level settings, edit `BoardConfig.mk` (kernel defconfig names, OTA assert list, SELinux includes) and the product makefiles (`lineage_milletwifi.mk`, `full_milletwifi.mk`, `device.mk`). Resource-level changes belong in `overlay/`; SELinux changes belong in `sepolicy/`. See [docs/06-device-tree-and-config-reference.md](docs/06-device-tree-and-config-reference.md) for a field-by-field reference.

## Known limitations

- No proprietary blobs are stored in this repository; a build requires the vendor repositories generated by `extract-files.sh`.
- The device was not boot-tested on hardware and has no emulator target; camera, audio, GPU, and radio functionality is unverified in this tree.
- The Android security patch level delivered by this tree was not verified.
- Telephony is intentionally disabled; this is a Wi-Fi-only configuration.

## Safety and disclaimer

Unlocking the bootloader, flashing images, or running `extract-files.sh` against a real device can wipe user data, trip AVB (Android Verified Boot) verification, and permanently damage the device (hard brick). The commands that touch physical hardware were not executed during documentation. Proceed only with verified factory images and at your own risk; no warranty is provided.

## Documentation index

| Document | Description |
| -------- | ----------- |
| [docs/01-architecture.md](docs/01-architecture.md) | Role of each repository component in the LineageOS build |
| [docs/03-building.md](docs/03-building.md) | Source-tree placement, blob extraction, and build entry points |
| [docs/06-device-tree-and-config-reference.md](docs/06-device-tree-and-config-reference.md) | Reference for BoardConfig, product makefiles, overlays, sepolicy, and manifest |
| [docs/09-hardware-bring-up.md](docs/09-hardware-bring-up.md) | Unexecuted checklist for verifying the device on real hardware |
| [CONTRIBUTING.md](CONTRIBUTING.md) | How to contribute changes and submit patches |
| [SECURITY.md](SECURITY.md) | How to report security issues |
| [NOTICE](NOTICE) | Copyright and attribution notices |

## Contributing and security reporting

Contributions are submitted as pull requests to the GitHub repository (`github.com/mohammed-abdelghani/android_device_samsung_milletwifi`). See [CONTRIBUTING.md](CONTRIBUTING.md) for the change guidelines and [SECURITY.md](SECURITY.md) for the vulnerability reporting process.

## License

The code in this repository is licensed under the Apache License 2.0; see [LICENSE](LICENSE). Proprietary blobs are not part of this repository and are governed by their own terms in the vendor repositories. Kernel components built from `android_kernel_samsung_milletwifi` carry GPL-2.0 licensing obligations when distributed; this documentation makes no legal claims and has not been reviewed by counsel.

## Credits

LineageOS project and the CyanogenMod/AOSP heritage noted in file headers; Samsung for the device hardware.

---

<a id="arabic"></a>

<div dir="rtl" lang="ar">

## العربية

شجرة أجهزة (Device Tree) لـ Samsung Galaxy Tab 4 8.0 Wi-Fi (‏`milletwifi`‏) تعمل بنظام LineageOS 18.1.

[English](#english)

## نظرة عامة

هذا المستودع هو شجرة أجهزة LineageOS 18.1 (أندرويد 11) للجهاز Samsung Galaxy Tab 4 8.0 Wi-Fi، واسمه الداخلي `milletwifi` (الطراز SM-T330، بمعالج Qualcomm Snapdragon 400 / MSM8226). ويوفّر ملف BoardConfig وملفات makefiles الخاصة بالمنتج وطبقات التراكب (overlays) وسياسة SELinux وملف HIDL الخاص بناقل الأشعة تحت الحمراء (IR blaster)، وكلها مطلوبة لبناء هدف `lineage_milletwifi` داخل شجرة مصدر LineageOS متزامَنة (synced).

الشجرة مخصصة عمدًا للنسخة Wi-Fi فقط من الجهاز اللوحي: ميزات الهاتف والرسائل القصيرة (SMS) معطّلة في طبقات التراكب، ومن المتوقّع أن تأتي جميع الملفات الثنائية المملوكة (proprietary blobs) من المستودعين المرافقين `android_device_samsung_milletwifi-common` و`android_vendor_samsung_milletwifi` وليس من هذا المستودع.

## حالة المشروع ونطاق التحقق

- تم التحقق في هذا المستودع: محتويات الملفات، وسلامة بناء السكربتات (`bash -n`)، وسلوك فشل السكربتات المساعدة عند تشغيلها خارج شجرة مصدر LineageOS (يخرج `./setup-makefiles.sh` بالرمز 1 مع الرسالة "Unable to find helper script").
- لم يتم التحقق من: بناء صورة كاملة (يتطلب شجرة مصدر LineageOS 18.1 كاملة بالإضافة إلى ملفات المورد المستخرجة)، وأي اختبار إقلاع أو تشغيل على جهاز فعلي. لم يُوصَل أي عتاد ولم يُعدَّل أثناء كتابة الوثائق.

## المزايا

- تهيئة منتج لوحي Wi-Fi فقط (`config_sms_capable` و`config_voice_capable` مضبوطان على `false`).
- دعم ناقل الأشعة تحت الحمراء عبر خدمة `android.hardware.ir@1.0` بنمط HIDL، مع سياسة SELinux مطابقة.
- تهيئة بلاطات الإعدادات السريعة (quick settings) في SystemUI بما يناسب شكل الجهاز اللوحي.
- تفويض استخراج الملفات الثنائية وتهيئة اللوحة المشتركة إلى `milletwifi-common` ومستودع المورد.

راجع [docs/01-architecture.md](docs/01-architecture.md) لدور كل ملف في وقت البناء.

## المعمارية

```
+------------------+     +---------------------+     +----------------------+
|  Bootloader      | --> |  boot / vendor_boot | --> |  Kernel (zImage-dtb) |
|  (device stock)  |     |  + dtbo (if used)   |     |  lineage_milletwifi  |
+------------------+     +---------------------+     +----------+-----------+
                                                                |
                          +-------------------------------------+-------------------------------------+
                          |                                     |                                     |
                  +-------v--------+                    +-------v--------+                    +-------v--------+
                  |  DTB per SKU   |                    | Android        |                    | Vendor blobs   |
                  |  (kernel repo) |                    | userspace      |                    | + sepolicy     |
                  +----------------+                    | (this repo +   |                    | + IR HAL       |
                                                        |  common tree)  |                    +----------------+
                                                        +----------------+
```

يقع هذا المستودع في طبقة شجرة الأجهزة من عملية البناء: فهو يصف المنتج (`lineage_milletwifi`) ويساهم بملفات makefiles وطبقات التراكب وقواعد SELinux وملف HIDL. أما النواة وملفات شجرة الأجهزة الثنائية (DTB) فتقع في `android_kernel_samsung_milletwifi`، والثنائيات المملوكة في مستودعات المورد الناتجة عن `extract-files.sh`.

## الأجهزة

| الجهاز (الاسم الرمزي / الطراز) | المعالج | المعمارية | ملف DTS (مستودع النواة) | defconfig (مستودع النواة) | UART / وحدة التحكم | التخزين | التحقق من البناء | التحقق من التشغيل | حالة العتاد الفعلي |
| ------------------------------ | ------ | --------- | ---------------------- | ------------------------ | ------------------ | ------- | ---------------- | ----------------- | ----------------- |
| milletwifi / SM-T330 (‏Tab 4 8.0 Wi-Fi) | Qualcomm Snapdragon 400 (MSM8226) | ARM | `arch/arm/boot/dts/msm8226/msm8226-sec-milletwifieur-r00.dts` (‏متغيرات SKU‏ من r00 إلى r05) | `arch/arm/configs/lineage_milletwifi_defconfig` | غير موثّق في هذا المستودع | eMMC (‏وفق مواصفات الجهاز؛ لم يُعَد التحقق) | لا — الشجرة الكاملة غير متوفرة | لا — لا يوجد هدف محاكاة | لم يُختبر على عتاد فعلي |

## البدء السريع

المتطلبات: شجرة مصدر LineageOS 18.1 متزامَنة، هذا المستودع في المسار `device/samsung/milletwifi`، والشجرة المشتركة في `device/samsung/milletwifi-common`، ومستودعات المورد في `vendor/samsung/milletwifi*` الناتجة عن استخراج الملفات الثنائية.

يوفّر المستودع سكربتين يُفترض تشغيلهما من داخل شجرة المصدر:

```bash
# من داخل device/samsung/milletwifi في شجرة LineageOS:
./extract-files.sh            # يسحب الملفات الثنائية من جهاز متصل عبر adb، أو مرّر مسار ROM مفكوك الضغط
./setup-makefiles.sh          # يعيد توليد ملفات makefiles الخاصة بالمورد دون استخراج
```

كلا السكربتين يتطلبان `tools/extract-utils/extract_utils.sh` من شجرة LineageOS؛ وعند تشغيلهما خارج الشجرة يخرجان بالرمز 1 والرسالة `Unable to find helper script`. لم يُنفَّذ بناء الصورة الكاملة في هذا المستودع؛ وتوجد وصفة بناء أندرويد القياسية في [وثائق بناء مصدر أندرويد](https://source.android.com/docs/setup/build/building).

## هيكل المستودع

```
android_device_samsung_milletwifi/
├── AndroidProducts.mk        # خيارات هدف lunch (‏lineage_milletwifi-user/-userdebug/-eng)
├── BoardConfig.mk            # أسماء defconfig للنواة، تضمين SELinux، أجهزة OTA
├── device.mk                 # حزم المنتج، التراكبات، الأذونات، وراثة المورد
├── lineage_milletwifi.mk     # تعريف منتج lineage (‏PRODUCT_NAME/DEVICE)
├── full_milletwifi.mk        # تعريف المنتج الكامل (‏PRODUCT_MODEL SM-T330)
├── manifest.xml              # بيان HIDL: ‏android.hardware.ir 1.0
├── device-proprietary-files.txt  # قائمة blobs لهذا الشجرة ("# No Blobs")
├── extract-files.sh          # نقطة استخراج الملفات الثنائية (تتصل بـ milletwifi-common)
├── setup-makefiles.sh        # نقطة توليد ملفات makefiles للمورد
├── sepolicy/                 # إضافات سياسة SELinux لخدمة IR
├── overlay/                  # تراكبات الموارد (‏قدرة SMS/voice، بلاطات SystemUI)
├── docs/                     # وثائق المشروع
└── scripts/                  # أدوات المستودع (‏check-docs.sh)
```

## تخصيص تهيئة الجهاز

لتغيير إعدادات اللوحة، عدّل `BoardConfig.mk` (أسماء defconfig للنواة، قائمة أجهزة OTA، تضمينات SELinux) وملفات تعريف المنتج (`lineage_milletwifi.mk`، `full_milletwifi.mk`، `device.mk`). وتخصيصات الموارد تكون في `overlay/`، وتغييرات SELinux في `sepolicy/`. راجع [docs/06-device-tree-and-config-reference.md](docs/06-device-tree-and-config-reference.md) لمرجع تفصيلي لكل حقل.

## القيود المعروفة

- لا تحتوي هذه الشجرة على ملفات ثنائية مملوكة؛ فالبناء يتطلب مستودعات المورد المولّدة عبر `extract-files.sh`.
- لم يُختبر الجهاز على عتاد فعلي وليس له هدف محاكاة؛ وظائف الكاميرا والصوت ومعالج الرسوم والشبكة غير متحققة في هذه الشجرة.
- مستوى تصحيح أمان أندرويد (security patch level) الذي توفّره هذه الشجرة لم يتم التحقق منه.
- الاتصال الهاتفي معطّل عمدًا؛ فهذه تهيئة Wi-Fi فقط.

## السلامة وإخلاء المسؤولية

فتح مُحمِّل الإقلاع (bootloader unlock) وفلاش الصور وتشغيل `extract-files.sh` على جهاز فعلي قد يمحو بيانات المستخدم، ويتجاوز تحقق AVB (Android Verified Boot)، ويتلف الجهاز بشكل دائم (تعطّل كلي). لم تُنفَّذ الأوامر التي تمس عتادًا فعليًا أثناء كتابة الوثائق. تابع فقط مع صور مصنع موثّقة وعلى مسؤوليتك الخاصة؛ ولا يوجد أي ضمان.

## فهرس الوثائق

| الوثيقة | الوصف |
| ------- | ----- |
| [docs/01-architecture.md](docs/01-architecture.md) | دور كل مكوّن في المستودع أثناء بناء LineageOS |
| [docs/03-building.md](docs/03-building.md) | مواضع شجرة المصدر، واستخراج الملفات الثنائية، ونقاط البناء |
| [docs/06-device-tree-and-config-reference.md](docs/06-device-tree-and-config-reference.md) | مرجع BoardConfig وملفات تعريف المنتج والتراكبات وsepolicy والـ manifest |
| [docs/09-hardware-bring-up.md](docs/09-hardware-bring-up.md) | قائمة تحقق غير منفَّذة للتحقق من الجهاز على عتاد حقيقي |
| [CONTRIBUTING.md](CONTRIBUTING.md) | كيفية المساهمة وإرسال التصحيحات |
| [SECURITY.md](SECURITY.md) | كيفية الإبلاغ عن الثغرات الأمنية |
| [NOTICE](NOTICE) | إشعارات حقوق النشر والإسناد |

## المساهمة والإبلاغ الأمني

تُقدَّم المساهمات كطلبات سحب (pull requests) إلى مستودع GitHub (`github.com/mohammed-abdelghani/android_device_samsung_milletwifi`). راجع [CONTRIBUTING.md](CONTRIBUTING.md) لإرشادات التغيير و[SECURITY.md](SECURITY.md) لعملية الإبلاغ عن الثغرات.

## الترخيص

الشيفرة في هذا المستودع مرخّصة بموجب رخصة Apache 2.0؛ راجع [LICENSE](LICENSE). الملفات الثنائية المملوكة ليست جزءًا من هذا المستودع وتخضع لشروطها الخاصة في مستودعات المورد. ومكوّنات النواة المبنية من `android_kernel_samsung_milletwifi` تحمل التزامات ترخيص GPL-2.0 عند التوزيع؛ ولا تقدّم هذه الوثائق أي ادعاءات قانونية ولم تُراجَع من مستشار قانوني.

## الاعتمادات

مشروع LineageOS ونسب CyanogenMod/AOSP المدوّن في رؤوس الملفات؛ وSamsung لعتاد الجهاز.

</div>
