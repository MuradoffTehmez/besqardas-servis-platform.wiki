# Roles and Permissions

## Persona ailələri

- Public/anonymous
- `CUSTOMER`
- `TECHNICIAN` (müstəqil və STAFF variantları)
- `COURIER`
- `CORPORATE_CUSTOMER`
- `PARTNER`
- `WHOLESALE_CUSTOMER`
- Daxili operator, dispatcher, warehouse, sales, accountant, manager, admin və superadmin rolları

## Müdafiə qatları

1. Auth sessiyası personanı müəyyən edir.
2. App shell icazəsiz menyunu göstərmir.
3. Route guard uyğunsuz rol üçün login, mode selection və ya `/403` yönləndirilməsi edir.
4. Mock API endpoint səviyyəsində rol yoxlaması aparır.
5. UI action-ları resurs statusu və permission-a görə göstərilir.

Frontend menyusunun gizlədilməsi təhlükəsizlik nəzarəti deyil. Production backend hər request-də istifadəçi, tenant, rol, resurs sahiblik və action permission-u yenidən yoxlamalıdır.

## Xüsusi hallar

- Multi-role hesab login-dən sonra `/select-mode` seçə bilər.
- STAFF usta və müstəqil usta hesablaşma/nağd davranışında fərqlənir.
- Kuryer yalnız ona təyin edilmiş tapşırıq və həmin statusda icazəli action-ları görməlidir.
- B2B istifadəçisi yalnız öz şirkətinin obyekt, cihaz, istifadəçi, sifariş və sənədlərinə çıxmalıdır.
- Admin permission matrisi route görünüşünə və əməliyyat düymələrinə birlikdə tətbiq olunmalıdır.

## Test checklist-i

- İcazəsiz persona route-a daxil ola bilmir.
- Bir tenant digər tenantın ID-sini dəyişməklə məlumat ala bilmir.
- Menyuda gizli olan endpoint birbaşa request-lə də bloklanır.
- Action status keçidinə uyğun deyilən zaman `4xx` qaytarır.
- Auth, mode və logout keçidləri browser context-ləri arasında sızmır.
