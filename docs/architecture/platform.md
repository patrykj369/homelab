# Architektura platformy

[← HomeLab](../../README.md) · [Roadmap](../../ROADMAP.md)

## Cel

HomeLab to prywatna, dwuhostowa platforma inżynierska służąca do rozwijania kompetencji DevOps, Cloud, DevSecOps, SRE i Platform Engineering oraz do rzeczywistej automatyzacji infrastruktury, budowania, testowania, wydawania, wdrażania i utrzymania własnych aplikacji.

Pierwsze projekty: Ceremoniale, Aftory oraz kolejne aplikacje. Aftory jest platformą zarządzania wydaniami i bezpieczeństwem oprogramowania producentów instalowanego w niezależnych środowiskach on-premises. HomeLab ma także umożliwiać symulowanie takich środowisk. Usługi domowe nie determinują architektury; Immich może zostać dodany opcjonalnie.

## Zasady projektowe

- Dwa fizyczne hosty o rozdzielonych rolach: zarządzanie oraz wykonywanie obciążeń.
- Automatyzacja przed ręczną administracją; konfiguracja deklaratywna i wersjonowana w Git.
- Kubernetes jest docelową podstawową platformą uruchomieniową HomeLab; wdrażamy go od początku właściwego etapu delivery, a nie jako opcjonalny dodatek. Helm i Argo CD stanowią standard wdrożeń. Docker Compose pozostaje narzędziem lokalnego developmentu i kompatybilności.
- Każde narzędzie ma konkretną odpowiedzialność; unikamy dublowania funkcji i nieuzasadnionej złożoności.
- Izolacja CI, środowisk testowych, dostępu produkcyjnego i ewentualnych danych prywatnych.
- Produkcja pozostaje niezależna od dostępności domowej infrastruktury; brak deklaracji HA przy dwóch hostach.
- Dobór zasobów, platformy wirtualizacji i szczegółowej topologii po zakupie i pomiarach. Wybrane modele i podstawowe parametry sprzętu dokumentujemy w sekcji architektury fizycznej; nie publikujemy rzeczywistych adresów IP, nazw hostów ani danych dostępowych.

## Architektura logiczna

![HomeLab — architektura logiczna platformy Cloud Native Software Delivery](homelab-overview.svg)

[Otwórz diagram SVG w pełnym rozmiarze](homelab-overview.svg)

Schemat pokazuje odpowiedzialności, nie fizyczne połączenia ani gotowe reguły dostępu.

| Warstwa | Planowane rozwiązania | Odpowiedzialność |
|---|---|---|
| Management | Debian (zainstalowany), Jenkins Controller, Ansible, Terraform/OpenTofu | Orkiestracja, konfiguracja, provisioning |
| Compute | Proxmox VE (zainstalowany), Linux VM, Jenkins Agent, Docker/BuildKit | Izolowane buildy, testy i środowiska aplikacji |
| Delivery | GitHub, GHCR, Helm, Argo CD | Wersjonowane artefakty, deklaratywne wdrożenia i promocja wydań |
| Runtime | Kubernetes (preferowane K3s), Ingress, Service, PVC | Podstawowe środowisko uruchamiania aplikacji i testów |
| Security | Trivy, Semgrep, Gitleaks, SBOM, Cosign, OWASP ZAP | Kontrola kodu, zależności, obrazów i wydań |
| Operations | Prometheus, Grafana, Uptime Kuma, opcjonalnie Loki/Alloy | Metryki, dostępność, alerty i logi |
| Access | Cloudflare Tunnel, Cloudflare Access, Tailscale, MikroTik Back To Home (planowane), SSH, TLS, firewall | Publiczne aplikacje i odseparowany prywatny dostęp administracyjny |
| Recovery | Restic, pg_dump, niezależny magazyn kopii HomeLab | Szyfrowane kopie, retencja i testy odtwarzania |
| Development / compatibility | Docker Compose | Lokalne uruchamianie, testy integracyjne i środowiska odbiorców niewykorzystujące Kubernetes |

Wybory narzędzi są propozycją architektoniczną, a nie potwierdzoną implementacją. Terraform i Ansible mają rozdzielone zakresy: tworzenie zasobów i konfiguracja systemów. Jenkins Controller nie wykonuje buildów (zero executorów). Agent nie otrzymuje nieograniczonego dostępu do hosta ani sekretów produkcyjnych.

## Zastosowania

**Ceremoniale:** pierwszy projekt referencyjny dla CI/CD i K3s TEST. Szczegóły architektury i produkcji w repozytorium aplikacji. Wyłącznie dane syntetyczne lub właściwie zanonimizowane w TEST.

**Aftory:** testy wydawania i instalacji różnych wersji aplikacji w niezależnych symulowanych środowiskach odbiorców, raportowania wersji, podatności, rozbieżności, aktualizacji i awarii. HomeLab jest środowiskiem testowym produktu, nie narzuca mu odpowiedzialności za wykonywanie aktualizacji.

**Kolejne projekty:** współdzielone szablony CI/CD, standardy wdrożeniowe, monitorowanie, bezpieczeństwo i dokumentacja operacyjna.

## Hosty HomeLab i granice odpowiedzialności

| Zasób | Platforma i rola | Planowane usługi |
|---|---|---|
| Dell OptiPlex 3040 Micro (i5-6500T, 16 GB RAM; Samsung PM851 SATA 128 GB; podstawowa diagnostyka i hardening) | Debian 13 (zainstalowany), Restic (lokalny), Docker (planowany); management poza K3s | Jenkins Controller (0 executorów), Ansible, Tailscale, opcjonalny router podsieci administracyjnej, Uptime Kuma, obsługa kopii i alertów |
| Dell OptiPlex 5080 Micro (i5-10500T, 32 GB RAM, 256 GB NVMe) | Proxmox VE 9.3.1 (zainstalowany); compute | Izolowane VM dla Jenkins Agent / BuildKit / Trivy oraz K3s DEV/TEST, lokalne Argo CD, testowe bazy, Prometheus/Grafana; opcjonalny GitHub Runner tylko dla uzasadnionych zadań |

Dokładne budżety vCPU, RAM, dysków, VM, namespace i limity podów ustalimy po diagnostyce sprzętu oraz pomiarach. Ciężkie buildy nie działają na hoście zarządzającym. Dysk SATA Crucial BX500 480 GB został skonfigurowany jako `backup-local` (ext4, około 435 GiB dostępne po optymalizacji). Montowanie po restarcie potwierdzono. Na compute wdrożono lokalny backup konfiguracji; test odtworzenia i harmonogram VM/CT pozostają do realizacji. Management ma odrębne lokalne repozytorium Restic z testem odtworzenia wybranych plików; po montażu szafy dodatkowa niezależna kopia na dysku compute. Oba rozwiązania wymagają dalszego odbioru. [Runbook management](../runbooks/2026-12-23-debian-hardening-backup.md).

HomeLab jest współdzieloną platformą, nie repozytorium architektury aplikacji. Dedykowane serwery PROD, runtime, topologie aplikacji, ich limity, SLO i polityki danych należą do repozytoriów aplikacji. Docelowo HomeLab udostępnia CI, TEST, prywatny dostęp administracyjny, monitoring i niezależny magazyn kopii poprzez uzgodnione interfejsy. Produkcja nie zależy od dostępności domu. Szczegóły: [ADR — granice odpowiedzialności](../adr/2026-12-08-platform-boundaries.md).
