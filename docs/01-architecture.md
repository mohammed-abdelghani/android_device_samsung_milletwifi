<!-- SPDX-License-Identifier: Apache-2.0 -->

# Architecture — android_device_samsung_milletwifi

<a id="english"></a>
## English

## Purpose

This document describes how the files in this repository participate in a Evolution X build for `milletwifi`. It covers only what is present in this repository; kernel and vendor-repository internals are documented in their own repositories.

## Repository components

| Path | Role |
| ---- | ---- |
| `AndroidProducts.mk` | Registers the lunch choices `evolution_milletwifi-user`, `-userdebug`, and `-eng` through `COMMON_LUNCH_CHOICES`. |
| `BoardConfig.mk` | Board-level configuration: includes `device/samsung/milletwifi-common/BoardConfigCommon.mk`, sets `TARGET_OTA_ASSERT_DEVICE`, selects kernel defconfigs, includes the local sepolicy, and inherits `vendor/samsung/milletwifi/BoardConfigVendor.mk`. |
| `device.mk` | Product contents: adds the IR HAL package and permission file, the device overlay, the Soong namespace, and inherits `vendor/samsung/milletwifi/milletwifi-vendor.mk` plus `device/samsung/milletwifi-common/millet.mk`. |
| `evolution_milletwifi.mk` | Evolution X product definition: inherits `common_full_tablet_wifionly.mk`, sets `PRODUCT_DEVICE := milletwifi`, `PRODUCT_NAME := evolution_milletwifi`, and `PRODUCT_GMS_CLIENTID_BASE := android-samsung`. |
| `full_milletwifi.mk` | Full product definition: inherits `full_base.mk` and `device.mk`, sets `PRODUCT_NAME := full_milletwifi`, `PRODUCT_MODEL := SM-T330`. |
| `manifest.xml` | HIDL manifest declaring `android.hardware.ir@1.0` version 1.0, interface `IConsumerIr`, instance `default`, transport `hwbinder`. Referenced from `BoardConfig.mk` via `DEVICE_MANIFEST_FILE`. |
| `device-proprietary-files.txt` | Blob list consumed by `extract-files.sh`; this tree contains the comment `# No Blobs`. |
| `extract-files.sh` | Extraction entry point: sources `tools/extract-utils/extract_utils.sh`, accepts an optional expanded-ROM path or defaults to `adb`, runs `extract` for this tree's blob lists, then chains to `vendor/samsung/milletwifi-common/extract-files.sh` and finally `setup-makefiles.sh`. |
| `setup-makefiles.sh` | Makefile-generation entry point: same helper and chaining, calls `write_makefiles` for each `device-proprietary-files*.txt`. |
| `sepolicy/` | `sepolicy.mk` adds `device/samsung/milletwifi/sepolicy/common` to `BOARD_SEPOLICY_DIRS`; `file_contexts` labels the IR service executable; `hal_ir_default.te` permits writes to `sysfs_sec_ir`. |
| `overlay/` | Resource overlays: disables SMS and voice-call capability flags and customizes SystemUI quick-settings tiles. |
| `docs/`, `scripts/` | Project documentation and the `check-docs.sh` consistency checker. |

## Build flow

1. The build system selects the product through `AndroidProducts.mk` (`evolution_milletwifi`).
2. `evolution_milletwifi.mk` pulls in the tablet Wi-Fi-only common configuration and `full_milletwifi.mk`.
3. `BoardConfig.mk` supplies kernel defconfig names (`evolution_milletwifi_defconfig`, `evolution_milletwifi_recovery_defconfig`), SELinux policy paths, the HIDL manifest, and vendor board configuration produced earlier by `setup-makefiles.sh`.
4. `device.mk` assembles packages, overlays, permissions, and inherits the vendor makefiles that list the proprietary blobs.
5. The kernel itself is built from `android_kernel_samsung_milletwifi` through `AndroidKernel.mk`, which also appends the per-SKU DTBs to `zImage`.

## Boundaries

- This repository contains no kernel source, no DTS files, and no binary blobs.
- Common board configuration shared with other millet-family devices lives in `android_device_samsung_milletwifi-common`.
- Proprietary binaries and their makefiles are generated into `vendor/samsung/milletwifi*` and are not committed here.

---

<a id="arabic"></a>

<div dir="rtl" lang="ar">

## العربية

## الغرض

تصف هذه الوثيقة كيفية مشاركة ملفات هذا المستودع في بناء Evolution X للجهاز `milletwifi`. وهي تغطي فقط ما هو موجود في هذا المستودع؛ ف النواة ومستودع المورد موثّقة في مستودعيهما الخاصين.

## مكوّنات المستودع

| المسار | الدور |
| ------ | ----- |
| `AndroidProducts.mk` | يسجّل خيارات lunch وهي `evolution_milletwifi-user` و`-userdebug` و`-eng` عبر `COMMON_LUNCH_CHOICES`. |
| `BoardConfig.mk` | تهيئة على مستوى اللوحة: يتضمّن `device/samsung/milletwifi-common/BoardConfigCommon.mk`، ويضبط `TARGET_OTA_ASSERT_DEVICE`، ويختار defconfig النواة، ويتضمّن sepolicy المحلي، ويرث `vendor/samsung/milletwifi/BoardConfigVendor.mk`. |
| `device.mk` | محتويات المنتج: يضيف حزمة IR HAL وملف الإذن، وتراكب الجهاز، ونطاق Soong، ويرث `vendor/samsung/milletwifi/milletwifi-vendor.mk` و`device/samsung/milletwifi-common/millet.mk`. |
| `evolution_milletwifi.mk` | تعريف منتج Evolution X: يرث `common_full_tablet_wifionly.mk`، ويضبط `PRODUCT_DEVICE := milletwifi` و`PRODUCT_NAME := evolution_milletwifi` و`PRODUCT_GMS_CLIENTID_BASE := android-samsung`. |
| `full_milletwifi.mk` | تعريف المنتج الكامل: يرث `full_base.mk` و`device.mk`، ويضبط `PRODUCT_NAME := full_milletwifi` و`PRODUCT_MODEL := SM-T330`. |
| `manifest.xml` | بيان HIDL يصرّح عن `android.hardware.ir@1.0` بالإصدار 1.0 والواجهة `IConsumerIr` والنسخة `default` وناقل `hwbinder`. يُشار إليه من `BoardConfig.mk` عبر `DEVICE_MANIFEST_FILE`. |
| `device-proprietary-files.txt` | قائمة blobs يستهلكها `extract-files.sh`؛ وتحتوي هذه الشجرة على التعليق `# No Blobs` فقط. |
| `extract-files.sh` | نقطة الاستخراج: تستدعي `tools/extract-utils/extract_utils.sh`، وتقبل مسار ROM مفكوكًا اختياريًا أو تعتمد `adb`، وتشغّل `extract` لقوائم blobs هذه الشجرة، ثم تتصل بـ `vendor/samsung/milletwifi-common/extract-files.sh` وأخيرًا `setup-makefiles.sh`. |
| `setup-makefiles.sh` | نقطة توليد ملفات makefiles: نفس الأداة المساعدة ونفس التسلسل، ويستدعي `write_makefiles` لكل ملف `device-proprietary-files*.txt`. |
| `sepolicy/` | يضيف `sepolicy.mk` المسار `device/samsung/milletwifi/sepolicy/common` إلى `BOARD_SEPOLICY_DIRS`؛ ويضع `file_contexts` تسمية لملف تنفيذ خدمة IR؛ ويسمح `hal_ir_default.te` بالكتابة على `sysfs_sec_ir`. |
| `overlay/` | تراكبات الموارد: تعطّل قدرتي SMS والمكالمات الصوتية وتخصّص بلاطات الإعدادات السريعة في SystemUI. |
| `docs/`, `scripts/` | وثائق المشروع وفاحص الاتساق `check-docs.sh`. |

## تدفق البناء

1. يختار نظام البناء المنتج عبر `AndroidProducts.mk` (`evolution_milletwifi`).
2. يسحب `evolution_milletwifi.mk` تهيئة اللوحي Wi-Fi-only المشتركة و`full_milletwifi.mk`.
3. يوفّر `BoardConfig.mk` أسماء defconfig للنواة (`evolution_milletwifi_defconfig` و`evolution_milletwifi_recovery_defconfig`)، ومسارات سياسة SELinux، وملف HIDL، وتهيئة بورد المورد المولّدة سابقًا عبر `setup-makefiles.sh`.
4. يجمع `device.mk` الحزم والتراكبات والأذونات ويرث ملفات makefiles الخاصة بالمورد التي تسرد الملفات الثنائية المملوكة.
5. تُبنى النواة نفسها من `android_kernel_samsung_milletwifi` عبر `AndroidKernel.mk` الذي يلحق أيضًا ملفات DTB لكل SKU إلى `zImage`.

## الحدود

- لا يحتوي هذا المستودع على شيفرة نواة ولا ملفات DTS ولا ملفات ثنائية.
- التهيئة المشتركة للوحة بين أجهزة عائلة millet توجد في `android_device_samsung_milletwifi-common`.
- الثنائيات المملوكة وملفات makefiles الخاصة بها تُولَّد في `vendor/samsung/milletwifi*` ولا تُودَع هنا.

</div>
