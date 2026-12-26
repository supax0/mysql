<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# ماي إس كيو إل

**عميل قواعد بيانات MySQL وMariaDB**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

**العربية** · [English](docs/en/README.md)

</div>

<div dir="rtl">

عميل يتكلم بروتوكول MySQL مباشرة، مكتوب كله بالسلطان، فلا يحتاج إلى مكتبة أخرى على الجهاز. ولكل اسم في واجهته اسم عربي وآخر إنجليزي.

## الميزات

- الاتصال بـ TCP ومقابس يونكس، وفوق TLS 1.3 مع التحقق من شهادة الخادم واسمه
- الدخول بالإضافات `caching_sha2_password` و`mysql_native_password` و`sha256_password` و`client_ed25519` و`parsec` و`mysql_clear_password`
- الجمل النصية، والجمل المحضرة بقيم مفصولة عنها، مع ذاكرة للجمل المتكررة
- قراءة النتيجة كلها، أو صفا بعد صف حين تكون كبيرة
- المعاملات بمستويات العزل، ومجمع اتصالات تتقاسمه الخيوط
- الإجراءات المخزنة، وتعدد النتائج، وتحميل الملفات المحلية المسموح بها
- ضغط ما يتبادل بـ zlib، ومهلة للاتصال وأخرى للقراءة والكتابة

## التثبيت

باستعمال [سوباكس](https://github.com/sultan-language/supax)، من دليل المشروع:

<div dir="ltr">

```sh
supax add mysql
```

</div>

## الوحدات

| الوحدة | الاسم الإنجليزي | المحتوى |
|---|---|---|
| `ماي_إس_كيو_إل.اتصال` | `mysql.connection` | فتح الاتصال وإغلاقه، وإرسال الجمل |
| `ماي_إس_كيو_إل.خيارات` | `mysql.option` | خيارات الاتصال، من البرنامج أو من رابط |
| `ماي_إس_كيو_إل.نتائج` | `mysql.result` | الصفوف وما يخبر به الخادم عن الجملة |
| `ماي_إس_كيو_إل.عمود` | `mysql.column` | أسماء الأعمدة وأنواعها وصفاتها |
| `ماي_إس_كيو_إل.قيمة` | `mysql.value` | القيم المرسلة والمقروءة، ومنها التاريخ والوقت |
| `ماي_إس_كيو_إل.جمل_محضرة` | `mysql.statement` | الجمل المحضرة |
| `ماي_إس_كيو_إل.معاملات` | `mysql.transaction` | المعاملات ومستويات العزل |
| `ماي_إس_كيو_إل.مجمع` | `mysql.pool` | مجمع الاتصالات |
| `ماي_إس_كيو_إل.أخطاء` | `mysql.error` | أخطاء الاتصال وأخطاء الخادم |
| `ماي_إس_كيو_إل.استيثاق` | `mysql.authentication` | إضافات الدخول |
| `ماي_إس_كيو_إل.آر_إس_إيه_أو_إيه_إي_بي` | `mysql.rsa_oaep` | تعمية كلمة المرور بمفتاح الخادم |
| `ماي_إس_كيو_إل.ناقل` | `mysql.transport` | المقابس واتصالات TLS |
| `ماي_إس_كيو_إل.حزم` | `mysql.packet` | حزم البروتوكول وضغطها |
| `ماي_إس_كيو_إل.ترميز` | `mysql.wire` | قراءة حقول الحزم وكتابتها |

## ملاحظات

- يستعمل TLS ابتداء إذا عرضه الخادم، بلا فحص لشهادته. والفحص يطلب من خيارات الحماية.
- الخادم الذي لا يدعم إلا TLS 1.2 أو ما قبله، مثل MySQL 5.7، يتصل به بعد إطفاء الحماية.
- النصوص المتبادلة بترميز UTF-8، ومجموعة المحارف `utf8mb4`.
- اختبر على MySQL 8.0 و9.7، وMariaDB 10.11 و11.8.

## الاعتماديات

تثبت تلقائيا: [bigint](https://github.com/supax0/bigint)، [checksum](https://github.com/supax0/checksum)، [compression](https://github.com/supax0/compression)، [crypto](https://github.com/supax0/crypto)، [data_encoding](https://github.com/supax0/data_encoding)، [tls](https://github.com/supax0/tls)، [uri](https://github.com/supax0/uri)

## الترخيص

[MIT](LICENSE)

</div>
