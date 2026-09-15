# Architecture

## Sistem görünüşü

```mermaid
flowchart LR
  Public[Public / Customer / B2B] --> Web[apps/web :3000]
  Staff[Internal staff] --> Admin[apps/admin :3001]
  Web --> UI[packages/ui]
  Admin --> UI
  UI --> Client[packages/api-client]
  Client --> Mock[packages/mocks :4000]
  UI --> I18N[packages/i18n]
  Client --> Schemas[packages/schemas]
  Mock --> Schemas
  Schemas --> Types[packages/types]
```

## Tətbiqlər

- `apps/web`: locale-prefiksli public sayt, auth, müştəri, usta, kuryer və B2B portalları.
- `apps/admin`: daxili CRM/ERP; ayrıca origin və `noindex` siyasəti.

Hər iki Next.js tətbiqi catch-all route shell istifadə edir; faktiki route registry və səhifə kompozisiyası `packages/ui` qatındadır.

## Paketlər və məsuliyyət

| Paket            | Məsuliyyət                                          | Sərhəd qaydası                       |
| ---------------- | --------------------------------------------------- | ------------------------------------ |
| `@sp/ui`         | Design system, shell, səhifə və domen komponentləri | Seed data import etmir               |
| `@sp/api-client` | Browser/server fetch client və query helper-lər     | HTTP sərhədini mərkəzləşdirir        |
| `@sp/schemas`    | Zod request/response müqavilələri                   | API-nin runtime doğrulama mənbəyidir |
| `@sp/types`      | Ortaq domen tipləri                                 | Schema ilə sinxron saxlanır          |
| `@sp/mocks`      | Handler, seed, RBAC, workflow, pricing və inventory | Yalnız demo backend                  |
| `@sp/i18n`       | AZ/RU/EN mesajları və format utilitləri             | Locale açarları eyni olmalıdır       |
| `@sp/utils`      | Təmiz, ümumi utilitlər                              | Domen state saxlamır                 |
| `@sp/config`     | Ortaq TypeScript preset-ləri                        | Build-time konfiqurasiya             |

## Sorğu axını

1. Route registry uyğun page komponentini seçir.
2. Public səhifə mümkün olduqda server tərəfdə ilkin məlumatı alır.
3. API client server və browser base URL-lərini ayırır.
4. Mock server request-i autentifikasiya/RBAC yoxlamasından keçirir.
5. Handler state machine və domen qaydasını icra edir.
6. Cavab schema müqaviləsinə uyğun təqdim olunur və UI onu göstərir.

## State və təhlükəsizlik

Mock state proses yaddaşındadır və restart zamanı sıfırlanır. Frontend route guard UX sərhədidir; production üçün sessiya, tenant scoping, RBAC, audit, idempotency və məlumat davamlılığı serverdə qurulmalıdır.

## Dəyişiklik zamanı təsir analizi

- API payload dəyişirsə: `schemas` → `types` → `mocks` → `api-client` → `ui` → test → sənəd.
- Yeni route əlavə edilirsə: registry → locale/metadata → nav/permission → E2E → [[Applications and Routes]].
- Yeni mətn əlavə edilirsə: AZ/RU/EN → `check-i18n` → responsive/a11y yoxlaması.
- Yeni rol əlavə edilirsə: auth modeli → permission matrix → menu/route guard → mock RBAC → persona testləri.
