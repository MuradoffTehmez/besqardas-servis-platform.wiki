# Getting Started

## Tələblər

- Git
- Node.js `22` (`.nvmrc`)
- Corepack
- pnpm `10.34.5` (`package.json#packageManager`)

## Quraşdırma

```bash
git clone https://github.com/MuradoffTehmez/besqardas-servis-platform.git
cd besqardas-servis-platform
corepack enable
pnpm install --frozen-lockfile
pnpm dev
```

Servislər:

| Servis        | Ünvan                              | Təyinat                                |
| ------------- | ---------------------------------- | -------------------------------------- |
| Web           | `http://localhost:3000/az`         | Public sayt və xarici rol portalları   |
| Admin         | `http://localhost:3001/az`         | Daxili CRM/ERP                         |
| Mock API      | `http://localhost:4000/api/health` | Phase 1 HTTP API                       |
| Demo xəritəsi | `http://localhost:3000/az/demo`    | Modullara və persona girişlərinə keçid |

Yalnız lazım olan hissəni başlatmaq üçün:

```bash
pnpm dev:web
pnpm dev:admin
pnpm mock
```

## Demo hesabları

Ümumi şifrə `Demo1234!`, OTP/2FA kodu `123456`-dır. Bunlar yalnız lokal sintetik demo credential-larıdır.

| Persona         | Login               | Başlanğıc sahə |
| --------------- | ------------------- | -------------- |
| Premium müştəri | `aysel@demo.az`     | `/account`     |
| Basic müştəri   | `rashad@demo.az`    | `/account`     |
| Müstəqil usta   | `elvin@demo.az`     | `/technician`  |
| STAFF usta      | `kamran@demo.az`    | `/technician`  |
| Multi-role      | `nicat@demo.az`     | `/select-mode` |
| Kuryer          | `+994553334455`     | `/courier`     |
| Korporativ      | `corporate@demo.az` | `/corporate`   |
| Partner         | `partner@demo.az`   | `/partner`     |
| Topdan          | `wholesale@demo.az` | `/wholesale`   |
| Admin           | `admin@demo.az`     | Admin tətbiqi  |

Digər daxili hesablar: `operator@demo.az`, `dispatcher@demo.az`, `warehouse@demo.az`, `sales@demo.az`, `accountant@demo.az`, `manager@demo.az`, `superadmin@demo.az`.

## İlk yoxlama

```bash
pnpm lint
pnpm typecheck
node scripts/check-i18n.mjs
pnpm test
pnpm build
```

Brauzer testləri üçün əvvəlcə Chromium quraşdırın:

```bash
pnpm exec playwright install --with-deps chromium
pnpm test:e2e
```

Windows-da mövcud Chrome ilə: `$env:PW_CHANNEL = "chrome"; pnpm test:e2e`.
