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
- Status na 2026-12-13: etap 01 w trakcie; nie potwierdzono ukończenia żadnego etapu. Zakup lub wybór sprzętu nie zastępuje odbioru.

## Plan realizacji

| ID | Etap | Repozytorium odpowiedzialne | Status |
| --- | --- | --- | --- |
| 01 | Przygotowanie sprzętu | HomeLab | W trakcie |
| 02 | Management i wirtualizacja | HomeLab | Do realizacji |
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

## Infrastructure Foundation

### 01 — Przygotowanie sprzętu (HomeLab)
- [x] Odebrać Dell 5080 (32 GB), rozbudować Fujitsu do 8 GB i potwierdzić jego uruchomienie; odebrać dodatkowy SSD SATA, D-Link, patchpanel, keystony, patchcordy oraz PDU. Stan wstępny z 2026-12-13; model i pojemność dodatkowego SSD do potwierdzenia.
- [x] Uzgodnić plan sieci: Starlink → Archer WAN; LAN 1 Archera przez PP01 do SW01; Dell, Fujitsu i dwa PC przez PP02–05 / SW02–05; zachować Wi-Fi Starlinka i odgałęzienie Xiaomi. Zaktualizowano planowane diagramy i mapowanie w README.
- [ ] Odebrać szafę 10″ 9U, zmontować wyposażenie, zweryfikować długości i kolory przewodów (PC 01 czarny, PC 02 szary — plan), testy wszystkich połączeń i zasilania.
- [ ] Zakończyć diagnostykę: Dell zgłoszone pozytywne testy obciążenia do 60°C, NVMe SMART 97%; SSD SATA 99% i około 30°C; pełny SMART, RAM, BIOS, LAN i odbiór obu hostów pozostają otwarte.
- [ ] Zweryfikować Fujitsu S720 i Dell OptiPlex 5080 Micro: RAM, SSD/NVMe, SMART, stabilność, temperatury i sieć.
- [ ] Ustalić wyposażenie, zasilanie i organizację szafy; udokumentować rzeczywiste parametry i dostępne zasoby.
- **Odbiór:** oba hosty przechodzą diagnostykę, działają stabilnie w sieci, ograniczenia i plan alokacji są zapisane.

### 02 — Management i wirtualizacja (HomeLab)
- [ ] Debian na Fujitsu, Proxmox VE na Dellu, konfiguracja sieci i dostępu administracyjnego (SSH, Tailscale, firewall, minimalne uprawnienia).
- [ ] Podstawowy hardening, monitoring dostępności i kopia konfiguracji, dostęp awaryjny.
- **Odbiór:** bezpieczny dostęp do obu hostów i Proxmox, zweryfikowany restart, kopia konfiguracji oraz procedura awaryjna; brak publicznych paneli administracyjnych.

### 03 — Infrastructure as Code (HomeLab)
- [ ] Terraform/OpenTofu do provisioning VM, Ansible do konfiguracji hostów i systemów; wersjonowane szablony i inventory bez prywatnych danych w publicznym Git.
- [ ] SOPS + age, Bitwarden oraz chroniony backend stanu; rozdzielić klucze i dostęp per środowisko.
- **Odbiór:** utworzenie testowej VM i konfiguracja z kodu, ponowienie bez niezamierzonych zmian, udokumentowane odtworzenie i brak jawnych sekretów.

## Continuous Integration

### 04 — Jenkins Foundation (HomeLab)
- [ ] Jenkins Controller na Fujitsu (zero executorów), izolowany Agent na Dellu, JCasC, credentials o minimalnym zakresie, BuildKit i Trivy.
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
- [ ] Dedykowany magazyn kopii, szyfrowane repozytoria Restic, ograniczony mechanizm pobierania kopii z zewnętrznych źródeł przez prywatny dostęp.
- [ ] Kopie hostów/VM/Jenkins, alerty o niepowodzeniu i wieku kopii, niezależne materiały odzyskiwania (Bitwarden + szyfrowana kopia offline).
- [ ] Dla pierwszego projektu sprawdzić ograniczony transfer inicjowany z HomeLab przez Tailscale z dodatkowego magazynu VPS, wolny odczyt/zapis i opóźnienia, ponowienie po przerwaniu łączności, kontrolę integralności oraz brak uprawnień VPS do usunięcia kopii HomeLab. Alertować o nieaktualnych kopiach w obu lokalizacjach.
- [ ] Uzgodnić retencję samego HomeLab; polityki aplikacji pozostają w ich repozytoriach.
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

## Aktualizacja postępu

Statusy: Do realizacji / W trakcie / Zablokowany / Zakończony / Odłożony. Przy zamknięciu etapu odnotować datę, commit/PR, dowody testów oraz pozostałe ograniczenia. Nie oznaczać planu jako wdrożonego tylko na podstawie dokumentacji. Szczegóły aplikacyjne i realizacja zadań Ceremoniale pozostają w jej repozytorium; tutaj zapisujemy wyłącznie kamienie milowe i odwołania.

## Dokumentacja powiązana

- [README — architektura platformy](README.md)
- [ADR — granice HomeLab i aplikacji](docs/adr/2026-12-08-platform-boundaries.md)
- [ADR — CI/CD i backupy](docs/adr/2026-12-08-ci-cd-backup.md)
- [ADR — zarządzanie sekretami](docs/adr/2026-12-08-secrets-management.md)
