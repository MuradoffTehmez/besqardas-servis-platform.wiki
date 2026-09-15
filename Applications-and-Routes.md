# Applications and Routes

Audit 205 route tərifini xəritələyib. Dinamik `:id`, `:slug` və `*` pattern-i bir route sayılır; web route-ları `/az`, `/ru`, `/en` prefiksi ilə işləyir.

| Sahə                           |     Say | Giriş                                     |
| ------------------------------ | ------: | ----------------------------------------- |
| Public, auth və müştəri bazası |      56 | Public / `CUSTOMER`                       |
| Usta                           |      16 | `TECHNICIAN`                              |
| Kuryer                         |       4 | `COURIER`, seçilmiş hallarda `TECHNICIAN` |
| B2B                            |      37 | Corporate / Partner / Wholesale           |
| Admin CRM/ERP                  |      92 | Daxili rol və permission matrisi          |
| **Cəmi**                       | **205** | —                                         |

## Web: public və müştəri

- Public kataloq: `/`, `/services`, `/services/:slug`, `/services/:slug/book`, `/shop`, `/shop/*`, `/product/:slug`, `/search`, `/compare`
- Kommersiya: `/cart`, `/checkout`, `/checkout/pay`, `/checkout/result`
- Kəşf: `/technicians`, `/technicians/:id`, `/pricing`, `/warranty/verify`, `/warranty/verify/:code`
- Kontent: `/branches`, `/about`, `/terms`, `/privacy`, `/faq`, `/contact`
- Onboarding: `/become-technician`, `/business`, `/demo`
- Auth: `/login`, `/register`, `/forgot-password`, `/reset-password`, `/verify`, `/2fa`, `/select-mode`
- Müştəri baza: `/account`, `/account/profile`, `/account/addresses`, `/account/devices`, `/account/devices/:id`
- Müştəri əməliyyatları: `/account/services`, `/account/services/:id`, `/account/orders`, `/account/orders/:id`, `/account/returns`
- Müştəri hesabı: `/account/subscription`, `/account/payments`, `/account/warranties`, `/account/documents`, `/account/favorites`, `/account/notifications`, `/account/reviews`, `/account/family`, `/account/security`
- Sistem: `/403`, `/500`, `/maintenance`

Public detail səhifələri SSR metadata, canonical, `hreflang` və uyğun olduqda JSON-LD yaradır. Booking, checkout və account route-ları auth/rol tələb edir.

## Usta və kuryer

- Usta: `/technician`, `/technician/dashboard`, `/technician/jobs`, `/technician/jobs/:id`, `/technician/schedule`, `/technician/specializations`, `/technician/inventory`, `/technician/reservations`, `/technician/customers`, `/technician/earnings`, `/technician/reviews`, `/technician/documents`, `/technician/statistics`, `/technician/settings`, `/technician/profile`, `/technician/subscription`
- Kuryer: `/courier`, `/courier/tasks`, `/courier/tasks/:id`, `/courier/profile`

Bu sahələr mobil-first action bar, state-dependent əməliyyatlar, marşrut, əlaqə görünürlüğü, foto/imza və nağd hesablaşma ssenarilərini modelləşdirir.

## B2B

- Corporate: dashboard, sites, devices, services/detail, schedule, contracts, documents, reports, users, company və profile.
- Partner: dashboard, catalog, orders/detail, services/detail, commissions, documents, balance, users, company və profile.
- Wholesale: dashboard, catalog, quick-order, quotes, orders/detail, documents, balance, users, company və profile.

## Admin CRM/ERP

| Qrup             | Əsas route-lar                                                                                                                                                  |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Auth/sistem      | `/login`, `/forgot-password`, `/reset-password`, `/2fa`, `/select-mode`, `/403`, `/500`, `/maintenance`                                                         |
| Dashboard        | `/`, `/notifications`, `/profile`                                                                                                                               |
| Servis           | `/service-orders`, `/service-orders/new`, `/service-orders/:id`, `/dispatch`, `/schedule`, `/estimates`, `/logistics`, `/warranty-claims`                       |
| Workflow         | `/services`, `/workflow-templates`, `/workflow-templates/:id`, `/fee-rules`, `/reason-codes`                                                                    |
| İnsanlar/RBAC    | `/customers`, `/technicians`, `/couriers`, `/employees`, `/b2b-accounts`, `/users`, `/roles` və detail/verification alt-route-ları                              |
| Kataloq/PIM      | `/products`, `/categories`, `/brands`, `/series`, `/models`, `/attributes`, `/compatibility`, `/units`, `/unit-conversions`                                     |
| Satış            | `/sales-orders`, `/returns`, `/quotes`, `/price-lists`, `/promotions`                                                                                           |
| Anbar/satınalma  | `/goods-receipts`, `/inventory`, `/warehouses`, `/stock-movements`, `/reservations`, `/transfers`, `/stock-counts`, `/purchases`, `/suppliers`                  |
| Maliyyə          | `/finance`, `/payments`, `/invoices`, `/fiscal-receipts`, `/cash-desks`, `/technician-settlements`, `/partner-commissions`, `/costing-methods`, `/tax-settings` |
| Kontent/təşkilat | notification, reviews, CMS, branches, warehouse groups, zones, settings, integrations və audit logs                                                             |
| Hesabat          | `/reports`, `/kpi-targets`                                                                                                                                      |

Route dəyişikliklərinin əsas mənbə faylları `packages/ui` daxilindəki route registry-lərdir. Say və əhatə dəyişəndə repository auditini və bu səhifəni birlikdə yeniləyin.
