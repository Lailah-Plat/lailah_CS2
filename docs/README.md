# المستودع المرجعي الموحد لمنصة ليلة
**تاريخ إعداد المرشح:** 26 ديسمبر 2026 • **الأساس:** [4fe4f3f1c509](https://github.com/Lailah-Plat/lailah_CS2/commit/4fe4f3f1c50945d5fde8395eff76279651fc70ff)

هذا مدخل الوثائق الموحد للمسارات الأربعة المصرح بها (DOCS/ وdocs/ وDocumentation/ وsrc/docs/)؛ المسار النهائي الوحيد بينها هو docs/. القرارات في سجل القرارات، وضوابط التطوير في الحوكمة منفصلة؛ المواصفات والأدلة القديمة لا تنسخ كقرارات مستقلة. آخر قرار صريح للمالك يسود، وما بقي غير محسوم يرفع للمالك.

| المسار | المحتوى والسلطة |
|---|---|
| [00_INDEX](00_INDEX/) | [خريطة النقل والبصمات](00_INDEX/01_PATH_MIGRATION.csv)، [المنشأ](00_INDEX/02_SOURCE_REGISTER_AR.md)، [التوفيق والفجوات](00_INDEX/03_RECONCILIATION_AR.md)، [مراجع الجذر المحفوظة دون تغيير](00_INDEX/04_EXTERNAL_REFERENCES_UNCHANGED_AR.md) |
| [01_APPROVED_DECISIONS](01_APPROVED_DECISIONS/) | قرارات المنتج والمالية والتسويق والعمليات والهوية والقواعد السابقة المكملة، بمعرفات D فريدة |
| [02_DEVELOPMENT_MAINTENANCE_APPLICATION_RULES](02_DEVELOPMENT_MAINTENANCE_APPLICATION_RULES/) | ضوابط التطوير والصيانة والأمن والتسليم والتحقق والتطبيق G، وأدلة فنية منفصلة داخلها |
| [03_PLATFORM_REFERENCES](03_PLATFORM_REFERENCES/) | المواصفات المشتركة: هندسة وقاعدة وحجز وتسعير ومالية ومزود وتسويق وعمليات وأمن وويب وAPI |
| [04_MOBILE_ONLY](04_MOBILE_ONLY/) | [نطاق الجوال](04_MOBILE_ONLY/01_MOBILE_SCOPE_AR.md)، الأدلة والحزمة التاريخية لتطبيقي الجوال فقط؛ API والخادم والمالية والقاعدة مشتركة |
| [05_REFERENCE_PACKAGES](05_REFERENCE_PACKAGES/) | مرفقات أصلية عامة: ملفات المعمارية المالية وصيغ الإصدارات والمرفقات التاريخية |
| [06_HISTORICAL_AUDITS](06_HISTORICAL_AUDITS/) | وثائق مراحل وتدقيق سابقة؛ لا إعادة تطبيق أو إثبات اكتمال حالي |

## فهرس القرارات
- [01_PRODUCT_BOOKING_PRICING_AR.md](01_APPROVED_DECISIONS/01_PRODUCT_BOOKING_PRICING_AR.md)
- [02_FINANCE_SUBSCRIPTIONS_AR.md](01_APPROVED_DECISIONS/02_FINANCE_SUBSCRIPTIONS_AR.md)
- [03_MARKETING_GROWTH_AR.md](01_APPROVED_DECISIONS/03_MARKETING_GROWTH_AR.md)
- [04_OPERATIONS_SUPPORT_ARCHITECTURE_AR.md](01_APPROVED_DECISIONS/04_OPERATIONS_SUPPORT_ARCHITECTURE_AR.md)
- [05_IDENTITY_OWNER_API_AR.md](01_APPROVED_DECISIONS/05_IDENTITY_OWNER_API_AR.md)
- [06_ADDITIONAL_EXISTING_PLATFORM_RULES_AR.md](01_APPROVED_DECISIONS/06_ADDITIONAL_EXISTING_PLATFORM_RULES_AR.md)

## تدقيق النقل
- النطاق المصرح به حصريًا: 101 ملفًا في DOCS/ وdocs/ وDocumentation/ وsrc/docs/؛ تُنظم في docs/، وتُحفظ أصولها بروابط Git الثابتة. 65 وجهة مرجعية للمراجع الداخلة في النطاق، بالإضافة إلى مرجع R21 السابق وسجلات القرارات والضوابط والفهارس.
- 33 مرجعًا في الجذر قورنت للقراءة فقط، وتبقى ببايتاتها ومساراتها الأصلية. لا نسخ إضافية من المراجع الثلاثة الفريدة خارج النطاق؛ إحالات فقط في الفهرس. قد تبقى نسخ سابقة متقاطعة خارج النطاق بحكم قيد المالك.
- لا تعديل لـ AGENTS.md أو README.md في الجذر أو أي ملف/مسار آخر. أي تعارض فيها يُقرأ في ضوء القرار الصريح الأحدث، ويُرفع للمالك قبل أي عمل خارجي.
- ترقيم المجلدات والملفات تنظيمي؛ لا تغيير لمعرفات القرارات أو المراحل.
- الأرشيف الخاص الكامل لدى المالك. لا ترفع أدلة إنتاج أو أسرار أو حزم ترحيل إلى المستودع العام؛ تنظيم الوثائق ليس تحديثًا للشيفرة أو التطبيق.
