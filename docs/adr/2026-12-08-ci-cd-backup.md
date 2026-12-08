# ADR — CI/CD i backupy HomeLab / VPS
Data: 2026-12-08. Status: zaakceptowana decyzja projektowa, nie wdrożenie.

## CI/CD
Jenkins CI wyłącznie w HomeLab: Controller (Fujitsu, zero executorów), izolowany Agent (Dell), testy, skany, publikacja obrazów GHCR, propozycja zmiany GitOps. Dwie niezależne instancje Argo CD: TEST w HomeLab i PROD na VPS (non-HA), każda zarządza własnym K3s. TEST automatyczna synchronizacja, PROD po zatwierdzonym PR chronionej konfiguracji; promocja tych samych digestów. Jenkins nie posiada kubeconfig ani sekretów aplikacji PROD. Awaria HomeLab nie blokuje działania i synchronizacji PROD. Nie przywracamy płatnych workflow GitHub Actions w repozytorium aplikacji. Zgodność K3s i zużycie zasobów VPS wymagają weryfikacji. Przed produkcją zweryfikować kolejność backupu, migracji i wdrożenia w Argo CD (w tym hooki Helm/PreSync).

## Backup i retencja
pg_dump + szyfrowane repozytoria Restic. Co godzinę i przed migracją; spójna kopia PostgreSQL, załączników, kluczy Data Protection, konfiguracji i materiałów odzyskiwania sekretów. Osobno kopie konfiguracji hostów, VM i Jenkins. Dodatkowy magazyn VPS oraz niezależny magazyn HomeLab (preferowane pobieranie z HomeLab z ograniczonymi uprawnieniami; VPS nie ma praw usuwania niezależnej kopii). Alerty przy nieudanym backupie, transferze lub przekroczeniu wieku kopii. Retencja: 24 godzinowe, 7 dziennych, 4 tygodniowe, 6 miesięcznych; reguły mogą się pokrywać, forget/prune kontrolowane. Cele RPO <= 1 h, RTO <= 4 h, test odtworzenia co miesiąc w izolowanym środowisku. Cele wymagają pomiaru; retencja kopii nie zastępuje polityki retencji danych osobowych. Nie przenosimy danych PROD do zwykłego TEST. Warunki magazynu VPS i dysk backupowy HomeLab wymagają potwierdzenia.

## Konsekwencje
Brak zależności wykonawczej PROD od domowego Jenkins, VPN ani magazynu sekretów. Dodatkowe zużycie zasobów dwóch instancji Argo CD. Brak HA na pojedynczym węźle. Szczegóły: [README](../../README.md). Model zarządzania sekretami został zatwierdzony w [ADR — Secrets Management](2026-12-08-secrets-management.md); implementacja i odbiór pozostają otwarte.
