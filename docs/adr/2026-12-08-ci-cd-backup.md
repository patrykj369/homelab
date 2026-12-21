# ADR — CI/CD i backupy HomeLab / VPS
Data: 2026-12-08. Status: zaakceptowana decyzja projektowa, nie wdrożenie.

## CI/CD
Jenkins CI wyłącznie w HomeLab: Controller (Fujitsu, zero executorów), izolowany Agent (Dell), testy, skany, publikacja obrazów GHCR, propozycja zmiany GitOps. Argo CD TEST w HomeLab oraz niezależne Argo CD w klastrach produkcyjnych aplikacji, każde zarządza własnym K3s. TEST automatyczna synchronizacja, PROD po zatwierdzonym PR chronionej konfiguracji; promocja tych samych digestów. Jenkins nie posiada kubeconfig ani sekretów aplikacji PROD. Awaria HomeLab nie blokuje działania i synchronizacji PROD. Polityka workflow i odbiór infrastruktury produkcyjnej należą do aplikacji. Przed produkcją zweryfikować kolejność backupu, migracji i wdrożenia w Argo CD (w tym hooki Helm/PreSync).

## Backup i retencja
HomeLab utrzymuje kopie własnej konfiguracji, VM i Jenkins oraz niezależny magazyn kopii aplikacji. Standard: szyfrowane repozytoria Restic, pg_dump dla PostgreSQL, ograniczony transfer inicjowany z HomeLab, brak praw źródłowego VPS do usuwania niezależnej kopii. Monitorować błędy i wiek kopii, ponawiać transfer, zapewnić izolowane środowisko odtwarzania. Każda aplikacja definiuje zakres danych, częstotliwość, retencję, RPO/RTO i wymagania prawne we własnym repozytorium. Dotychczas przyjęta polityka Ceremoniale została przeniesiona do docs/DEPLOYMENT.md w repozytorium aplikacji. Polityka kopii infrastruktury HomeLab wymaga osobnego ustalenia.

## Konsekwencje
Brak zależności wykonawczej PROD od domowego Jenkins, VPN ani magazynu sekretów. Niezależne instancje Argo CD wymagają własnego budżetu zasobów. Brak HA na pojedynczym węźle. Szczegóły: [CI/CD i Kubernetes](../architecture/delivery.md) oraz [bezpieczeństwo i DR](../architecture/security-recovery.md). Model zarządzania sekretami został zatwierdzony w [ADR — Secrets Management](2026-12-08-secrets-management.md); implementacja i odbiór pozostają otwarte.

## Uzupełnienie 2026-12-10 — kontrakt backupu z zewnętrznego VPS

Dla pierwszej aplikacji uzyskano deklarację dostawcy o obsłudze K3s i dodatkowego wolnego sieciowego magazynu, odrębnego od dysku systemowego. Nie zakładamy, że kopia VPS obejmuje dodatkowy magazyn. Aplikacja używa go tylko do backupów, kontroluje rzeczywiste montowanie przed zapisem i sygnalizuje brak mountu/pojemności. HomeLab odbiera wyłącznie szyfrowane kopie przez ograniczony dostęp Tailscale, inicjuje transfer, monitoruje wiek i integralność kopii oraz ponawia nieudane pobrania. Awaria domu nie blokuje kopii VPS; VPS nie ma uprawnień do usuwania kopii domowych. Test wydajności i pełne odtworzenie muszą potwierdzić cele aplikacji. To ustalenie projektowe na podstawie deklaracji dostawcy, nie wykonane testy. Szczegółowe parametry dostawcy, konfiguracja jego dysku i procedura odbioru pozostają w prywatnym repozytorium Ceremoniale zgodnie z granicami odpowiedzialności.

## Uzupełnienie 2026-12-20 — lokalny backup konfiguracji hypervisora

Wdrożono kopię konfiguracji hosta compute na drugim SSD: spójny snapshot SQLite, archiwum tar.gz, SHA-256, dostęp wyłącznie root, codzienny timer 03:00 i retencja 30 dni. Alert błędu wysyłany przez już skonfigurowany mechanizm SMTP. Jest to lokalna kopia konfiguracyjna, nie niezależny DR, nie jest szyfrowana. Docelowy standard Restic dla kopii poza hostem pozostaje bez zmian. Test odtworzenia, pierwszy cykl automatyczny oraz alert wieku kopii pozostają otwarte. Szczegóły: [runbook](../runbooks/2026-12-20-proxmox-hardening.md). Zmiana sprzętowa: Dell 3040 zastępuje pierwotnie planowane Fujitsu; role CI bez zmian.
