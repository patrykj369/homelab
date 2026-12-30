# HomeLab — Software Delivery & Infrastructure Automation

**Praktyczna platforma DevOps, DevSecOps i Platform Engineering, budowana na dwóch fizycznych hostach.**

[Architektura](docs/architecture/platform.md) · [Roadmap](ROADMAP.md) · [Dokumentacja techniczna](docs/README.md)

HomeLab to rozwijane etapami środowisko do automatyzacji infrastruktury, CI/CD oraz bezpiecznego dostarczania i utrzymania własnych aplikacji. Łączy administrację Linux, wirtualizację, sieci, Infrastructure as Code, Kubernetes, GitOps, bezpieczeństwo i Disaster Recovery. Celem jest powtarzalny proces od commita do wdrożenia, a nie samo zainstalowanie narzędzi.

## Architektura

[![HomeLab — architektura logiczna platformy](docs/architecture/homelab-overview.svg)](docs/architecture/homelab-overview.svg)

Diagram pokazuje **architekturę docelową**, nie listę już działających usług. Management i compute mają odrębne role; produkcyjne środowiska aplikacji pozostają niezależne od infrastruktury domowej.

| Rola | Sprzęt | System i stan |
|---|---|---|
| Management | Dell OptiPlex 3040 Micro · i5-6500T · 16 GB RAM · SSD 128 GB | Debian 13 — podstawowy hardening, monitoring, szyfrowany backup konfiguracji |
| Compute | Dell OptiPlex 5080 Micro · i5-10500T · 32 GB RAM · NVMe 256 GB + SATA SSD 480 GB | Proxmox VE 9.3.1 — podstawowy hardening, monitoring dysków i lokalny backup konfiguracji |
| Network | MikroTik hAP ax² · D-Link DGS-1100-08V2 · RACK 10″ 9U | MikroTik przejął rolę głównego routera; podstawowy odbiór łączności zakończony |

Łącznie: **10 rdzeni, 16 wątków, 48 GB RAM**. [Sprzęt i wizualizacje szafy RACK](docs/architecture/hardware.md) · [Topologia sieci](docs/architecture/network.md).

## Postęp — 2026-12-30

| Obszar | Status |
|---|---|
| Fundament compute | Proxmox zainstalowany, dostęp administracyjny i podstawowe zabezpieczenia zweryfikowane |
| Fundament management | 16 GB RAM, SSH ED25519, nftables, SMART/TRIM, aktualizacje bezpieczeństwa i alerty; podstawowy odbiór lokalny pozytywny |
| Backup konfiguracji management | Restic, szyfrowanie, retencja, timer i test odtworzenia wybranych plików; niezależna kopia do wykonania |
| Backup konfiguracji compute | Lokalna kopia, kontrola integralności i alert e-mail przetestowane; odtworzenie i niezależna kopia do wykonania |
| Sieć i dostęp zdalny | Migracja routera, testy LAN/Wi-Fi i kopie konfiguracji zakończone; segmentacja, VPN i pełny odbiór fizyczny otwarte |
| Infrastructure as Code, CI/CD, K3s, GitOps | Zaplanowane — wdrożenia po odbiorze fundamentów |

**Ostatnia aktualizacja:** MikroTik hAP ax² zastąpił dotychczasowy router z zachowaniem adresacji klientów. Zweryfikowano łączność przewodową i Wi-Fi oraz odzyskanie konfiguracji z kopii przedmigracyjnej; wykonano kopie końcowe. [Runbook migracji](docs/runbooks/2026-12-30-mikrotik-cutover.md). Wcześniejszy [odbiór management](docs/runbooks/2026-12-23-debian-hardening-backup.md) pozostaje aktualny; pełny odbiór infrastruktury, niezależne kopie i dalsze testy nadal otwarte.

## Docelowy stack

| Obszar | Technologie i praktyki |
|---|---|
| Infrastructure | Debian, Proxmox VE, Ansible, Terraform/OpenTofu |
| CI & Release Engineering | Jenkins, BuildKit, GitHub, GHCR, wersjonowane artefakty |
| Cloud Native & GitOps | K3s, Helm, Argo CD, promocja tego samego digestu |
| DevSecOps | Trivy, Semgrep, Gitleaks, SBOM, Cosign, OWASP ZAP |
| Observability | Prometheus, Grafana, Uptime Kuma, alerty |
| Security & Recovery | SSH, TOTP, firewall, Tailscale, Cloudflare Tunnel, Sealed Secrets, SOPS/age, Restic |

Pierwszy scenariusz referencyjny: CI i środowisko TEST dla Ceremoniale oraz niezależny VPS PROD. W późniejszym etapie Aftory posłuży do weryfikacji scenariuszy release engineering i symulacji instalacji on-premises. Szczegóły: [model dostarczania](docs/architecture/delivery.md).

## Dokumentacja

| Dokument | Zakres |
|---|---|
| [Architektura platformy](docs/architecture/platform.md) | Cele, role hostów, granice odpowiedzialności |
| [Sprzęt i RACK](docs/architecture/hardware.md) | Inwentaryzacja, storage, diagramy przodu i tyłu szafy |
| [Sieć](docs/architecture/network.md) | Topologia, okablowanie, dostęp i VPN |
| [CI/CD i Kubernetes](docs/architecture/delivery.md) | Pipeline, GitOps, środowiska i promocja wydań |
| [Security i Disaster Recovery](docs/architecture/security-recovery.md) | Sekrety, backup, retencja, odtwarzanie |
| [Runbooki i ADR](docs/README.md) | Procedury, wyniki testów i uzasadnienia decyzji |
| [Backup management (Restic)](backup/management-config/README.md) | Szablony skryptów, timer, retencja i odtwarzanie |
| [Kod backupu hosta](backup/host-config/README.md) | Skrypt, jednostki systemd, instrukcja i ograniczenia |
| [Roadmap](ROADMAP.md) | Status etapów, checklisty i kryteria odbioru |

## Założenia bezpieczeństwa

Repozytorium jest publicznym portfolio technicznym, nie prywatnym inventory ani kopią konfiguracji produkcyjnej. Rzeczywista adresacja, nazwy i identyfikatory prywatnych urządzeń, poświadczenia, klucze, dane użytkowników oraz surowe logi nie są publikowane. Panele administracyjne pozostają prywatne. Nie deklarujemy HA ani Disaster Recovery bez testów odtworzenia.

