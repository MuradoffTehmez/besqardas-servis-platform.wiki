# Testing and Quality

## Keyfiyyət qapıları

| Qapı             | Komanda                       | Nəyi tutur                              |
| ---------------- | ----------------------------- | --------------------------------------- |
| Lint             | `pnpm lint`                   | ESLint xətası və warning                |
| TypeScript       | `pnpm typecheck`              | Workspace tip uyğunsuzluğu              |
| i18n             | `node scripts/check-i18n.mjs` | İtkin və artıq locale açarı             |
| Unit/integration | `pnpm test`                   | Utilit, API, RBAC və workflow davranışı |
| Build            | `pnpm build`                  | Hər iki Next.js production build-i      |
| E2E              | `pnpm test:e2e`               | Auth, servis, shop, SEO, mobil və a11y  |

`pnpm check` ilk beş qapını ardıcıl işlədir.

## E2E əhatəsi

- login, logout, redirect və multi-role seçim;
- servis sifarişi, təyinat, smeta və status action-ları;
- kataloq, səbət merge-i, checkout və payment result;
- public SSR, canonical, `hreflang`, JSON-LD, sitemap, robots və 404;
- mobil menyu, kuryer və usta ekranları;
- axe WCAG 2.2 A/AA kritik pozuntu yoxlaması.

## Deterministik test prinsipləri

- Copy-yə həddən artıq bağlı locator əvəzinə role, label və stabil accessible name istifadə edin.
- `.catch(() => undefined)` ilə action uğursuzluğunu gizlətməyin.
- Test mövzusu olmayan cookie state-i helper-də deterministik seçin.
- Geniş inteqrasiya matrisinə yalnız ölçülmüş halda ayrıca timeout verin.
- Flaky testi sadəcə retry artırmaqla maskalamayın; state, data, selector və zamanlama səbəbini düzəldin.

## CI

`main` push və bütün PR-lər lint → typecheck → i18n → unit → build → Chromium install → E2E ardıcıllığından keçir. CodeQL ayrıca push/PR/həftəlik işləyir. Dependency Review yeni yüksək və kritik riskli dependency-ləri bloklayır.

Actions xarici addımları immutable commit SHA ilə pin edir; Dependabot həmin SHA-ları yeniləyən PR-lər açır.
