# TESTING, RELEASE & OPERATIONS

Unit, integration, API contract, UI, offline/sync fault injection, security, performance, backup/restore, وUAT.

اختبر: آخر كمية تباع من جهازين، إعادة إرسال نفس العملية، انقطاع كهرباء أثناء الترحيل، سعر صرف متغير، مرتجع جزئي، تحويل ناقص، فترة مقفلة، سحب صلاحية، استعادة نسخة، وتحديث تطبيق مع Outbox معلّق.

راقب p50/p95/p99، استخدم Indexing وPagination وConnection Pooling وCache للبيانات المرجعية فقط. Dev→Staging→Pilot→Production. نسخة قبل الترقية وخطة Rollback. لا Cutover قبل مطابقة الأرصدة واختبار الاستعادة وموافقة المستخدم.
