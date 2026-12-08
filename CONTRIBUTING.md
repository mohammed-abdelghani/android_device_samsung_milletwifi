<!-- SPDX-License-Identifier: Apache-2.0 -->

# Contributing — android_device_samsung_milletwifi

<a id="english"></a>
## English

## How to contribute

This repository is hosted on GitHub. Submit changes as pull requests against the `lineage-18.1` branch (or `main` if that is the integration branch for your work).

## Change guidelines

- Keep the tree Wi-Fi-only: do not re-enable telephony features removed by the overlays without a corresponding device reason.
- Board-level settings belong in `BoardConfig.mk`; product contents in `device.mk` and the `lineage_milletwifi.mk`/`full_milletwifi.mk` pair; resources in `overlay/`; SELinux rules in `sepolicy/`.
- Do not commit generated vendor files or proprietary blobs; they are produced by `extract-files.sh`/`setup-makefiles.sh` under `vendor/`.
- Match the existing file-header license convention (Apache-2.0) on new files.
- Run `scripts/check-docs.sh` before submitting documentation changes.

## Commit style

Follow the existing history style: short imperative subjects such as `device: set PRODUCT_MODEL to SM-T330`.

---

<a id="arabic"></a>

<div dir="rtl" lang="ar">

## العربية

## كيفية المساهمة

هذا المستودع مستضاف على GitHub. قدّم التغييرات كطلبات سحب (pull requests) على فرع `lineage-18.1` (أو `main` إن كان هو فرع الدمج في عملك).

## إرشادات التغيير

- حافظ على كون الشجرة Wi-Fi فقط: لا تُعد تفعيل ميزات الهاتف التي أزالتها طبقات التراكب دون سبب جهاز واضح.
- إعدادات اللوحة تكون في `BoardConfig.mk`؛ ومحتويات المنتج في `device.mk` وملفي `lineage_milletwifi.mk`/`full_milletwifi.mk`؛ والموارد في `overlay/`؛ وقواعد SELinux في `sepolicy/`.
- لا تُودِع ملفات المورد المولّدة أو الملفات الثنائية المملوكة؛ فهي تُنتَج عبر `extract-files.sh`/`setup-makefiles.sh` تحت `vendor/`.
- اتبع اصطلاح رؤوس التراخيص القائم (Apache-2.0) في الملفات الجديدة.
- شغّل `scripts/check-docs.sh` قبل إرسال تغييرات الوثائق.

## أسلوب الالتزامات (commits)

اتبع نمط السجل الحالي: عناوين أمرية قصيرة مثل `device: set PRODUCT_MODEL to SM-T330`.

</div>
