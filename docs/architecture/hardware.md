# Sprzęt i szafa RACK

[← HomeLab](../../README.md) · [Roadmap](../../ROADMAP.md)

## Architektura fizyczna — szafa RACK (plan docelowy)

Plan zaktualizowany 2026-12-20 po zmianie routera i hosta zarządzającego. Schematy oraz mapowanie portów przedstawiają docelowy układ, nie potwierdzony montaż.

| Widok od przodu | Widok od tyłu |
|---|---|
| [![HomeLab — RACK 10″ 9U, przód](homelab-rack-9u-front.svg)](homelab-rack-9u-front.svg) | [![HomeLab — RACK 10″ 9U, tył](homelab-rack-9u-rear.svg)](homelab-rack-9u-rear.svg) |

| Pozycja | Wyposażenie | Rola |
|---|---|---|
| 9U | Patch panel T-Line 10″ 1U, 12 miejsc: 8 keystone Alantec RJ45–RJ45 Cat 6 UTP, 4 zaślepki | Organizacja okablowania |
| 9U (tył) | Listwa zasilająca 4 × 230 V, gniazda skierowane do tyłu / na zewnątrz | Zasilanie czterech urządzeń |
| 8U | D-Link DGS-1100-08V2, 8 × 1 GbE | Łączność sieciowa |
| 7–6U | Wolna przestrzeń nad routerem | Wentylacja i rezerwa |
| 5U | MikroTik hAP ax² | Główny router LAN / WAN / Wi-Fi |
| 4U | Wolna przestrzeń | Wentylacja i serwis |
| 3U | Dell OptiPlex 5080 Micro, 32 GB RAM, 256 GB NVMe | Compute |
| 2–1U | Dell OptiPlex 3040 Micro, 16 GB RAM, na dolnej półce | Infrastructure / Management |

Aktualizacja układu 2026-12-14: patchpanel i PDU współdzielą 9U, ale znajdują się na przeciwnych stronach szafy. Złącza patchpanelu na widoku tylnym pokazano jako rzut pomocniczy za PDU, nie jako dodatkowy poziom. Zaślepka 4U jest opcjonalna (preferowana perforowana); na razie przestrzeń pozostaje otwarta. Dopasowanie półek i wtyczek oraz długości kabli należy zweryfikować podczas montażu.

## Stan sprzętu — 2026-12-30 (aktualizacja)

- Dell: i5-10500T, 2 × 16 GB SK Hynix DDR4 w Dual Channel, Samsung PM991a NVMe 256 GB (SMART 97%, 29°C, 1504 h, brak błędów integralności); zgłoszone pozytywne testy obciążeniowe do 60°C. Oryginalna kieszeń SATA 2,5″ jest obecna; dwie dodatkowe przeznaczone do zwrotu.
- Dodatkowy SSD Crucial BX500 480 GB (CT480BX500SSD1): SMART PASSED, 99% szacowanej żywotności, pełny test zakończony bez błędów; 36°C w końcowym odczycie. Skonfigurowano ext4 i dedykowany magazyn `backup-local`. Kopia na drugim dysku nie chroni przed utratą całego hosta.
- Dell: BIOS zaktualizowany i skonfigurowany; Proxmox VE 9.3.1, kernel 7.0.14-34-pve po aktualizacji, VT-x aktywne, 12 wątków, 31 GiB RAM widoczne w systemie. Łączność LAN, DNS, repozytoria APT, restart i automatyczny mount magazynu zweryfikowane. Test automatycznego startu po kontrolowanym zamknięciu i przywróceniu zasilania potwierdzono 2026-12-17.
- Management: Dell OptiPlex 3040 Micro (i5-6500T), 2 × 8 GB SK Hynix DDR3L 1600 MT/s; BIOS 1.20.1. Test memtester 12 GiB × 2 (ok. 2 h) bez błędów, zimny start i SSH potwierdzone; pełny test offline pozostaje otwarty. Samsung PM851 128 GB: SMART PASSED, krótki self-test bez błędów i TRIM potwierdzony. Debian 13; końcowy odczyt 463 MiB RAM użyte, 87 GiB wolne na `/`, CPU 31°C, PCH 42°C w spoczynku. Montaż fizyczny w szafie i pełny odbiór nadal przed nami. [Runbook](../runbooks/2026-12-23-debian-hardening-backup.md).
- MikroTik hAP ax² dostarczony 2026-12-21; od 2026-12-30 działa jako główny router za aktywnym Starlinkiem, zastępując Archera AX17. Podstawowe testy LAN i Wi-Fi zakończone. VLAN, VPN oraz fizyczny odbiór szafy pozostają otwarte. [Runbook](../runbooks/2026-12-30-mikrotik-cutover.md).
- Dostarczono D-Link, patchpanel, keystony, patchcordy i PDU 4 gniazda. Szafa 10″ 9U dostarczona 2026-12-14; montaż w toku, końcowy odbiór pozostaje otwarty.

Schematy są poglądowe, nie w skali. Do weryfikacji pozostają wymiary użytkowe szafy i półek, głębokość obu komputerów Dell z przewodami, wentylacja, długość WAN i możliwość podłączenia czterech zasilaczy do listwy. Zasięg Wi-Fi i miejsce dla dodatkowego AP należy potwierdzić po montażu. Zasilanie przedstawiono w uproszczeniu; należy wykorzystać odpowiednie zasilacze urządzeń. Poprzedni diagram 6U pozostaje w repozytorium jako historyczny wariant.

## Stan hypervisora — 2026-12-20

| Storage | Nośnik | Przeznaczenie | Stan |
|---|---|---|---|
| `local` | NVMe, ext4, ok. 67,6 GiB systemu plików | ISO, szablony LXC, import; system współdzieli root | Aktywny, backup wyłączony |
| `local-lvm` | NVMe, LVM-thin, 140,9 GiB | Dyski VM i LXC | Aktywny, pusty |
| `backup-local` | SATA, ext4, ok. 439 GiB systemu plików | Backupy VZDump i osobny katalog kopii konfiguracji hosta | Aktywny, mount po restarcie potwierdzony |

Repozytoria Debian i PVE No-Subscription aktywne; Enterprise i Ceph Enterprise wyłączone. Zabezpieczenie GDS aktywowane przez parametr kernela; MMIO/SMT pozostaje decyzją bezpieczeństwa. SMART i odczyt temperatur działają, ręczny TRIM obu SSD potwierdzony. Automatyczny TRIM obu SSD potwierdzono po dodaniu rozszerzenia systemd. Czujnik Dell SMM temp8 pozostaje niezweryfikowaną anomalią; liczniki throttlingu rdzenia 0 i pakietu CPU wynoszą zero. Nie utworzono jeszcze VM ani LXC.

**Hardening (17–20 grudnia):** indywidualny administrator i konto awaryjne GUI z TOTP/recovery, SSH kluczem ED25519 ograniczony do stacji administracyjnej (hasło SSH wyłączone), firewall hosta aktywny; pozytywne testy dostępu, symulacje blokad i kontrola aktywnych reguł IPv4/IPv6. SMTP Gmail/STARTTLS i przekazywanie system-mail potwierdzone. Lokalna kopia konfiguracji (SQLite backup API, SHA-256, codzienny timer 03:00, retencja 30 dni) wykonana ręcznie i przez systemd; test alertu e-mail OK. Pierwszy cykl timera, fizyczny test blokady, test odtwarzania i szyfrowana kopia poza hostem pozostają otwarte. Brak deklaracji pełnego DR.

Szczegóły: [Runbook instalacji](../runbooks/2026-12-15-proxmox-foundation.md), [Runbook hardeningu i backupu](../runbooks/2026-12-20-proxmox-hardening.md), [kod backupu hosta](../../backup/host-config/README.md).
