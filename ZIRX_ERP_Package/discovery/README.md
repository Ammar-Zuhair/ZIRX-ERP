# PHASE 00 — فهرس الاكتشاف

**الحالة: تحليل مكتبي متاح منجز، وPHASE 00 مفتوحة لاستكمال الأدلة والسياسات والاعتماد.** لا تطبيق ولا قاعدة ولا وحدات برمجية أو نقل فعلي، ولا PHASE 01 مبدوءة. التاريخ 2026-11-24. جذر الوثائق `ZIRX_ERP_Package/`، وكل مسارات discovery/progress داخله.

الحزمة الأصلية تضم 18 ملف Markdown ولا مجلد phases أو progress. حُصرت كل ورود الأرقام ولم تُخترع أسماؤها. يشمل التصنيف 26 مجالاً طلبها المالك، و3 مجالات إضافية مطلوبة في الوثائق: POS، المزامنة/الأجهزة، AI/OR. هذه وحدات تحليل لا مشاريع أو Microservices.

## أعداد قابلة للتدقيق

| المجموعة | ورود المصدر |
|---|---|
| G01 — الإعدادات العامة والهيكل والصلاحيات | 48 |
| G02 — المحاسبة والأستاذ العام والخزينة | 51 |
| G03 — الموازنات والتخطيط والضمانات والرقابة | 30 |
| G04 — المخزون والجرد | 68 |
| G05 — الموردون والمشتريات | 45 |
| G06 — العملاء والمبيعات والتحصيل والكوبونات والعمولات | 89 |
| G07 — تقارير مالية وإدارية عامة | 15 |
| المجموع | 346 |

337 رقماً مختلفاً؛ 9 أرقام مكررة في سياقين. 347 سجل تحليل في المصفوفة لأن وظيفة 825 الثانية أضيفت من ملاحظة المصدر كسجل تكميلي لا رقم جديد. 340 وروداً بلا اسم فردي؛ 6 ورود لها اسم فقط من ملاحظات المصدر، والسجل التكميلي مسمى أيضاً. جميع 347 سجلاً تحتاج تحققاً من ONYX، ولا تمثل أعداداً مثبتة لشاشات مستقلة. لا حالة «منفذ» أو «مختبر».

## ملفات الاكتشاف

| الملف | الغرض |
|---|---|
| [README.md](README.md) | فهرس الاكتشاف والوحدات |
| [DOCUMENT_REVIEW.md](DOCUMENT_REVIEW.md) | قائمة الملفات المقروءة والعلاقات والتعارضات والفجوات |
| [ONYX_TO_ZIRX_MAPPING.md](ONYX_TO_ZIRX_MAPPING.md) | جميع ورود الأرقام ومقابل ZIRX المبدئي وقيود التحليل |
| [SCREEN_NUMBER_CONFLICTS.md](SCREEN_NUMBER_CONFLICTS.md) | الأرقام المتكررة والتعارضات الدلالية دون تصحيح |
| [ONYX_INSPECTION_PLAN.md](ONYX_INSPECTION_PLAN.md) | دفعات الصور والبيانات وبطاقة CHK-01 وحدود التصريح |
| [MIGRATION_ASSESSMENT.md](MIGRATION_ASSESSMENT.md) | البيانات والافتتاح والتاريخ والمطابقة والكاتب الوحيد والرجوع |
| [UX_BEHAVIOR_ANALYSIS.md](UX_BEHAVIOR_ANALYSIS.md) | الكيبورد وF5 والبحث والجداول والرسائل والاعتماد والطباعة |
| [IMPLEMENTATION_PRIORITIES.md](IMPLEMENTATION_PRIORITIES.md) | تبعيات وقبول وتعقيد ومخاطر الوحدات دون تغيير المراحل |
| [OPEN_QUESTIONS.md](OPEN_QUESTIONS.md) | 46 سؤالاً مفتوحاً وأصحاب الإجابة والأدلة المطلوبة |
| [RISK_REGISTER.md](RISK_REGISTER.md) | 22 خطراً ومعالجة وكشف ومالك مقترح |
| [EVIDENCE_REGISTER.md](EVIDENCE_REGISTER.md) | المصادر وبصمات نسخة الأساس وحدود الأدلة |
| [GATE_REVIEW.md](GATE_REVIEW.md) | شروط إنهاء 00 وما يمنع إغلاقها والانتقال إلى 01 |
| [VALIDATION_REPORT.md](VALIDATION_REPORT.md) | الفحوص المكتبية التي شغلت فعلاً ونتائجها وحدودها |
| [PHASE_00_REPORT.md](PHASE_00_REPORT.md) | التقرير العربي وجرد كل الملفات والمطلوب من المالك |

## ملفات تحليل الوحدات

كل ملف يتضمن الهدف والوظائف والشاشات المرشحة والبيانات والعمليات والآثار والصلاحيات والتقارير والقواعد والاستثناءات والمجهول واختبارات مستقبلية ودرجات الدليل. الإسناد الرقمي المؤقت من المجموعة لا يثبت وظيفة رقم معين.

| الرمز | ملف الوحدة |
|---|---|
| M01 | [الإعدادات العامة](modules/M01_general-settings.md) |
| M02 | [الهيكل الإداري والفروع والمخازن](modules/M02_organization-branches.md) |
| M03 | [المحاسبة العامة](modules/M03_general-ledger.md) |
| M04 | [الحسابات ومراكز التكلفة](modules/M04_accounts-cost-centers.md) |
| M05 | [الخزينة والصناديق والبنوك](modules/M05_cash-banks-currencies.md) |
| M06 | [سندات القبض والصرف](modules/M06_receipts-payments.md) |
| M07 | [الشيكات والتسويات البنكية](modules/M07_checks-bank-reconciliation.md) |
| M08 | [الموازنات التقديرية والتخطيط](modules/M08_budgeting-planning.md) |
| M09 | [الضمانات والاعتمادات المستندية](modules/M09_guarantees-lc.md) |
| M10 | [إدارة المخزون](modules/M10_inventory-ledger.md) |
| M11 | [الأصناف والتسعير](modules/M11_items-pricing.md) |
| M12 | [التحويلات والجرد والتسويات المخزنية](modules/M12_transfers-counts-adjustments.md) |
| M13 | [الموردون](modules/M13_suppliers.md) |
| M14 | [المشتريات](modules/M14_purchasing.md) |
| M15 | [المشتريات الخارجية والشحن](modules/M15_foreign-purchasing-shipping.md) |
| M16 | [العملاء](modules/M16_customers.md) |
| M17 | [المبيعات](modules/M17_sales.md) |
| M18 | [التحصيل والأقساط والمطالبات](modules/M18_collections-installments.md) |
| M19 | [العروض الترويجية والكوبونات](modules/M19_promotions-coupons.md) |
| M20 | [العمولات](modules/M20_commissions.md) |
| M21 | [الموظفون والسائقون والمندوبون](modules/M21_staff-drivers-representatives.md) |
| M22 | [التقارير والتحليلات](modules/M22_reports-analytics.md) |
| M23 | [الصلاحيات والاعتمادات والتدقيق](modules/M23_permissions-approvals-audit.md) |
| M24 | [التنبيهات والرسائل والجدولة](modules/M24_alerts-messages-scheduling.md) |
| M25 | [الأرشفة والمرفقات والطباعة](modules/M25_attachments-archiving.md) |
| M26 | [التكاملات واستيراد البيانات والترحيل](modules/M26_integration-import-migration.md) |
| M27 | [نقطة البيع POS](modules/M27_pos.md) |
| M28 | [المزامنة والعمل دون اتصال والأجهزة](modules/M28_offline-devices.md) |
| M29 | [الذكاء الاصطناعي وبحوث العمليات](modules/M29_ai-or.md) |

## الاستئناف

اقرأ [remember.md](../remember.md) ثم [حالة التنفيذ](../progress/IMPLEMENTATION_STATUS.md) و[تعليمات الوكيل](../../AGENTS.md). المطلوب تالياً B01–B05 من خطة الفحص، ثم السياسات وبطاقات الوظائف والتقارير. توثّق كل إجابة وتحدّث الروابط والحالة وCommit وPush. لا تغيير للمعمارية أو MASTER_PLAN أو FUNCTIONAL_SCOPE لغياب قرار معتمد يقتضي ذلك، ولا إلغاء متطلبات.
