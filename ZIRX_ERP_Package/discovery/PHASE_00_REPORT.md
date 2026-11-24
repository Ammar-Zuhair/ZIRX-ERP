# التقرير العربي — Project Initialization & PHASE 00 Discovery

التاريخ: 2026-11-24. **التحليل المكتبي المتاح أُنجز؛ PHASE 00 غير مكتملة لغياب أدلة ONYX والسياسات والاعتماد، ولم تبدأ PHASE 01.** لا واجهات أو تطبيق تجريبي أو قاعدة بيانات أو وحدات برمجية أو عمليات على بيانات ONYX الحقيقية.

## حالة التنفيذ والنتائج

قُرئت الوثائق الأصلية الثمانية عشر، وفحصت علاقتها ونسخها مع الأرشيف عند نقطة الأساس. لم توجد ملفات phases أو progress عند بدء المهمة. أُنشئ سجل تقدم، وأضيفت قاعدة Commit وPush لكل مهمة/تحديث منطقي إلى تعليمات الوكيل، ورفعت نقطة 00-A وتحقق منها في `32f6dca`. تصدر بقية المخرجات في نقطة 00-B وتتحقق مطابقة main عند التسليم.

أُنشئت مصفوفة كل ورود رقمي، و29 ملف وحدة، وتقييم ترحيل وخطة مطابقة وكاتب واحد لكل دورة مترابطة/فرع، وتحليل UX، وأولويات بتبعيات وقبول، و46 سؤالاً و22 خطراً وخطة صور/فحص وبوابة قبول وسجل أدلة وتحقق. التصنيفات والأولويات التفصيلية مقترحات وليست قرارات معتمدة. لم تتغير التقنيات أو المراحل أو النطاق.

## تغطية ONYX الدقيقة وحدودها

| المقياس | النتيجة المثبتة من الملف |
|---|---|
| ورود رقمي من سبع قوائم | 346 |
| أرقام مختلفة | 337؛ لا تعني 337 شاشة مستقلة مثبتة |
| سجلات المصفوفة | 347 = 346 وروداً + ذكر وظيفة 825 الثانية في ملاحظة |
| تكرارات رقمية سياقية | 9 أرقام ورد كل منها مرتين |
| ورود بلا اسم فردي | 340؛ البقية أسماء من ملاحظات تعارض وليست فحصاً ميدانياً |
| ملفات وحدات | 29 = 26 مجالاً مطلوباً + POS + Offline/أجهزة + AI/OR |
| ما يحتاج فحص ONYX | جميع 347 سجل تحليل، مع إمكان إحالة السياقين لبطاقة واحدة بعد إثبات تطابقهما |
| شاشات مفحوصة عملياً/وظائف مبرمجة | لا شيء؛ لا يوجد وصول أو دليل عملي |

الأرقام المتكررة: **120، 610، 639، 659، 660، 676، 677، 807، 1805**. للرقم **825** ورود واحد في القوائم ووظيفتان في الملاحظات: تقرير طلبات إشعارات العملاء وترميز عمولات المحصلين. الرقمان **833 و834** يحملان الاسم نفسه في ملاحظة المصدر. لم يُعد ترقيم أو دمج أي حالة بالتخمين. [سجل التعارضات](SCREEN_NUMBER_CONFLICTS.md).

## ما لم ينجز ولماذا

لم يمكن تثبيت الاسم والحقول والأزرار والدورة والأثر والصلاحية لكل رقم لأن المصدر لا يرفق معظم الأسماء ولا صوراً أو عينات أو جلسة ONYX. التصنيف من عناوين المجموعات مؤقت ولا يمثل تفصيلاً مكتملاً لكل وظيفة. لم يعرف الإصدار والوحدات الفعلية وقناة API/تصدير/قاعدة مرخصة، ولم تُعتمد سياسات التقييم والصرف والتقريب والائتمان وOffline والقطع. لذلك لم يثبت Architecture Freeze أو مطابقة وظيفية نهائية. سجلت أيضاً فجوة إصدارات README 1.0 مقابل الحزمة 1.1، وتبعيات مبكرة للهجرة/المزامنة والقبول دون تغيير ترتيب المراحل.

[بوابة المرحلة](GATE_REVIEW.md) تفصل شروط المالك الاثني عشر وحالة كل منها. الاختبارات المذكورة في الوحدات مستقبلية؛ فحوص هذه المهمة وثائقية فقط، ونتائجها الفعلية في [سجل التحقق](VALIDATION_REPORT.md).

## قائمة الملفات المقروءة والمعدلة

جميع المسارات في الجدولين نسبة إلى جذر المستودع. قُرئت ملفات الأساس التالية كاملة قبل التحليل؛ التعديل لا يلغي محتواها السابق.

| الملف المقروء | حالة التغيير في هذه المهمة |
|---|---|
| [ZIRX_ERP_Package/AGENT_INSTRUCTIONS.md](../AGENT_INSTRUCTIONS.md) | معدل: تعليمات الرفع وحدود المرحلة |
| [ZIRX_ERP_Package/AI_OR.md](../AI_OR.md) | قرأ دون تعديل |
| [ZIRX_ERP_Package/BRAND_GUIDE.md](../BRAND_GUIDE.md) | قرأ دون تعديل |
| [ZIRX_ERP_Package/BUSINESS_REQUIREMENTS.md](../BUSINESS_REQUIREMENTS.md) | قرأ دون تعديل |
| [ZIRX_ERP_Package/DATA_MODEL.md](../DATA_MODEL.md) | قرأ دون تعديل |
| [ZIRX_ERP_Package/FUNCTIONAL_SCOPE.md](../FUNCTIONAL_SCOPE.md) | قرأ دون تعديل |
| [ZIRX_ERP_Package/MASTER_PLAN.md](../MASTER_PLAN.md) | قرأ دون تعديل |
| [ZIRX_ERP_Package/MOBILE_APP.md](../MOBILE_APP.md) | قرأ دون تعديل |
| [ZIRX_ERP_Package/OFFLINE_SYNC.md](../OFFLINE_SYNC.md) | قرأ دون تعديل |
| [ZIRX_ERP_Package/ONYX_MIGRATION.md](../ONYX_MIGRATION.md) | قرأ دون تعديل |
| [ZIRX_ERP_Package/ONYX_SCREEN_COVERAGE.md](../ONYX_SCREEN_COVERAGE.md) | قرأ دون تعديل |
| [ZIRX_ERP_Package/PROJECT_DECISIONS.md](../PROJECT_DECISIONS.md) | قرأ دون تعديل |
| [ZIRX_ERP_Package/README.md](../README.md) | قرأ دون تعديل |
| [ZIRX_ERP_Package/REPORTING.md](../REPORTING.md) | قرأ دون تعديل |
| [ZIRX_ERP_Package/SECURITY.md](../SECURITY.md) | قرأ دون تعديل |
| [ZIRX_ERP_Package/TESTING_RELEASE.md](../TESTING_RELEASE.md) | قرأ دون تعديل |
| [ZIRX_ERP_Package/UX_DESKTOP.md](../UX_DESKTOP.md) | قرأ دون تعديل |
| [ZIRX_ERP_Package/remember.md](../remember.md) | معدل: حالة الاستئناف والنتائج والقرارات المفتوحة |

لم توجد ملفات مراحل ليقرأها الوكيل؛ لم يُنشأ محتوى بديل يدّعي أنه من الحزمة. لم تُعدّل MASTER_PLAN أو FUNCTIONAL_SCOPE أو PROJECT_DECISIONS أو ONYX_SCREEN_COVERAGE أو الأرشيف، لأن ترتيباً أو نطاقاً أو قراراً جديداً لم يعتمد.

## قائمة الملفات المنشأة (46 ملف Markdown)

تشمل كل مسارات `discovery/modules/`، والتقارير المطلوبة، وتعليمات الجذر والتقدم. لا ملفات برمجة منتج في الإضافات.

| الملف المنشأ | المسار |
|---|---|
| [AGENTS.md](../../AGENTS.md) | `AGENTS.md` |
| [DOCUMENT_REVIEW.md](DOCUMENT_REVIEW.md) | `ZIRX_ERP_Package/discovery/DOCUMENT_REVIEW.md` |
| [EVIDENCE_REGISTER.md](EVIDENCE_REGISTER.md) | `ZIRX_ERP_Package/discovery/EVIDENCE_REGISTER.md` |
| [GATE_REVIEW.md](GATE_REVIEW.md) | `ZIRX_ERP_Package/discovery/GATE_REVIEW.md` |
| [IMPLEMENTATION_PRIORITIES.md](IMPLEMENTATION_PRIORITIES.md) | `ZIRX_ERP_Package/discovery/IMPLEMENTATION_PRIORITIES.md` |
| [MIGRATION_ASSESSMENT.md](MIGRATION_ASSESSMENT.md) | `ZIRX_ERP_Package/discovery/MIGRATION_ASSESSMENT.md` |
| [ONYX_INSPECTION_PLAN.md](ONYX_INSPECTION_PLAN.md) | `ZIRX_ERP_Package/discovery/ONYX_INSPECTION_PLAN.md` |
| [ONYX_TO_ZIRX_MAPPING.md](ONYX_TO_ZIRX_MAPPING.md) | `ZIRX_ERP_Package/discovery/ONYX_TO_ZIRX_MAPPING.md` |
| [OPEN_QUESTIONS.md](OPEN_QUESTIONS.md) | `ZIRX_ERP_Package/discovery/OPEN_QUESTIONS.md` |
| [PHASE_00_REPORT.md](PHASE_00_REPORT.md) | `ZIRX_ERP_Package/discovery/PHASE_00_REPORT.md` |
| [README.md](README.md) | `ZIRX_ERP_Package/discovery/README.md` |
| [RISK_REGISTER.md](RISK_REGISTER.md) | `ZIRX_ERP_Package/discovery/RISK_REGISTER.md` |
| [SCREEN_NUMBER_CONFLICTS.md](SCREEN_NUMBER_CONFLICTS.md) | `ZIRX_ERP_Package/discovery/SCREEN_NUMBER_CONFLICTS.md` |
| [UX_BEHAVIOR_ANALYSIS.md](UX_BEHAVIOR_ANALYSIS.md) | `ZIRX_ERP_Package/discovery/UX_BEHAVIOR_ANALYSIS.md` |
| [VALIDATION_REPORT.md](VALIDATION_REPORT.md) | `ZIRX_ERP_Package/discovery/VALIDATION_REPORT.md` |
| [M01_general-settings.md](modules/M01_general-settings.md) | `ZIRX_ERP_Package/discovery/modules/M01_general-settings.md` |
| [M02_organization-branches.md](modules/M02_organization-branches.md) | `ZIRX_ERP_Package/discovery/modules/M02_organization-branches.md` |
| [M03_general-ledger.md](modules/M03_general-ledger.md) | `ZIRX_ERP_Package/discovery/modules/M03_general-ledger.md` |
| [M04_accounts-cost-centers.md](modules/M04_accounts-cost-centers.md) | `ZIRX_ERP_Package/discovery/modules/M04_accounts-cost-centers.md` |
| [M05_cash-banks-currencies.md](modules/M05_cash-banks-currencies.md) | `ZIRX_ERP_Package/discovery/modules/M05_cash-banks-currencies.md` |
| [M06_receipts-payments.md](modules/M06_receipts-payments.md) | `ZIRX_ERP_Package/discovery/modules/M06_receipts-payments.md` |
| [M07_checks-bank-reconciliation.md](modules/M07_checks-bank-reconciliation.md) | `ZIRX_ERP_Package/discovery/modules/M07_checks-bank-reconciliation.md` |
| [M08_budgeting-planning.md](modules/M08_budgeting-planning.md) | `ZIRX_ERP_Package/discovery/modules/M08_budgeting-planning.md` |
| [M09_guarantees-lc.md](modules/M09_guarantees-lc.md) | `ZIRX_ERP_Package/discovery/modules/M09_guarantees-lc.md` |
| [M10_inventory-ledger.md](modules/M10_inventory-ledger.md) | `ZIRX_ERP_Package/discovery/modules/M10_inventory-ledger.md` |
| [M11_items-pricing.md](modules/M11_items-pricing.md) | `ZIRX_ERP_Package/discovery/modules/M11_items-pricing.md` |
| [M12_transfers-counts-adjustments.md](modules/M12_transfers-counts-adjustments.md) | `ZIRX_ERP_Package/discovery/modules/M12_transfers-counts-adjustments.md` |
| [M13_suppliers.md](modules/M13_suppliers.md) | `ZIRX_ERP_Package/discovery/modules/M13_suppliers.md` |
| [M14_purchasing.md](modules/M14_purchasing.md) | `ZIRX_ERP_Package/discovery/modules/M14_purchasing.md` |
| [M15_foreign-purchasing-shipping.md](modules/M15_foreign-purchasing-shipping.md) | `ZIRX_ERP_Package/discovery/modules/M15_foreign-purchasing-shipping.md` |
| [M16_customers.md](modules/M16_customers.md) | `ZIRX_ERP_Package/discovery/modules/M16_customers.md` |
| [M17_sales.md](modules/M17_sales.md) | `ZIRX_ERP_Package/discovery/modules/M17_sales.md` |
| [M18_collections-installments.md](modules/M18_collections-installments.md) | `ZIRX_ERP_Package/discovery/modules/M18_collections-installments.md` |
| [M19_promotions-coupons.md](modules/M19_promotions-coupons.md) | `ZIRX_ERP_Package/discovery/modules/M19_promotions-coupons.md` |
| [M20_commissions.md](modules/M20_commissions.md) | `ZIRX_ERP_Package/discovery/modules/M20_commissions.md` |
| [M21_staff-drivers-representatives.md](modules/M21_staff-drivers-representatives.md) | `ZIRX_ERP_Package/discovery/modules/M21_staff-drivers-representatives.md` |
| [M22_reports-analytics.md](modules/M22_reports-analytics.md) | `ZIRX_ERP_Package/discovery/modules/M22_reports-analytics.md` |
| [M23_permissions-approvals-audit.md](modules/M23_permissions-approvals-audit.md) | `ZIRX_ERP_Package/discovery/modules/M23_permissions-approvals-audit.md` |
| [M24_alerts-messages-scheduling.md](modules/M24_alerts-messages-scheduling.md) | `ZIRX_ERP_Package/discovery/modules/M24_alerts-messages-scheduling.md` |
| [M25_attachments-archiving.md](modules/M25_attachments-archiving.md) | `ZIRX_ERP_Package/discovery/modules/M25_attachments-archiving.md` |
| [M26_integration-import-migration.md](modules/M26_integration-import-migration.md) | `ZIRX_ERP_Package/discovery/modules/M26_integration-import-migration.md` |
| [M27_pos.md](modules/M27_pos.md) | `ZIRX_ERP_Package/discovery/modules/M27_pos.md` |
| [M28_offline-devices.md](modules/M28_offline-devices.md) | `ZIRX_ERP_Package/discovery/modules/M28_offline-devices.md` |
| [M29_ai-or.md](modules/M29_ai-or.md) | `ZIRX_ERP_Package/discovery/modules/M29_ai-or.md` |
| [CHANGELOG.md](../progress/CHANGELOG.md) | `ZIRX_ERP_Package/progress/CHANGELOG.md` |
| [IMPLEMENTATION_STATUS.md](../progress/IMPLEMENTATION_STATUS.md) | `ZIRX_ERP_Package/progress/IMPLEMENTATION_STATUS.md` |

## المطلوب من المالك، بالترتيب

1. **B01/B02:** صورة منقحة للإصدار/البناء والوحدات المفعلة، ثم فهرس الأرقام والأسماء ومسارات القوائم الكامل؛ لا كلمات مرور أو مفاتيح ترخيص.
2. **B03/B04:** صور العنوان ومسار القائمة لـ825 بوظيفتيه و833/834 و639 في الجرد والموردين و660 في العملاء/التقارير، وبقية الأرقام المتكررة في سياقَيها.
3. **B05:** جرد الفروع والمخازن والمواقع والصناديق والبنوك والعملات وأدوار المستخدمين؛ لا تطلب إعادة إرسال التقنية أو طبيعة النشاط المحسومة.
4. **B06–B09:** مع المحاسب، عينات منقحة من دورات بيع/شراء/سند/قيد/تحويل/جرد، وقيدها وتقاريرها وصلاحياتها؛ تسجيل كيبورد/سعر F5، ونماذج الطباعة الحرجة.
5. **B10–B12:** بيان التصدير الرسمي أو وثائق المورد إن توفرت، وعينة منقحة وقاموس؛ إثبات استخدام الوظائف المتقدمة، ووصف الأجهزة والطابعات والانقطاع ونسخة الاختبار والاستعادة. لا تنفذ عملية مؤثرة في الإنتاج لأجل الاكتشاف.
6. حسم أسئلة المحاسب والOffline والائتمان والتقييم والتقريب ونطاق التاريخ والكاتب الوحيد، ثم اعتماد نتائج 00 بعد اكتمال الأدلة. جميع التفاصيل مرقمة في [خطة الفحص](ONYX_INSPECTION_PLAN.md) و[سجل الأسئلة](OPEN_QUESTIONS.md).

## الخطوة التالية والتوقف

الفعل التالي هو **استكمال PHASE 00 بالأدلة**، وليس البرمجة. بعد إغلاقها واعتمادها تكون **PHASE 01 — Foundation**: تأسيس هيكل المستودع والأدوات والعقود والبنية الأساسية وفق القرارات، ويحتاج بدؤها موافقة صريحة منفصلة. لم يبدأ أي جزء منها.
