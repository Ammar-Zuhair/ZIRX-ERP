# PROJECT DECISIONS

## التقنية المعتمدة مبدئياً
- Backend: Python + FastAPI + Pydantic + SQLAlchemy 2 + Alembic.
- Desktop: Tauri 2 + React + TypeScript.
- Mobile: React Native + Expo + TypeScript.
- Database: PostgreSQL.
- Local offline store: SQLite محلي مع تشفير/حماية مفاتيح حسب المنصة.
- Jobs: Redis مع RQ/Celery/Dramatiq عند الحاجة.
- API: REST/OpenAPI؛ SSE/WebSocket للإشعارات عند الحاجة.

## توصيات
1. Modular Monolith أولاً، لا Microservices مبكراً.
2. فصل منطق المجال عن Routes وواجهات المستخدم.
3. خدمة مزامنة منطقية مستقلة داخل Backend.
4. ترخيص وتفعيل أجهزة بتوقيع رقمي.
5. لا اتصال مباشر من التطبيقات إلى PostgreSQL.
6. لا تستخدم float للأموال؛ استخدم NUMERIC/Decimal.
7. خزّن سعر الصرف المستخدم Snapshot داخل المستند.
8. UUIDv7/ULID للمعرفات، وتسلسل مركزي للأرقام التجارية.
9. FastAPI مناسب؛ لا حاجة لتغييره حالياً.
10. Expo مناسب، لكن الطباعة وقواعد البيانات وبعض إضافات Android قد تحتاج Development Build وليس Expo Go.

## هيكل المستودع المقترح
apps/api, apps/desktop, apps/mobile, packages/domain, packages/contracts, packages/sync, services/worker, infra, docs, tests.

لا تثبّت أرقام إصدارات مكتبات تخمينية؛ اختر إصدارات مستقرة متوافقة وقت بدء التنفيذ واختبرها.
