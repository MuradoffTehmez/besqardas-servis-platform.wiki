# Configuration

`.env.example` faylını əsas götürün. Real sirrlər `.env.local` və ya deployment secret manager-də saxlanmalıdır.

| Dəyişən                       | Təyinat                                       | Lokal defolt            |
| ----------------------------- | --------------------------------------------- | ----------------------- |
| `MOCK_API_URL`                | Server-side Mock API                          | `http://127.0.0.1:4000` |
| `API_URL`                     | `MOCK_API_URL` yoxdursa alternativ server API | `http://127.0.0.1:4000` |
| `NEXT_PUBLIC_SITE_URL`        | canonical, Open Graph, sitemap, robots bazası | `http://localhost:3000` |
| `NEXT_PUBLIC_WEB_URL`         | Admin-dən web-ə keçid                         | `http://localhost:3000` |
| `NEXT_PUBLIC_ADMIN_URL`       | Web-dən admin-ə keçid                         | `http://localhost:3001` |
| `MOCK_AUTOSTART`              | Dev mock prosesini avtomatik başlatmaq        | `1`                     |
| `NEXT_PUBLIC_HIDE_MOCK_PANEL` | Demo idarəetmə panelini gizlətmək             | `0`                     |
| `E2E_WEB_URL`                 | Playwright web base URL                       | `http://localhost:3000` |
| `E2E_ADMIN_URL`               | Playwright admin base URL                     | `http://localhost:3001` |
| `E2E_API_URL`                 | Playwright API URL                            | `http://127.0.0.1:4000` |
| `PW_CHANNEL`                  | Lokal brauzer kanalı                          | bundled Chromium        |

## Qaydalar

- `NEXT_PUBLIC_*` dəyərləri browser bundle-a düşə bilər; sirr saxlamayın.
- Production canonical URL tam HTTPS origin olmalıdır.
- Xarici mock ayrıca işləyirsə `MOCK_AUTOSTART=0` təyin edin.
- Web/admin cross-link URL-ləri deploy origin-ləri ilə uyğun saxlayın.
- CI-da fərqli dəyər lazımdırsa repository/environment secret və variable istifadə edin.
