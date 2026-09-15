# Development Guide

## Gündəlik axın

1. `main` branch-i yeniləyin və `feat/`, `fix/`, `docs/`, `test/`, `refactor/` və ya `chore/` branch-i yaradın.
2. Dəyişiklik sərhədini PRD və mövcud route/API müqaviləsi ilə yoxlayın.
3. Kiçik, fokuslu commit-lər yaradın.
4. Uyğun test və sənədi eyni dəyişiklikdə yeniləyin.
5. `pnpm check`; UI davranışı dəyişirsə `pnpm test:e2e` işlədin.

## Kod qaydaları

- TypeScript strict sərhədlərini qoruyun.
- Qiymət, endirim, ƏDV, stok, slot və permission qərarını UI-a köçürməyin.
- Yeni API payload üçün əvvəlcə Zod schema yaradın.
- Yeni istifadəçi mətnini AZ/RU/EN üçün eyni açarla əlavə edin.
- İnteraktiv elementlər klaviatura ilə işləməli, fokus və accessible name daşımalıdır.
- Real credential, token, şəxsi məlumat və production URL sirrlərini commit etməyin.

## Conventional Commits

```text
feat(web): servis müqayisəsini əlavə et
fix(mocks): checkout idempotency-sini sabitlə
docs(wiki): route kataloqunu yenilə
```

## Dəyişiklik checklist-i

- Route: registry, metadata/noindex, navigation, permission, E2E, Wiki.
- API: schema, type, mock, client, error/empty/loading, test.
- i18n: üç locale, uzun mətn layout-u, `check-i18n`.
- UI: desktop, mobil, klaviatura, axe, loading/empty/error.
- Biznes workflow: icazəli və icazəsiz state keçidləri, audit izi, idempotency.

Tam qayda üçün repository-dəki `CONTRIBUTING.md`-ə baxın.
