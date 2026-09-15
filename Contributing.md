# Contributing

## Branch prefiksləri

- `feat/` — yeni funksiya
- `fix/` — xəta düzəlişi
- `docs/` — sənədləşmə
- `test/` — test əhatəsi
- `refactor/` — davranışı dəyişməyən yenidənqurma
- `chore/` — alət, dependency və CI

## PR minimumu

- problem, əhatə və bağlı issue/PRD bölməsi;
- qəbul meyarları və istifadəçi davranışı;
- texniki yanaşma, risk və rollback;
- lokal yoxlama nəticələri;
- UI dəyişikliyi üçün desktop/mobil və a11y sübutu;
- API/route dəyişirsə schema, mock, test və sənəd yeniləməsi;
- istifadəçi görünən dəyişiklik üçün `CHANGELOG.md` qeydi.

## Review sırası

1. Təhlükəsizlik və tenant/data izolyasiyası
2. Correctness və edge case-lər
3. API müqaviləsi və geriyə uyğunluq
4. Əlçatanlıq, lokalizasiya və responsive davranış
5. Performans və maintainability
6. Sənədlərin aktuallığı

CI yaşıl və review tamamlanmadan merge etməyin. Təhlükəsizlik boşluğunu public issue-da paylaşmayın. Tam qaydalar repository `CONTRIBUTING.md` faylındadır.
