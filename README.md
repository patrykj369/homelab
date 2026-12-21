# HomeLab — Software Delivery & Infrastructure Automation

**Praktyczna platforma DevOps, DevSecOps i Platform Engineering, budowana na dwóch fizycznych hostach.**

[Architektura](docs/architecture/platform.md) · [Roadmap](ROADMAP.md) · [Dokumentacja techniczna](docs/README.md)

HomeLab to rozwijane etapami środowisko do automatyzacji infrastruktury, CI/CD oraz bezpiecznego dostarczania i utrzymania własnych aplikacji. Łączy administrację Linux, wirtualizację, sieci, Infrastructure as Code, Kubernetes, GitOps, bezpieczeństwo i Disaster Recovery. Celem jest powtarzalny proces od commita do wdrożenia, a nie samo zainstalowanie narzędzi.

## Architektura

[![HomeLab — architektura logiczna platformy](docs/architecture/homelab-overview.svg)](docs/architecture/homelab-overview.svg)

Diagram pokazuje **architekturę docelową**, nie listę już działających usług. Management i compute mają odrębne role; produkcyjne środowiska aplikacji pozostają niezależne od infrastruktury domowej.

| Rola | Sprzęt | System i stan |
|---|---|---|
| Management | Dell OptiPlex 3040 Micro · i5-6500T · 12 GB RAM (docelowo 16 GB) · SSD 128 GB | Debian 13 — zainstalowany, sieć statyczna i SSH zweryfikowane; hardening w toku |
| Compute | Dell OptiPlex 5080 Micro · i5-10500T · 32 GB RAM · NVMe 256 GB + SATA SSD 480 GB | Proxmox VE 9.3.1 — podstawowy hardening, monitoring dysków i lokalny backup konfiguracji |
| Network | MikroTik hAP ax² · D-Link DGS-1100-08V2 · RACK 10″ 9U | Router dostarczony; migracja i odbiór sieci pozostają otwarte |

Łącznie: **10 rdzeni, 16 wątków, 44 GB RAM** (docelowo 48 GB). [Sprzęt i wizualizacje szafy RACK](docs/architecture/hardware.md) · [Topologia sieci](docs/architecture/network.md).

## Postęp — 2026-12-21

| Obszar | Status |
|---|---|
| Fundament compute | Proxmox zainstalowany, dostęp administracyjny i podstawowe zabezpieczenia zweryfikowane |
| Fundament management | Debian zainstalowany; statyczna sieć, DNS, APT, SSH i automatyczny start po powrocie zasilania sprawdzone |
| Backup konfiguracji compute | Lokalna kopia, kontrola integralności i alert e-mail przetestowane; odtworzenie i niezależna kopia do wykonania |
| Sieć i dostęp zdalny | Migracja routera, segmentacja i VPN przed odbiorem |
| Infrastructure as Code, CI/CD, K3s, GitOps | Zaplanowane — wdrożenia po odbiorze fundamentów |

**Ostatnia aktualizacja:** diagnostyka i instalacja Debian na hoście management, konfiguracja statycznej sieci, przywrócenie DNS, pomyślny test automatycznego startu po zaniku zasilania i dostawa MikroTika. [Runbook z 21 grudnia](docs/runbooks/2026-12-21-debian-foundation.md). Nie deklarujemy zakończenia całego etapu infrastruktury ani gotowości produkcyjnej.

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
| [Kod backupu hosta](backup/host-config/README.md) | Skrypt, jednostki systemd, instrukcja i ograniczenia |
| [Roadmap](ROADMAP.md) | Status etapów, checklisty i kryteria odbioru |

## Założenia bezpieczeństwa

Repozytorium jest publicznym portfolio technicznym, nie prywatnym inventory ani kopią konfiguracji produkcyjnej. Rzeczywista adresacja, nazwy i identyfikatory prywatnych urządzeń, poświadczenia, klucze, dane użytkowników oraz surowe logi nie są publikowane. Panele administracyjne pozostają prywatne. Nie deklarujemy HA ani Disaster Recovery bez testów odtworzenia.

