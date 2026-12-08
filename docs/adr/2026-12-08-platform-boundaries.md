# ADR — Granice HomeLab i aplikacji
Data: 2026-12-08. Status: decyzja dokumentacyjna; konfiguracje do wykonania.

HomeLab to współdzielona platforma engineeringowa. Repozytorium nie określa topologii aplikacji ani dedykowanych VPS produkcyjnych.

| Zakres | Właściciel |
| --- | --- |
| Sprzęt domowy, Proxmox, VM, K3s TEST, Argo CD TEST, sieć, monitoring i backup storage | HomeLab |
| Jenkins Controller/Agent, wspólne szablony CI, bezpieczeństwo platformy | HomeLab |
| Kod, testy, przenośne charty, migracje, skalowanie i wymagania aplikacji | Repozytorium aplikacji |
| Dedykowany VPS PROD, jego IaC/bootstrap, ingress, Argo CD PROD, zasoby i utrzymanie | Repozytorium aplikacji |
| Konfiguracja TEST/PROD danej aplikacji: wartości Helm, wersje obrazów, Argo Applications i SealedSecret | Prywatny GitOps aplikacji (początkowo możliwy katalog w repo aplikacji) |
| Backup: magazyn, odbiór i monitoring kopii | HomeLab |
| Backup: zakres danych, harmonogram, retencja, RPO/RTO, odtwarzanie i wymagania prawne | Repozytorium aplikacji |

Nie zarządzamy tym samym zasobem w dwóch repozytoriach. Produkcja działa i synchronizuje się niezależnie od HomeLab. Zatwierdzony PR w prywatnym GitOps promuje te same digesty. Jenkins nie ma kluczy ani uprawnień administracyjnych PROD. Aplikacje otrzymują namespace i kontrakt platformy, nie zmieniają architektury HomeLab.

Ceremoniale jest projektem referencyjnym; szczegóły architektury, dedykowanego VPS, backupu i sekretów utrzymuje jego repozytorium (prywatne, docs/KUBERNETES.md i docs/DEPLOYMENT.md). Aftory i kolejne projekty są traktowane analogicznie. Osobne repozytorium GitOps może zostać wydzielone przy potrzebie niezależnych uprawnień; nie jest wymagane na starcie.

Bitwarden jest zatwierdzonym menedżerem haseł administratora; zachowujemy niezależną szyfrowaną kopię materiałów odzyskiwania. Pozostałe standardy: [secrets ADR](2026-12-08-secrets-management.md), [delivery i backup](2026-12-08-ci-cd-backup.md).
