# API and Mock Backend

## Məqsəd

`packages/mocks` Phase 1 UI-ni real HTTP davranışı ilə təqdim edir: gecikmə, xəta/boş vəziyyət, auth, RBAC, servis state machine-i, checkout, anbar və B2B axınları. O, production backend əvəzi deyil.

## Müqavilə ardıcıllığı

```text
Zod schema → shared type → mock handler → API client → query/page → tests/docs
```

Payload dəyişərkən bu ardıcıllığın hər halqasını eyni PR-də yeniləyin. UI komponentindən `seed` və ya handler import etmək qadağandır.

## Modelləşdirilən axınlar

- Servis A: ölçü → material → smeta → anbar → çatdırılma → quraşdırma → zəmanət
- Servis B: sifariş → təyinat → diaqnostika → smeta → təmir → ödəniş → bağlanma
- Servis D: götürmə/çatdırma və smetadan imtina
- Kommersiya: qonaq səbəti → login → merge → checkout → provider callback
- Anbar: mal qəbulu, təsdiq, əks hərəkət, sayım bloku, rezervasiya və transfer
- B2B: seqment qiyməti, təklif, kredit/balans və şirkət istifadəçiləri

## İdempotency və state

Checkout idempotency key qəbul edir və eyni açarın təkrarında yeni sifariş yaratmaq əvəzinə əvvəlki nəticəni qaytarır. Status keçidləri action endpoint-ləri vasitəsilə icra olunur; UI lokal olaraq statusu uydurmur.

State proses yaddaşındadır. Server restart-ı demo məlumatını başlanğıc seed-ə qaytarır. Paralel testlər hər ssenaridən əvvəl state-i sıfırlamalıdır.

## Production keçidi

Real backend ən azı persistent database, migration, transaction, server-side session, tenant scoping, audit log, rate limit, secret management, webhook signature/replay yoxlaması, provider idempotency və backup/restore təmin etməlidir.
