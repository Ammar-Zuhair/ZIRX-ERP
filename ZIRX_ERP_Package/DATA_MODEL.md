# DATA MODEL

- PostgreSQL مصدر الحقيقة المركزي.
- كل سجل تشغيلي له UUID/ULID، timestamps، created_by/updated_by عند الانطباق.
- NUMERIC للأموال والكميات؛ لا FLOAT.
- العملة وسعر الصرف Snapshot داخل المستند.
- FK/UNIQUE/CHECK وفهارس مدروسة.
- المستندات المرحلة لا تحذف؛ تصحح بمستند عكسي.
- stock_ledger وjournal_lines دفتران append-only بعد الترحيل.
- يمكن تخزين أرصدة ملخصة للأداء، لكن يمكن إعادة بنائها من دفتر الحركات.

## كيانات مقترحة
organizations, branches, warehouses, users, roles, permissions, devices, currencies, exchange_rates, fiscal_periods, chart_of_accounts, journal_entries, journal_lines, cashboxes, banks, items, units, barcodes, price_lists, customers, suppliers, stock_documents, stock_ledger, stock_counts, purchase_orders, goods_receipts, purchase_invoices, sales_orders, sales_invoices, sales_returns, receipts, payments, audit_events, approval_requests, sync_operations, sync_conflicts, idempotency_records, attachments.

## ترقيم
رقم المستند فريد ضمن الشركة/الفرع/النوع/السنة حسب السياسة. يولد مركزياً بمعاملة وقفل مناسب. لا يستخدم رقم الفاتورة المحلي كـ Primary Key.
