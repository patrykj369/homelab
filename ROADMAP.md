# Roadmap — HomeLab i wdrożenie Ceremoniale

> Uzgodniono 2026-12-08. Statusy opisują stan realizacji, nie samą akceptację koncepcji. Plan nie stanowi deklaracji gotowości produkcyjnej.

## Cel i zasady

Zbudować powtarzalną, bezpieczną platformę inżynierską HomeLab, a następnie wykorzystać ją do CI, środowiska TEST i dostarczania Ceremoniale na niezależny VPS PROD. Aftory pozostaje poza bieżącym zakresem.

- Realizujemy etapy 1–11 w poniższej kolejności. Podstawowe zabezpieczenia i kopie konfiguracji wdrażamy od początku; etap 8 rozbudowuje je do docelowej platformy backupu.
- Przed każdym etapem: ustalić wymagania, zaproponować rozwiązanie, zakres i alokację zasobów; uzyskać jednoznaczną zgodę właściciela na zmiany w repozytorium. Akceptacja koncepcji nie jest automatycznie zgodą na zmiany.
- Po implementacji: udokumentować konfigurację, wykonać testy, zapisać wyniki i ograniczenia. Etap zamykać dopiero po spełnieniu kryteriów odbioru.
- Bez terminów i sztywnych budżetów zasobów przed pomiarami. Nie instalować całego stacku naraz.
- HomeLab jest współdzieloną platformą, a repozytorium aplikacji jest źródłem prawdy o jej architekturze, CI specyficznym dla aplikacji, konfiguracji TEST/PROD i dedykowanym VPS. Nie zarządzać tym samym zasobem w dwóch repozytoriach.
- Publiczne repozytorium HomeLab nie zawiera sekretów, stanów Terraform, rzeczywistej adresacji ani prywatnych danych.
- Status na 2026-12-30: etapy 01 i 02 w trakcie. Management i compute: podstawowy hardening, monitoring i lokalne kopie konfiguracji. MikroTik przejął rolę głównego routera; podstawowe testy łączności i kopie wykonane. Pełny odbiór fizyczny i kolejne etapy nadal otwarte.

## Plan realizacji

| ID | Etap | Repozytorium odpowiedzialne | Status |
| --- | --- | --- | --- |
| 01 | Przygotowanie sprzętu | HomeLab | W trakcie |
| 02 | Management i wirtualizacja | HomeLab | W trakcie |
| 03 | Infrastructure as Code | HomeLab | Do realizacji |
| 04 | Jenkins Foundation | HomeLab | Do realizacji |
| 05 | Pierwszy pipeline CI | Ceremoniale | Do realizacji |
| 06 | Kubernetes Foundation | HomeLab | Do realizacji |
| 07 | Ceremoniale TEST | Ceremoniale | Do realizacji |
| 08 | Backup Foundation | HomeLab | Do realizacji |
| 09 | Przygotowanie VPS | Ceremoniale | Do realizacji |
| 10 | Ceremoniale PROD | Ceremoniale | Do realizacji |
| 11 | Disaster Recovery | Oba | Do realizacji |
| 12 | Onboarding Aftory | Aftory + HomeLab | Odłożony poza bieżący zakres |
| 13 | Agentic DevOps / AIOps | HomeLab | Odłożony — po odbiorze 01–11 |

## Infrastructure Foundation

### 01 — Przygotowanie sprzętu (HomeLab)
- [x] Odebrać Dell 5080 (32 GB), rozbudować Fujitsu do 8 GB i potwierdzić jego uruchomienie; odebrać dodatkowy SSD SATA, D-Link, patchpanel, keystony, patchcordy oraz PDU. Stan wstępny z 2026-12-13; model i pojemność dodatkowego SSD potwierdzono 2026-12-15: Crucial BX500 480 GB.
- [x] Uzgodnić pierwotny (historyczny) plan sieci: Starlink → Archer WAN; LAN 1 Archera przez PP01 do SW01; Dell, Fujitsu i dwa PC przez PP02–05 / SW02–05; zachować Wi-Fi Starlinka i odgałęzienie Xiaomi. Zaktualizowano planowane diagramy i mapowanie w [dokumentacji sieci](docs/architecture/network.md).
- [ ] Odebrać szafę 10″ 9U, zmontować wyposażenie, zweryfikować długości i kolory przewodów (PC 01 czarny, PC 02 szary — plan), testy wszystkich połączeń i zasilania.
- [x] Dell: aktualizacja i konfiguracja BIOS-u, wykrycie CPU/RAM/VT-x, diagnostyka SMART obu SSD (NVMe 97%, SATA 99%, bez błędów danych; pełny test SATA bez błędów), podstawowa łączność LAN/DNS i temperatury. Wyniki 2026-12-15 w runbooku.
- [x] Test automatycznego startu compute po kontrolowanym shutdown i przywróceniu zasilania (2026-12-17).
- [ ] Wyjaśnić odczyt Dell SMM temp8; końcowy odbiór sieci fizycznej.
- [ ] Montaż Dell OptiPlex 3040 zamiast Fujitsu w szafie i odbiór fizyczny; ewentualne wykorzystanie Archera jako AP rozważyć osobno.
- [x] MikroTik hAP ax² dostarczony (2026-12-21).
- [x] MikroTik: aktualizacja systemu i firmware, migracja z Archera, podstawowe testy LAN/Wi-Fi, odzyskanie konfiguracji z kopii przedmigracyjnej oraz kopie końcowe poza urządzeniem (2026-12-30). [Runbook](docs/runbooks/2026-12-30-mikrotik-cutover.md).
- [ ] Pełny odbiór sieci po montażu, projekt segmentacji i monitoring.
- [x] Odświeżyć docelowe diagramy SVG (przód i tył 9U, topologia) oraz dokumentację: MikroTik hAP ax², Dell 5080, Dell 3040; Archer zastąpiony jako główny router; dodatkowy AP nie jest częścią bieżącego wdrożenia. Mapowanie fizyczne nadal do odbioru.
- [x] Dell 3040: BIOS 1.20.1, start z 12 GB RAM, wstępna diagnostyka CPU (OCCT 10 min), RAM (MemTest64 ok. 12 min bez błędów) i SSD (SMART 89% szacowanej kondycji). [Wyniki i ograniczenia](docs/runbooks/2026-12-21-debian-foundation.md).
- [x] Dell 3040: automatyczne uruchomienie po zaniku i przywróceniu zasilania potwierdzone (2026-12-21).
- [x] Dell 3040: montaż 2 × 8 GB SK Hynix DDR3L 1600 MT/s, test memtester 12 GiB / 2 przebiegi bez błędów, kod 0, zimny start i SSH potwierdzone (2026-12-23).
- [ ] Pełny test RAM offline (test systemowy nie obejmował obszarów zajętych przez Linux); Secure Boot i końcowy odbiór fizyczny.
- [ ] Dokończyć odbiór Dell OptiPlex 3040 i Dell OptiPlex 5080 Micro: RAM, SSD/NVMe, SMART, stabilność, temperatury i sieć.
- [ ] Ustalić wyposażenie, zasilanie i organizację szafy; udokumentować rzeczywiste parametry i dostępne zasoby.
- **Odbiór:** oba hosty przechodzą diagnostykę, działają stabilnie w sieci, ograniczenia i plan alokacji są zapisane.

### 02 — Management i wirtualizacja (HomeLab)
- [x] Zainstalować Proxmox VE na Dellu (9.3.1), ustawić statyczny adres zarządzania, zweryfikować dostęp WWW w LAN, DNS, repozytoria No-Subscription, aktualizację kernela i restart bez niesprawnych jednostek systemd (2026-12-15).
- [x] Zweryfikować mikrokod Intel i aktywować GDS (`gather_data_sampling=force`, wynik `Mitigation: Microcode`).
- [x] Przygotować `backup-local` (Crucial BX500, ext4, tylko VZDump, is_mountpoint, mount po UUID), ograniczyć `local` do import/ISO/szablonów, sprawdzić test pliku i montowanie po restarcie.
- [x] Uruchomić SMART dla obu dysków, lm-sensors oraz harmonogram fstrim; ręczny TRIM obu systemów plików potwierdzony.
- [x] Potwierdzić aktywność `fstrim.timer` i smartmontools po restarcie oraz objęcie `backup-local` automatycznym TRIM (drop-in systemd, test usługi zakończony sukcesem 2026-12-15).
- [ ] Ocenić MMIO Stale Data/SMT przed niezaufanymi buildami.
- [x] Debian 13 na Dell 3040, UEFI, LVM/ext4, indywidualne konto sudo, SSH, statyczna adresacja, DNS i APT zweryfikowane (2026-12-21). [Runbook](docs/runbooks/2026-12-21-debian-foundation.md).
- [x] Management: trwałość statycznej adresacji i DNS po zaniku zasilania; `getent hosts deb.debian.org` działa (2026-12-21).
- [x] Management: ponowne SSH i brak failed units; mikrokod oraz GDS przez wyłączenie AVX, narzędzia diagnostyczne, SMART/TRIM, klucz ED25519, sudo, blokada haseł i root, nftables z testem pozytywnym po restarcie (22–23 grudnia).
- [x] Management: unattended-upgrades tylko Debian Security bez automatycznych restartów; dry-run, timery, SMTP, test alertu SMART, polityka mailowa tylko o błędach.
- [x] Management: szyfrowany lokalny Restic, test integralności, odtworzenie trzech konfiguracji, ręczne uruchomienie skryptu i przez systemd, retencja 30 dni, timer 03:00, kontrolowane OnFailure i odbiór Gmail (23 grudnia). [Runbook](docs/runbooks/2026-12-23-debian-hardening-backup.md).
- [ ] Management: zainstalować i potwierdzić oczekującą aktualizację sudo; niezależny test blokady IPv4/IPv6, lokalna konsola, model 2FA, pierwszy planowy backup, rzeczywiste usuwanie wygasłych kopii, raport błędu unattended-upgrades; niezależna szyfrowana kopia na compute po montażu i test odtworzenia poza hostem. Przejrzeć firewall przed Docker/VPN i zmianą adresacji.
- [ ] Skonfigurować Tailscale na SRV01 i wymaganych hostach/VM jako podstawową ścieżkę prywatnego dostępu i komunikacji HomeLab ↔ VPS; zatwierdzić wyłącznie niezbędne trasy i ACL/grants. Integrację z VPS zweryfikować w etapach 08/09.
- [ ] Po wdrożeniu MikroTik hAP ax² skonfigurować Back To Home jako niezależną ścieżkę awaryjną na RouterOS v7, za aktywnym routerem Starlink (CGNAT, bez Bypass Mode i przekierowywania portów administracyjnych).
- [ ] Przetestować oba VPN z sieci komórkowej: dostęp do dozwolonych zasobów, blokadę niedozwolonych usług, brak konfliktów tras oraz odwołanie dostępu. Sprawdzić Back To Home przy wyłączonych SRV01 i SRV02 (dostęp do działającego routera, nie do wyłączonych usług), a także ponowne zestawienie po restarcie MikroTika.
- [x] Indywidualne konto administratora GUI, TOTP/recovery obu kont, SSH ED25519 z dedykowanej stacji (hasła SSH wyłączone) — 17–20 grudnia.
- [x] Firewall hosta: polityka DROP/ACCEPT, ograniczenie TCP 22 do stacji administracyjnej, GUI do LAN; testy pozytywne, symulacje i przegląd reguł IPv4/IPv6.
- [x] SMTP Gmail i matcher, test system-mail oraz usługi alertowej backupu. Konfiguracja SMART obu dysków potwierdzona.
- [x] Lokalny backup konfiguracji hosta: SQLite backup API i SHA-256, timer 03:00, retencja 30 dni; test uruchomienia ręcznego i przez systemd OK (2026-12-20).
- [ ] Test fizycznej konsoli i blokady z niezależnego urządzenia, pierwszy cykl timera, kontrolowany OnFailure/retencja i odtworzenie; niezależny monitoring i zaszyfrowana kopia pozostają otwarte. Nie utworzono jeszcze VM/LXC.
- **Odbiór:** bezpieczny dostęp do obu hostów i Proxmox, zweryfikowany restart, kopia konfiguracji oraz procedura awaryjna; brak publicznych paneli administracyjnych.

### 03 — Infrastructure as Code (HomeLab)
- [ ] Terraform/OpenTofu do provisioning VM, Ansible do konfiguracji hostów i systemów; wersjonowane szablony i inventory bez prywatnych danych w publicznym Git.
- [ ] SOPS + age, Bitwarden oraz chroniony backend stanu; rozdzielić klucze i dostęp per środowisko.
- **Odbiór:** utworzenie testowej VM i konfiguracja z kodu, ponowienie bez niezamierzonych zmian, udokumentowane odtworzenie i brak jawnych sekretów.

## Continuous Integration

### 04 — Jenkins Foundation (HomeLab)
- [ ] Jenkins Controller na Dell 3040 (zero executorów), izolowany Agent na Dellu, JCasC, credentials o minimalnym zakresie, BuildKit i Trivy.
- [ ] Wspólne narzędzia CI, konfiguracja projektu/wyzwalania i bezpieczna obsługa niezaufanych zmian.
- **Odbiór:** przykładowy pipeline wykonuje się na agencie, publikuje testowy artefakt z kontrolą dostępu, logi nie ujawniają poświadczeń; Jenkins nie ma kubeconfig PROD.

### 05 — Pierwszy pipeline CI (Ceremoniale)
- [ ] Jenkinsfile w repozytorium aplikacji: testy, build API/web, skany kodu, zależności i obrazów, wersjonowane obrazy w GHCR po zaliczeniu bramek.
- [ ] Udokumentować wynik testów i identyfikatory artefaktów; bez płatnych zdalnych workflow.
- **Odbiór:** zatwierdzony commit daje powtarzalne obrazy z niezmiennymi digestami; nieudany test lub blokująca podatność uniemożliwia publikację/promocję; brak sekretów PROD w CI.

## Kubernetes & Continuous Delivery

### 06 — Kubernetes Foundation (HomeLab)
- [ ] K3s DEV/TEST, Argo CD TEST, Sealed Secrets, szyfrowanie sekretów K3s at rest, RBAC, NetworkPolicy, ingress, storage, limity i podstawowy monitoring.
- [ ] Przygotować kontrakt onboardingu aplikacji oraz bootstrap i odzyskiwanie kluczy; oddzielić CI od administracji klastra.
- **Odbiór:** przykładowa aplikacja synchronizuje się deklaratywnie z Git; działają probes, storage, kontrola dostępu i zaszyfrowane sekrety; wykonano próbę odtworzenia klastra/konfiguracji na danych fikcyjnych.

### 07 — Ceremoniale TEST (Ceremoniale)
- [ ] Wykorzystać istniejący przenośny Helm Chart; skonfigurować prywatny GitOps TEST, osobną bazę/PVC, Sealed Secrets i promocję digestów z CI.
- [ ] Sprawdzić kolejność gotowości sekretów i migracji, health, logowanie, załączniki, restart oraz aktualizacje i rollback z uwzględnieniem schematu.
- **Odbiór:** Argo CD TEST wdraża zaakceptowane obrazy automatycznie; smoke/regresja na fikcyjnych danych i test aktualizacji kończą się powodzeniem. Brak danych PROD w TEST. Nie wymuszać wielu replik przed decyzją aplikacji.

## Production & Operations

### 08 — Backup Foundation (HomeLab)
- [x] Lokalny fizyczny magazyn VZDump `backup-local` przygotowany i zweryfikowany po restarcie (2026-12-15, część etapu 02; nie oznacza gotowości Backup Foundation).
- [ ] Szyfrowane repozytoria Restic, ograniczony mechanizm pobierania kopii z zewnętrznych źródeł przez prywatny dostęp.
- [x] Lokalna kopia konfiguracji compute z retencją 30 dni, zaplanowany timer i alert (test ręczny) — część etapu 02; nie oznacza gotowości Backup Foundation.
- [x] Ręczne kopie konfiguracji routera przed i po migracji; odzyskanie kopii przedmigracyjnej potwierdzone.
- [ ] Uzgodnić ochronę, niezależne przechowywanie, automatyzację i testy odtwarzania kopii routera.
- [ ] Kopie VM/Jenkins i obu hostów, alerty o wieku i niepowodzeniu, test odtworzenia, szyfrowanie i niezależne materiały odzyskiwania (Bitwarden + szyfrowana kopia offline).
- [ ] Dla pierwszego projektu sprawdzić ograniczony transfer inicjowany z HomeLab przez Tailscale z dodatkowego magazynu VPS, wolny odczyt/zapis i opóźnienia, ponowienie po przerwaniu łączności, kontrolę integralności oraz brak uprawnień VPS do usunięcia kopii HomeLab. Alertować o nieaktualnych kopiach w obu lokalizacjach.
- [ ] Uzgodnić retencję docelowych szyfrowanych kopii HomeLab (lokalna konfiguracja compute: 30 dni); polityki aplikacji pozostają w ich repozytoriach.
- **Odbiór:** test transferu i odtworzenia z niezależnego repozytorium, wykrycie przerwanego transferu, ponowienie po odzyskaniu łączności; źródłowy VPS nie ma prawa usuwać kopii domowych.

### 09 — Przygotowanie VPS (Ceremoniale)
- [x] Uzyskać deklarację dostawcy dotyczącą podstawowej kompatybilności K3s/containerd, cgroups, storage/PVC, polityk sieciowych i TUN (2026-12-10). Nie jest to odbiór techniczny.
- [ ] Wykonać testy K3s, Flannel/VXLAN (niepotwierdzony przez dostawcę), DNS, sieci podów, NetworkPolicy, Local Path, Traefik, Tailscale, restartu i aktualizacji na docelowym VPS. Wykorzystać okres testowy deklarowany przez dostawcę; szczegóły i termin w prywatnej dokumentacji aplikacji. W razie ograniczeń ponownie ocenić dostawcę.
- [ ] Przygotować konfigurację dedykowanego VPS w repozytorium aplikacji: Ansible/bootstrap, hardening, K3s PROD, Argo CD PROD, Sealed Secrets, Cloudflare Tunnel i Tailscale.
- [ ] Zweryfikować dodatkowy sieciowy magazyn kopii VPS (nie do aktywnych danych), rzeczywisty mount, wydajność, szyfrowanie, monitoring i budżet zasobów, w tym Argo CD i backup. Nie zakładać, że kopia dysku systemowego obejmuje osobny magazyn. Szczegółowa checklista odbioru należy do Ceremoniale.
- **Odbiór:** niezależny klaster i GitOps PROD działają na docelowym VPS, dostęp administracyjny jest prywatny, publiczny HTTPS i zasoby potwierdzone na danych testowych; brak zależności runtime od HomeLab.

### 10 — Ceremoniale PROD (Ceremoniale)
- [ ] Przygotować produkcyjne PostgreSQL, trwałe dane, sekrety, monitoring i automatyczne kopie w dwóch lokalizacjach zgodnie z polityką aplikacji.
- [ ] Promować przez zatwierdzony PR dokładnie te same digesty co w TEST; przed migracją potwierdzić spójny backup i gotowość sekretów.
- [ ] Zamknąć wszystkie wymagane bramki P0, w tym bezpieczeństwo, ochronę danych, migracje i odtwarzanie, przed publicznym uruchomieniem i użyciem rzeczywistych danych.
- **Odbiór:** udokumentowane testy produkcyjnej konfiguracji, migracji, HTTPS, zdrowia i kopii; zgoda właściciela na uruchomienie. Próba odtworzenia danych i bezpiecznej aktualizacji przed publikacją. Brak deklaracji HA na pojedynczym węźle.

### 11 — Disaster Recovery (HomeLab + Ceremoniale)
- [ ] Przeprowadzić pełne scenariusze awarii HomeLab/łącza, VPS, utraty danych, utraty klastra i odtwarzania kluczy.
- [ ] Sprawdzić odtworzenie PostgreSQL, plików, kluczy aplikacji i GitOps na niezależnym środowisku bez działającego HomeLab; zweryfikować odzyskanie kopii z domu i VPS.
- [ ] Zmierzyć rzeczywiste RPO/RTO względem uzgodnionych celów aplikacji, opisać braki i powtarzalny harmonogram testów. Testy przedprodukcyjne nie są odkładane do etapu 11; ten etap jest rozszerzonym odbiorem całości i utrzymania.
- **Odbiór:** udokumentowany test pełnego DR, zmierzone czasy i utrata danych, potwierdzona niezależność produkcji od HomeLab; zidentyfikowane braki mają działania naprawcze. Testy nie naruszają produkcyjnych danych.

## Poza bieżącym zakresem

### 12 — Onboarding Aftory (odłożony)
Aftory pozostaje w developmencie. Po odrębnej decyzji wykorzysta wspólny CI, K3s TEST, monitoring i backup bez przebudowy fundamentów. Nie jest kryterium ukończenia etapów 1–11.

### 13 — Agentic DevOps / AIOps (HomeLab — późniejszy etap)

Uzgodniono 2026-12-16. Rozpoczęcie dopiero po zakończeniu i odbiorze etapów 01–11. Odłożony onboarding Aftory (12) pozostaje niezależną decyzją i nie jest warunkiem rozpoczęcia. Platforma agentowa ma rozszerzać istniejący CI/CD, GitOps i monitoring, a nie zastępować ich ani stanowić zależności runtime produkcji.

- [ ] Nauka i PoC z OpenAI Agents SDK (Python): Orchestrator Agent, CI/CD Agent i Security/Reviewer Agent; agents-as-tools, delegowanie zadań, tracing, guardrails i kontrola wykonania. Dokumentacja: https://openai.github.io/openai-agents-python/.
- [ ] Po pomiarach dostępnych zasobów zaprojektować izolowane środowisko wykonawcze na Dellu (Proxmox; VM z Docker Compose jako wariant początkowy, ewentualnie K3s TEST później). Ustalić budżet API, zasoby, sposób przechowywania stanu i sekretów; lokalne LLM pozostawić jako opcjonalny eksperyment.
- [ ] Zintegrować agentów z Jenkins i GitHub przez ograniczone API/funkcje lub MCP. Pierwszy scenariusz: automatyczna analiza nieudanego pipeline'u, raport z dowodami i rekomendacjami, początkowo tylko odczyt.
- [ ] Rozszerzyć zespół o Kubernetes/SRE i Infrastructure Agent; integrować K3s TEST, Argo CD, Prometheus/Grafana, logi, Trivy i Terraform/Ansible. Scenariusze: diagnostyka incydentów, analiza podatności i propozycje poprawek w PR.
- [ ] Przygotować Agents as Code (wersjonowane definicje agentów, narzędzi, polityk i testów) oraz centralne zarządzanie: kolejka, historia zadań, tracing, koszty, limity, alerty i zatwierdzenia przez właściciela. Własny panel zarządzania rozważyć po sprawdzeniu PoC.
- [ ] Wprowadzać autonomię stopniowo: odczyt → rekomendacje → przygotowanie PR → działania w TEST po zatwierdzeniu. Uprawnienia minimalne i osobne tożsamości, egzekwowane poza modelem; brak dostępu do sekretów PROD i bezpośrednich zmian PROD. Chronić przed prompt injection w logach/repozytoriach, redagować dane wrażliwe przed przekazaniem do modelu, ograniczyć czas, iteracje i koszt; zapewnić audyt, możliwość zatrzymania i bezpieczne ponowienie.
- **Odbiór:** powtarzalny, udokumentowany PoC na fikcyjnych danych i w TEST; agent diagnozuje kontrolowaną awarię CI na podstawie rzeczywistych logów, raportuje źródła i niepewność, a niedozwolona operacja zostaje zablokowana. Sprawdzić ścieżkę zatwierdzania, awarię API/modelu, limity oraz brak wpływu na CI/CD i PROD. Dalsza automatyzacja i alokacja zasobów wymagają odrębnej akceptacji.

## Aktualizacja postępu

Statusy: Do realizacji / W trakcie / Zablokowany / Zakończony / Odłożony. Przy zamknięciu etapu odnotować datę, commit/PR, dowody testów oraz pozostałe ograniczenia. Nie oznaczać planu jako wdrożonego tylko na podstawie dokumentacji. Szczegóły aplikacyjne i realizacja zadań Ceremoniale pozostają w jej repozytorium; tutaj zapisujemy wyłącznie kamienie milowe i odwołania.

## Dokumentacja powiązana

- [README — przegląd projektu](README.md)
- [Dokumentacja techniczna](docs/README.md)
- [Architektura platformy](docs/architecture/platform.md)
- [ADR — granice HomeLab i aplikacji](docs/adr/2026-12-08-platform-boundaries.md)
- [ADR — CI/CD i backupy](docs/adr/2026-12-08-ci-cd-backup.md)
- [ADR — zarządzanie sekretami](docs/adr/2026-12-08-secrets-management.md)
- [Runbook — instalacja i odbiór Proxmox VE (2026-12-15)](docs/runbooks/2026-12-15-proxmox-foundation.md)

- [Runbook — hardening, powiadomienia i backup konfiguracji (2026-12-20)](docs/runbooks/2026-12-20-proxmox-hardening.md)
- [Runbook — Debian management foundation (2026-12-21)](docs/runbooks/2026-12-21-debian-foundation.md)
- [Runbook — Debian hardening i backup (2026-12-22–23)](docs/runbooks/2026-12-23-debian-hardening-backup.md)
- [Runbook — migracja MikroTika (2026-12-30)](docs/runbooks/2026-12-30-mikrotik-cutover.md)
