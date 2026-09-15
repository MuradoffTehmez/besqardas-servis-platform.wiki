# Operations and Troubleshooting

## Port artıq istifadə olunur

Web `3000`, admin `3001`, Mock API `4000` istifadə edir. Eyni servis ayrıca başladılıbsa dublikat prosesi dayandırın və ya xarici mock üçün `MOCK_AUTOSTART=0` təyin edin.

## API health işləmir

1. `pnpm mock` başladın.
2. `http://127.0.0.1:4000/api/health` yoxlayın.
3. `MOCK_API_URL`, `API_URL` və `E2E_API_URL` dəyərlərini müqayisə edin.
4. Restart-dan sonra demo state-in sıfırlanmasının gözlənilən olduğunu nəzərə alın.

## Playwright brauzeri tapmır

```bash
pnpm exec playwright install --with-deps chromium
```

Windows-da sistem Chrome istifadə etmək üçün:

```powershell
$env:PW_CHANNEL = "chrome"
pnpm test:e2e
```

## E2E locator timeout-u

- Faktiki accessible name-i trace və ya role locator ilə yoxlayın.
- Locale copy-sinə tam mətn uyğunluğu tələb etməyin.
- Cookie banner və auth state-i helper-də deterministik hazırlayın.
- Xətanı `.catch()` ilə udmayın; ilk action-da fail etməsinə icazə verin.

## i18n yoxlaması dayanır

Yeni açarı AZ/RU/EN mesaj fayllarının hamısına əlavə edin, sonra `node scripts/check-i18n.mjs` işlədin.

## Dependency Review “not supported” deyir

Repository Settings → Security and quality → Advanced Security bölməsində Dependency Graph və Dependabot alerts aktiv olmalıdır. Aktivləşdirmədən sonra PR branch-i `main` ilə yeniləyib check-i yenidən başladın.

## CI diaqnostikası

```bash
gh run list --limit 10
gh run view <run-id> --log-failed
gh pr checks <pr-number>
```

Əvvəl ən erkən uğursuz step-i düzəldin; sonrakı cancel/skipped addımlar əsas səbəb olmaya bilər.
