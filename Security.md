# Security

## Etibar sərhədi

Bu repository-dəki Mock API təqdimat üçündür. Demo auth/RBAC davranışı production təhlükəsizliyi hesab edilə bilməz. Frontend-də route və düymə gizlətməsi yalnız UX nəzarətidir.

## Məcburi production nəzarətləri

- hər endpoint-də server-side auth, rol, permission, resurs sahiblik və tenant scoping;
- secure cookie/session, MFA, brute-force müdafiəsi və rate limiting;
- input schema, təhlükəsiz error cavabı və output escaping;
- secret manager, least privilege və rotasiya;
- webhook imzası, timestamp/replay və idempotency;
- TLS, CSP və təhlükəsizlik header-ləri;
- database transaction, migration, backup və restore;
- dependency, secret və code scanning;
- audit, observability və incident response.

## Supply chain

- GitHub Actions addımları tam commit SHA ilə pin olunur.
- Dependabot npm və GitHub Actions yeniləmələri açır.
- Dependency Review PR-də yeni təhlükəli dependency-ni yoxlayır.
- CodeQL JavaScript/TypeScript analizi edir.
- Lockfile dəyişiklikləri source diff ilə birlikdə review edilməlidir.

## Boşluq bildirişi

Exploit detalını public issue/PR-də paylaşmayın. Repository-nin private vulnerability reporting formasından istifadə edin: <https://github.com/MuradoffTehmez/besqardas-servis-platform/security/advisories/new>.

Tam siyasət `SECURITY.md` faylındadır.
