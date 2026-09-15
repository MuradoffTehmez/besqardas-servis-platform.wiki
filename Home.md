# Beş Qardaş Servis Platforması Wiki

Bu Wiki `besqardas-servis-platform` repozitoriyasının texniki istinad mərkəzidir. Layihə texniki servis, e-ticarət, müştəri cihazları, usta və kuryer əməliyyatları, B2B portalları, anbar, satış və maliyyə proseslərini bir Next.js monoreposunda nümayiş etdirən Phase 1 frontend demo-dur.

> Cari versiya: `0.3.1`. Mock API real autentifikasiya, məlumat davamlılığı və production təhlükəsizlik sərhədi deyil.

## Haradan başlamaq lazımdır?

- Yeni developer: [[Getting Started]] → [[Development Guide]] → [[Testing and Quality]]
- Arxitektura və paket sərhədləri: [[Architecture]]
- Bütün tətbiq sahələri və 205 route: [[Applications and Routes]]
- Persona, rol və icazələr: [[Roles and Permissions]]
- API müqaviləsi və demo backend: [[API and Mock Backend]]
- Mühit dəyişənləri: [[Configuration]]
- CI, release və production keçidi: [[Deployment and Releases]]
- Təhlükəsizlik sərhədləri: [[Security]]
- Tipik nasazlıqlar: [[Operations and Troubleshooting]]
- PR və contribution qaydaları: [[Contributing]]

## Əsas prinsiplər

1. UI qiymət, ƏDV, endirim, stok, slot, RBAC və entitlement qərarı vermir; API cavabını göstərir.
2. UI seed fayllarını birbaşa import etmir; demo məlumatı HTTP Mock API vasitəsilə gəlir.
3. Zod sxemləri API sərhədidir; ortaq TypeScript tipləri və client həmin müqavilə ilə sinxron qalır.
4. Public məzmun SSR, canonical, `hreflang`, sitemap və strukturlaşdırılmış data ilə hazırlanır.
5. Qorunan ekranlar `noindex`-dir; route və menyu görünüşü rola görə süzülür.
6. Real təhlükəsizlik nəzarəti frontend guard deyil, production backend məsuliyyətidir.

## Repository sənədləri

- [README](https://github.com/MuradoffTehmez/besqardas-servis-platform#readme)
- [PRD](https://github.com/MuradoffTehmez/besqardas-servis-platform/blob/main/docs/PRD.md)
- [Demo əhatəsi](https://github.com/MuradoffTehmez/besqardas-servis-platform/blob/main/docs/DEMO.md)
- [Layihə auditi](https://github.com/MuradoffTehmez/besqardas-servis-platform/blob/main/docs/PROJECT_AUDIT.md)
- [Dəyişiklik tarixçəsi](https://github.com/MuradoffTehmez/besqardas-servis-platform/blob/main/CHANGELOG.md)

Wiki uzunömürlü texniki izah üçündür; kodla birlikdə dəyişməli sənədlərin əsas nüsxəsi repozitoriyada saxlanılır.
