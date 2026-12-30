# Dokumentacja HomeLab

[← HomeLab](../README.md) · [Roadmap](../ROADMAP.md)

## Architektura

- [Platforma i role hostów](architecture/platform.md)
- [Sprzęt, szafa RACK i stan hypervisora](architecture/hardware.md)
- [Sieć, porty, VPN i dostęp](architecture/network.md)
- [CI/CD, Kubernetes i GitOps](architecture/delivery.md)
- [Bezpieczeństwo, backup i DR](architecture/security-recovery.md)

## Runbooki i implementacja

- [2026-12-15 — Proxmox foundation](runbooks/2026-12-15-proxmox-foundation.md)
- [2026-12-20 — Proxmox hardening i backup](runbooks/2026-12-20-proxmox-hardening.md)
- [2026-12-21 — Debian foundation](runbooks/2026-12-21-debian-foundation.md)
- [2026-12-22–23 — Debian hardening, monitoring i backup](runbooks/2026-12-23-debian-hardening-backup.md)
- [2026-12-30 — MikroTik: migracja sieci i kopie konfiguracji](runbooks/2026-12-30-mikrotik-cutover.md)
- [Restic — backup management](../backup/management-config/README.md)
- [Kod i jednostki systemd backupu hosta](../backup/host-config/README.md)

## Architecture Decision Records

- [Granice HomeLab i aplikacji](adr/2026-12-08-platform-boundaries.md)
- [CI/CD i backupy](adr/2026-12-08-ci-cd-backup.md)
- [Zarządzanie sekretami](adr/2026-12-08-secrets-management.md)

## Docelowa organizacja repozytorium

README jest punktem wejścia i opisem koncepcji. Przyjęta struktura docelowa (2026-12-08):

```text
homelab/
├── README.md
├── ROADMAP.md
├── docs/
│   ├── architecture/   # architektura, SVG, budżety zasobów
│   ├── adr/            # decyzje i uzasadnienia
│   └── runbooks/       # operacje, awarie, odtwarzanie
├── ansible/            # konfiguracja hostów i systemów
├── terraform/          # provisioning VM i zasobów
├── kubernetes/         # konfiguracja klastrów K3s
├── helm/               # współdzielone charty platformy
├── gitops/             # Argo CD i usługi infrastrukturalne
├── jenkins/            # JCasC, agenci, szablony CI
├── compose/            # lokalne i kompatybilne środowiska
├── monitoring/         # Prometheus, Grafana, alerty
├── backup/             # skrypty, retencja i Disaster Recovery
└── security/           # hardening, polityki, skanowanie
```

Katalogi powstają wraz z rzeczywistymi plikami, bez pustych placeholderów. Szczegółowe przydziały zasobów zostaną opisane w docs/architecture po pomiarach. Konfiguracje aplikacji pozostają w ich repozytoriach lub wydzielonych repozytoriach GitOps.

Repozytorium jest publiczne. Nie zapisujemy sekretów, kluczy, tokenów, rzeczywistej adresacji, prywatnych danych, surowych logów ani stanów Terraform. Ustalenia zmieniamy poprzez commity lub PR; decyzje istotne architektonicznie dokumentujemy wraz z kontekstem i konsekwencjami.

## Otwarte decyzje

- Odbiór obu hostów i fizycznej sieci: podstawowa konfiguracja Dell 3040 i test 12 GiB z 16 GB RAM zakończone; do weryfikacji pełny test offline, Secure Boot, model 2FA, niezależny klient IPv4/IPv6, pierwszy planowy backup, rzeczywiste usuwanie starych snapshotów i niezależna zaszyfrowana kopia. Dla compute pozostają m.in. anomalia SMM, ocena MMIO/SMT, odtworzenie i test lokalnej konsoli. Dokładna alokacja CPU, RAM i dysków po odbiorze.
- Podstawowa migracja routera zakończona; odbiór fizyczny topologii, projekt segmentacji, szczegółowe ACL/grants i VPN; weryfikacja interfejsu odbioru kopii oraz test transferu i odtwarzania.
- Onboarding pierwszego projektu referencyjnego i weryfikacja wspólnych szablonów CI/CD.
- Dobór szczegółowej konfiguracji IaC, monitoringu, wersji narzędzi sekretów oraz procedur bootstrap/rotacji po weryfikacji wymagań.
- Zasady promocji wydań, testów akceptacyjnych, aktualizacji i rollbacku.
- Dobór topologii klastra, CNI, ingress, storage, polityk dostępu i budżetu zasobów po zakupie sprzętu; odbiór zaakceptowanego modelu zarządzania sekretami. Docelowo Kubernetes jest wymagany, ale liczba węzłów i konkretne komponenty nie są jeszcze przesądzone.

Poza zakresem początkowym: usługi smart home, rozbudowana prywatna chmura, deklarowanie HA i wdrożenie produkcyjne przed weryfikacją gotowości VPS i aplikacji. Immich pozostaje opcjonalny i wymaga niezależnej izolacji danych oraz backupu.
