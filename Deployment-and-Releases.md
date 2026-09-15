# Deployment and Releases

## Cari vəziyyət

Repository production deployment infrastrukturu deyil. `v0.3.1` Phase 1 frontend demo-dur; real backend və provider credential-ları daxil deyil.

## Release öncəsi qapı

```bash
pnpm install --frozen-lockfile
pnpm check
pnpm exec playwright install --with-deps chromium
pnpm test:e2e
```

Sonra:

1. `CHANGELOG.md` Unreleased qeydlərini versiyaya köçürün.
2. Package versiyalarını və lockfile-i eyni saxlayın.
3. CI, CodeQL və dependency review nəticələrini yoxlayın.
4. Tag və GitHub Release yaradın; dərc edilmiş tag tarixçəsini yenidən yazmayın.
5. Smoke test, observability və rollback qərarını qeyd edin.

## Production readiness

- persistent database, migration və rollback;
- server-side auth, secure session/cookie və MFA;
- RBAC, tenant isolation və immutable audit;
- payment/SMS/e-mail/storage provider-ları və secret manager;
- webhook signature, replay və idempotency;
- CSP/security header, rate limit və WAF siyasəti;
- log, metric, trace, alert və incident runbook;
- backup, restore, retention və disaster recovery;
- təsdiqlənmiş hüquqi mətn, brend, domen və lisenziya.

Ətraflı versiya addımları repository-də `docs/RELEASING.md` faylındadır.
