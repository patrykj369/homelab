# HomeLab — Software Delivery & Infrastructure Automation

> Status (2026-12-20): podstawowy hardening, firewall, 2FA obu kont GUI, powiadomienia SMTP i lokalny automatyczny backup konfiguracji hypervisora wdrożone i częściowo odebrane. Zarządzający Dell 3040 zastępuje Fujitsu; migracja na wybrany MikroTik hAP ax² oraz odbiór sieci pozostają otwarte. [Runbook hardeningu](docs/runbooks/2026-12-20-proxmox-hardening.md).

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

![HomeLab — architektura logiczna platformy Cloud Native Software Delivery](docs/architecture/homelab-overview.svg)

[Otwórz diagram SVG w pełnym rozmiarze](docs/architecture/homelab-overview.svg)

Schemat pokazuje odpowiedzialności, nie fizyczne połączenia ani gotowe reguły dostępu.

| Warstwa | Planowane rozwiązania | Odpowiedzialność |
|---|---|---|
| Management | Debian, Jenkins Controller, Ansible, Terraform/OpenTofu | Orkiestracja, konfiguracja, provisioning |
| Compute | Proxmox VE (zainstalowany), Linux VM, Jenkins Agent, Docker/BuildKit | Izolowane buildy, testy i środowiska aplikacji |
| Delivery | GitHub, GHCR, Helm, Argo CD | Wersjonowane artefakty, deklaratywne wdrożenia i promocja wydań |
| Runtime | Kubernetes (preferowane K3s), Ingress, Service, PVC | Podstawowe środowisko uruchamiania aplikacji i testów |
| Security | Trivy, Semgrep, Gitleaks, SBOM, Cosign, OWASP ZAP | Kontrola kodu, zależności, obrazów i wydań |
| Operations | Prometheus, Grafana, Uptime Kuma, opcjonalnie Loki/Alloy | Metryki, dostępność, alerty i logi |
| Access | Cloudflare Tunnel, Cloudflare Access, Tailscale, MikroTik Back To Home (planowane), SSH, TLS, firewall | Publiczne aplikacje i odseparowany prywatny dostęp administracyjny |
| Recovery | Restic, pg_dump, niezależny magazyn kopii HomeLab | Szyfrowane kopie, retencja i testy odtwarzania |
| Development / compatibility | Docker Compose | Lokalne uruchamianie, testy integracyjne i środowiska odbiorców niewykorzystujące Kubernetes |

Wybory narzędzi są propozycją architektoniczną, a nie potwierdzoną implementacją. Terraform i Ansible mają rozdzielone zakresy: tworzenie zasobów i konfiguracja systemów. Jenkins Controller nie wykonuje buildów (zero executorów). Agent nie otrzymuje nieograniczonego dostępu do hosta ani sekretów produkcyjnych.

## Architektura fizyczna — szafa RACK (plan docelowy)

Plan zaktualizowany 2026-12-20 po zmianie routera i hosta zarządzającego. Schematy oraz mapowanie portów przedstawiają docelowy układ, nie potwierdzony montaż.

| Widok od przodu | Widok od tyłu |
|---|---|
| [![HomeLab — RACK 10″ 9U, przód](docs/architecture/homelab-rack-9u-front.svg)](docs/architecture/homelab-rack-9u-front.svg) | [![HomeLab — RACK 10″ 9U, tył](docs/architecture/homelab-rack-9u-rear.svg)](docs/architecture/homelab-rack-9u-rear.svg) |

| Pozycja | Wyposażenie | Rola |
|---|---|---|
| 9U | Patch panel T-Line 10″ 1U, 12 miejsc: 8 keystone Alantec RJ45–RJ45 Cat 6 UTP, 4 zaślepki | Organizacja okablowania |
| 9U (tył) | Listwa zasilająca 4 × 230 V, gniazda skierowane do tyłu / na zewnątrz | Zasilanie czterech urządzeń |
| 8U | D-Link DGS-1100-08V2, 8 × 1 GbE | Łączność sieciowa |
| 7–6U | Wolna przestrzeń nad routerem | Wentylacja i rezerwa |
| 5U | MikroTik hAP ax² | Główny router LAN / WAN / Wi-Fi |
| 4U | Wolna przestrzeń | Wentylacja i serwis |
| 3U | Dell OptiPlex 5080 Micro, 32 GB RAM, 256 GB NVMe | Compute |
| 2–1U | Dell OptiPlex 3040 Micro, docelowo 16 GB RAM, na dolnej półce | Infrastructure / Management |

Aktualizacja układu 2026-12-14: patchpanel i PDU współdzielą 9U, ale znajdują się na przeciwnych stronach szafy. Złącza patchpanelu na widoku tylnym pokazano jako rzut pomocniczy za PDU, nie jako dodatkowy poziom. Zaślepka 4U jest opcjonalna (preferowana perforowana); na razie przestrzeń pozostaje otwarta. Dopasowanie półek i wtyczek oraz długości kabli należy zweryfikować podczas montażu.

### Topologia sieci i mapowanie portów (plan docelowy)

![HomeLab — topologia sieci](docs/architecture/homelab-network-topology.svg)

[Otwórz diagram SVG w pełnym rozmiarze](docs/architecture/homelab-network-topology.svg)

Router Starlink na pierwszym piętrze pozostaje aktywny (Wi-Fi dla tego piętra); antena jest połączona z nim przewodem zasilająco-transmisyjnym. Oddzielny przewód Ethernet prowadzi do routera Xiaomi zapewniającego dodatkowy zasięg Wi-Fi. Drugi przewód Ethernet z routera Starlink trafia bezpośrednio do WAN (ether1) MikroTika hAP ax² w szafie. Nie włączamy Bypass Mode. Planowany port LAN ether2 łączymy przez PP01 z SW01 D-Linka. Archer AX17 pozostaje dodatkowym AP poza szafą; zakładamy podłączenie do wolnego portu LAN MikroTika, którego wybór i lokalizacja AP wymagają potwierdzenia przy migracji.

D-Link jest centralnym switchem wszystkich pięciu połączeń przewodowych. Każde połączenie LAN przechodzi przez odpowiadający mu pasywny keystone RJ45–RJ45. Porty 01–05 switcha i patchpanelu są przeznaczone do użycia, 06–08 są wolne, a miejsca 09–12 patchpanelu zaślepione. WAN nie przechodzi przez switch ani patchpanel.

| Switch | Patchpanel | Urządzenie / port | Kolor | Przód | Tył |
|---|---|---|---|---|---|
| SW01 | PP01 | MikroTik LAN (ether2, plan) | Zielony | 0,25 m | 1 m |
| SW02 | PP02 | Dell 5080 LAN | Niebieski | 0,25 m | 1 m |
| SW03 | PP03 | Dell 3040 LAN | Pomarańczowy | 0,25 m | 1 m |
| SW04 | PP04 | PC 01 | Czarny (plan) | 0,25 m (plan) | Istniejący przewód, długość do pomiaru |
| SW05 | PP05 | PC 02 | Szary (plan) | 0,25 m (plan) | Istniejący przewód, długość do pomiaru |
| SW06–08 | PP06–08 | Rezerwa | — | — | — |
| — | PP09–12 | Zaślepki | — | — | — |

WAN: istniejący przewód Starlink → MikroTik, czerwone oznaczenie na schemacie (długość i rzeczywisty kolor do weryfikacji). Łącznie pięć krótkich patchcordów z przodu, pięć przewodów od tyłu (w tym dwa istniejące do PC) i jeden przewód WAN. Połączenie AP to dodatkowy przewód poza tym zestawem, do uzgodnienia. Kolory dla PC oraz długości krótkich patchcordów są planowane do potwierdzenia przy montażu; nie zakładamy dodatkowych zakupów bez sprawdzenia zapasu.

Tryb AP Archera, tryb Xiaomi, adresacja, DHCP i reguły dostępu pozostają do weryfikacji. Przy CGNAT oraz ewentualnym podwójnym NAT korzystamy z wychodzących tuneli; nie publikujemy paneli administracyjnych. Wspólny switch nie zapewnia sam w sobie izolacji serwerów od PC; segmentacja i firewall wymagają osobnego projektu. Awaria switcha odetnie urządzenia przewodowe; urządzenia można awaryjnie przepiąć do dostępnych portów LAN MikroTika, o ile pozwoli na to konfiguracja sieci.

### Stan sprzętu — 2026-12-15 (uzupełniony 2026-12-20)

- Dell: i5-10500T, 2 × 16 GB SK Hynix DDR4 w Dual Channel, Samsung PM991a NVMe 256 GB (SMART 97%, 29°C, 1504 h, brak błędów integralności); zgłoszone pozytywne testy obciążeniowe do 60°C. Oryginalna kieszeń SATA 2,5″ jest obecna; dwie dodatkowe przeznaczone do zwrotu.
- Dodatkowy SSD Crucial BX500 480 GB (CT480BX500SSD1): SMART PASSED, 99% szacowanej żywotności, pełny test zakończony bez błędów; 36°C w końcowym odczycie. Skonfigurowano ext4 i dedykowany magazyn `backup-local`. Kopia na drugim dysku nie chroni przed utratą całego hosta.
- Dell: BIOS zaktualizowany i skonfigurowany; Proxmox VE 9.3.1, kernel 7.0.14-34-pve po aktualizacji, VT-x aktywne, 12 wątków, 31 GiB RAM widoczne w systemie. Łączność LAN, DNS, repozytoria APT, restart i automatyczny mount magazynu zweryfikowane. Test automatycznego startu po kontrolowanym zamknięciu i przywróceniu zasilania potwierdzono 2026-12-17.
- Management: Dell OptiPlex 3040 Micro (i5-6500T) zastępuje Fujitsu S720; 12 GB RAM po przełożeniu jednej kości 8 GB, docelowo 16 GB po dostawie drugiej kości. Diagnostyka dysku, docelowy RAM, instalacja Debian i odbiór pozostają otwarte.
- MikroTik hAP ax² wybrany; docelowo router za aktywnym Starlinkiem, Archer AX17 jako AP. Diagramy odświeżone; migracja LAN, VLAN, VPN oraz fizyczny odbiór pozostają otwarte.
- Dostarczono D-Link, patchpanel, keystony, patchcordy i PDU 4 gniazda. Szafa 10″ 9U dostarczona 2026-12-14; montaż w toku, końcowy odbiór pozostaje otwarty.

Schematy są poglądowe, nie w skali. Do weryfikacji pozostają wymiary użytkowe szafy i półek, głębokość obu komputerów Dell z przewodami, wentylacja, długość WAN i możliwość podłączenia czterech zasilaczy do listwy. Zasięg Wi-Fi i miejsce dla dodatkowego AP należy potwierdzić po montażu. Zasilanie przedstawiono w uproszczeniu; należy wykorzystać odpowiednie zasilacze urządzeń. Poprzedni diagram 6U pozostaje w repozytorium jako historyczny wariant.

## Model dostarczania oprogramowania

1. Zmiana kodu w GitHub uruchamia pipeline (początkowo polling lub bezpieczny mechanizm wyzwalania).
2. Jenkins Controller deleguje zadanie do izolowanego Agenta.
3. Agent buduje aplikację i uruchamia testy jednostkowe, integracyjne oraz analizę bezpieczeństwa.
4. Po spełnieniu bramek jakości publikuje wersjonowany obraz do GHCR; docelowo SBOM, raporty i podpis.
5. Jenkins proponuje zmianę digestu obrazu i konfiguracji Helm w GitOps poprzez PR. Argo CD synchronizuje zatwierdzony stan z Kubernetes; po wdrożeniu wykonywane są smoke testy, testy E2E i wybrane DAST.
6. Zatwierdzony artefakt jest promowany bez ponownego budowania do kolejnych środowisk przez zmianę deklaratywnej konfiguracji. Produkcja pozostaje niezależna od HomeLab; szczegóły infrastruktury docelowej określa aplikacja. Promocja PROD wymaga zatwierdzonego PR.
7. Weryfikacja działania, monitoring, historia wdrożeń i procedura rollbacku. Migracje baz danych wymagają osobnego planu kompatybilności i odtwarzania.

Dostęp do produkcji jest odseparowany od zwykłego CI. Nie uruchamiamy niezaufanego kodu z publicznych pull requestów na uprzywilejowanym domowym runnerze. Zachowujemy istniejące pipeline'y aplikacji, dopóki ich ewentualna migracja nie zostanie osobno uzgodniona.

## Zastosowania

**Ceremoniale:** pierwszy projekt referencyjny dla CI/CD i K3s TEST. Szczegóły architektury i produkcji w repozytorium aplikacji. Wyłącznie dane syntetyczne lub właściwie zanonimizowane w TEST.

**Aftory:** testy wydawania i instalacji różnych wersji aplikacji w niezależnych symulowanych środowiskach odbiorców, raportowania wersji, podatności, rozbieżności, aktualizacji i awarii. HomeLab jest środowiskiem testowym produktu, nie narzuca mu odpowiedzialności za wykonywanie aktualizacji.

**Kolejne projekty:** współdzielone szablony CI/CD, standardy wdrożeniowe, monitorowanie, bezpieczeństwo i dokumentacja operacyjna.

## Kubernetes, Helm i GitOps — standard platformy

Decyzja z 2026-12-06: Kubernetes jest obowiązkowym elementem docelowego HomeLab i podstawowym runtime aplikacji. Preferujemy K3s ze względu na zasoby; ostateczny układ control plane/worker oraz wirtualizacji ustalimy po zakupie sprzętu. Początkowo wystarczy pojedynczy węzeł, bez deklaracji HA. Helm i Argo CD wchodzą do podstawowego procesu dostarczania. Jenkins odpowiada za CI, a Argo CD za uzgadnianie stanu wdrożeń; Ansible nie zarządza tymi samymi zasobami aplikacji równolegle. Docker Compose pozostaje wspierany dla lokalnego developmentu i symulacji środowisk odbiorców.

- Kubernetes: Deployments, Services, ingress/TLS, probes, limity zasobów, RBAC, trwałość danych, polityki sieciowe, rolling updates i self-healing.
- Helm: chart aplikacji z oddzielną konfiguracją środowisk; bez jawnych sekretów w Git; zaszyfrowane manifesty środowisk w prywatnym GitOps.
- Argo CD: deklaratywna konfiguracja w Git, kontrolowana promocja digestu, wykrywanie driftu, synchronizacja i rollback przez Git.
- DEV/TEST/STAGING: logiczne środowiska w namespace; namespace sam w sobie nie jest granicą bezpieczeństwa — wymagane RBAC, limity i właściwe polityki sieciowe. Nie wszystkie środowiska muszą pracować równocześnie.
- CI i dostęp administracyjny są odseparowane od aplikacji; agent nie wymaga szerokich uprawnień do klastra.
- Repliki na jednym fizycznym hoście nie zapewniają HA w razie awarii hosta. Bazy i migracje wymagają niezależnej strategii trwałości, backupu i rollbacku.

Kryteria gotowości poszczególnych aplikacji (migracje, skalowanie, stan, zgodność i testy) są utrzymywane w ich repozytoriach. Platforma dostarcza K3s, Helm i GitOps oraz środowisko do weryfikacji tych kryteriów.

Dokumentacja: [K3s](https://docs.k3s.io/), [Kubernetes](https://kubernetes.io/docs/concepts/overview/), [Helm](https://helm.sh/docs/), [Argo CD](https://argo-cd.readthedocs.io/en/stable/).

## Hosty HomeLab i granice odpowiedzialności

| Zasób | Platforma i rola | Planowane usługi |
|---|---|---|
| Dell OptiPlex 3040 Micro (i5-6500T, docelowo 16 GB RAM; dysk do odbioru) | Debian (plan), Docker; management poza K3s | Jenkins Controller (0 executorów), Ansible, Tailscale, opcjonalny router podsieci administracyjnej, Uptime Kuma, obsługa kopii i alertów |
| Dell OptiPlex 5080 Micro (i5-10500T, 32 GB RAM, 256 GB NVMe) | Proxmox VE 9.3.1 (zainstalowany); compute | Izolowane VM dla Jenkins Agent / BuildKit / Trivy oraz K3s DEV/TEST, lokalne Argo CD, testowe bazy, Prometheus/Grafana; opcjonalny GitHub Runner tylko dla uzasadnionych zadań |

Dokładne budżety vCPU, RAM, dysków, VM, namespace i limity podów ustalimy po diagnostyce sprzętu oraz pomiarach. Ciężkie buildy nie działają na hoście zarządzającym. Dysk SATA Crucial BX500 480 GB został skonfigurowany jako `backup-local` (ext4, około 435 GiB dostępne po optymalizacji). Montowanie po restarcie potwierdzono. Automatyczny lokalny backup konfiguracji hosta wdrożono; harmonogram VM/CT, test odtworzenia i niezależna kopia pozostają do realizacji.

### Stan hypervisora — 2026-12-20

| Storage | Nośnik | Przeznaczenie | Stan |
|---|---|---|---|
| `local` | NVMe, ext4, ok. 67,6 GiB systemu plików | ISO, szablony LXC, import; system współdzieli root | Aktywny, backup wyłączony |
| `local-lvm` | NVMe, LVM-thin, 140,9 GiB | Dyski VM i LXC | Aktywny, pusty |
| `backup-local` | SATA, ext4, ok. 439 GiB systemu plików | Backupy VZDump i osobny katalog kopii konfiguracji hosta | Aktywny, mount po restarcie potwierdzony |

Repozytoria Debian i PVE No-Subscription aktywne; Enterprise i Ceph Enterprise wyłączone. Zabezpieczenie GDS aktywowane przez parametr kernela; MMIO/SMT pozostaje decyzją bezpieczeństwa. SMART i odczyt temperatur działają, ręczny TRIM obu SSD potwierdzony. Automatyczny TRIM obu SSD potwierdzono po dodaniu rozszerzenia systemd. Czujnik Dell SMM temp8 pozostaje niezweryfikowaną anomalią; liczniki throttlingu rdzenia 0 i pakietu CPU wynoszą zero. Nie utworzono jeszcze VM ani LXC.

**Hardening (17–20 grudnia):** indywidualny administrator i konto awaryjne GUI z TOTP/recovery, SSH kluczem ED25519 ograniczony do stacji administracyjnej (hasło SSH wyłączone), firewall hosta aktywny; pozytywne testy dostępu, symulacje blokad i kontrola aktywnych reguł IPv4/IPv6. SMTP Gmail/STARTTLS i przekazywanie system-mail potwierdzone. Lokalna kopia konfiguracji (SQLite backup API, SHA-256, codzienny timer 03:00, retencja 30 dni) wykonana ręcznie i przez systemd; test alertu e-mail OK. Pierwszy cykl timera, fizyczny test blokady, test odtwarzania i szyfrowana kopia poza hostem pozostają otwarte. Brak deklaracji pełnego DR.

Szczegóły: [Runbook instalacji](docs/runbooks/2026-12-15-proxmox-foundation.md), [Runbook hardeningu i backupu](docs/runbooks/2026-12-20-proxmox-hardening.md), [kod backupu hosta](backup/host-config/README.md).

HomeLab jest współdzieloną platformą, nie repozytorium architektury aplikacji. Dedykowane serwery PROD, runtime, topologie aplikacji, ich limity, SLO i polityki danych należą do repozytoriów aplikacji. HomeLab udostępnia CI, TEST, prywatny dostęp administracyjny, monitoring i niezależny magazyn kopii poprzez uzgodnione interfejsy. Produkcja nie zależy od dostępności domu. Szczegóły: [ADR — granice odpowiedzialności](docs/adr/2026-12-08-platform-boundaries.md).

### CI/CD i GitOps

- Jenkins wykonuje CI: build, testy, skanowanie, publikacja obrazu do GHCR i propozycja zmiany konfiguracji GitOps. Nie posiada kubeconfig ani uprawnień administracyjnych PROD.
- Argo CD TEST w HomeLab oraz niezależna instancja Argo CD w każdym zewnętrznym klastrze produkcyjnym zarządzanym przez aplikację. Instancje pobierają deklaracje z Git, a kubelet pobiera obrazy z GHCR. TEST może synchronizować automatycznie; PROD wyłącznie ze ścieżki/gałęzi chronionej, po akceptacji PR. Promocja tego samego digestu, bez ponownego budowania. Produkcja nie zależy od dostępności Jenkins ani HomeLab.
- Osobne uprawnienia repozytoriów i GHCR, minimalny RBAC, oddzielne sekrety TEST/PROD. Rollback poprzez Git revert i sprawdzenie zgodności migracji bazy.
- Konfiguracja GitOps aplikacji należy do jej prywatnego repozytorium lub wydzielonego repozytorium GitOps. W HomeLab pozostają bootstrap Argo CD TEST i współdzielone usługi platformy.

### Dostęp publiczny i administracyjny

- Cloudflare Tunnel jest standardem publikowania aplikacji; opcjonalne tunele TEST w HomeLab są chronione Cloudflare Access. Dedykowane tunele PROD i ich origin należą do konfiguracji wdrożeniowej aplikacji.
- **Tailscale — podstawowy prywatny dostęp i komunikacja infrastrukturalna:** na hostach/VM, niezależnie od K3s; prywatny dostęp do SSH, Proxmox, Jenkins, Grafana, Argo CD TEST i Kubernetes API oraz wymagane przepływy monitoringu i backupu między HomeLab a VPS. SRV01 (host zarządzający z Debianem) może pełnić rolę routera wybranych podsieci administracyjnych. Ograniczyć ACL/grants, firewall i reklamowane trasy do niezbędnych zasobów. VPS nie otrzymuje ogólnego dostępu do domowej LAN.
- **MikroTik Back To Home — niezależny awaryjny dostęp administracyjny:** po wdrożeniu hAP ax² uruchomić Back To Home na RouterOS v7. Tunel oparty na WireGuard, z możliwością użycia przekaźnika MikroTik przy braku bezpośredniej osiągalności, pozwoli na dostęp do routera i wybranych zasobów LAN również przy CGNAT Starlinka, bez przekierowania portów. Nie wymaga działającego SRV01, SRV02 ani K3s. Dostęp ograniczyć do zaufanych urządzeń i niezbędnych usług administracyjnych; zweryfikować reguły firewalla, IPv4/IPv6 oraz możliwość odwołania dostępu.
- **Decyzja 2026-12-17:** utrzymujemy oba rozwiązania równolegle. Tailscale jest podstawową ścieżką prywatnej komunikacji i integracji z VPS, a Back To Home jest ścieżką awaryjną niezależną od serwerów. Router Starlink pozostaje aktywny (bez Bypass Mode), z Wi-Fi na piętrze; MikroTik pracuje za nim. Nie publikujemy portów administracyjnych do Internetu. Przetestować oba tunele z sieci komórkowej, Back To Home przy wyłączonych obu serwerach oraz ponowne zestawienie po restarcie routera. Back To Home nie zastępuje dostępu w przypadku awarii routera, zasilania lub łącza Starlink. Unikać nakładających się tras VPN i weryfikować uprawnienia osobno dla obu ścieżek. [Dokumentacja MikroTik Back To Home](https://manual.mikrotik.com/docs/network-management/cloud/back-to-home/).
- Produkcyjny ruch publiczny nie przechodzi przez HomeLab ani tailnet. Panele administracyjne pozostają prywatne. Dokumentacja: [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/), [Tailscale subnet routers](https://tailscale.com/docs/features/subnet-routers).

### Zarządzanie sekretami — zaakceptowany plan

- Sealed Secrets i kubeseal dla GitOps: oddzielny kontroler i klucze w K3s TEST i PROD; aplikacje konsumują zwykłe Kubernetes Secrets. Argo CD nie odszyfrowuje manifestów. Włączyć szyfrowanie Secrets at rest w K3s (preferowany secretbox po potwierdzeniu wersji).
- SOPS + age dla sekretów hostów, Ansible i Terraform; oddzielne klucze i dostęp per środowisko. Jenkins Credentials wyłącznie dla CI, bez sekretów aplikacji PROD ani kluczy odszyfrowujących PROD.
- Materiały odzyskiwania i hasła administracyjne w Bitwarden (zatwierdzony wybór, istniejąca licencja), z niezależną zaszyfrowaną kopią offline. Klucze Sealed Secrets, age, token K3s, poświadczenia bootstrap i hasła Restic dostępne także po utracie obu hostów; nie przechowywać hasła wyłącznie w kopii, którą otwiera.
- Sekrety i ich klucze nie trafiają do publicznego repozytorium. Zaszyfrowane manifesty środowisk w prywatnym GitOps; bez plaintextu w Git, logach i artefaktach. Kontroler i wymagane Secret gotowe przed PreSync migracji; test rotacji oraz odtworzenia klastra bez HomeLab.
- Vault/OpenBao i External Secrets Operator pozostają poza MVP. Szczegóły: [ADR — zarządzanie sekretami](docs/adr/2026-12-08-secrets-management.md).

### Backup, retencja i Disaster Recovery

- HomeLab utrzymuje kopie konfiguracji hostów, VM, Jenkins oraz niezależny magazyn zaszyfrowanych kopii aplikacji (Restic; pg_dump dla PostgreSQL). Preferowany transfer inicjowany z HomeLab i minimalne uprawnienia; źródłowy VPS nie ma praw do usuwania niezależnej kopii.
- Platforma monitoruje poprawność i wiek kopii, ponawia transfer po awarii łączności, zapewnia miejsce na izolowane testy odtworzenia. Nie kopiujemy danych PROD do zwykłego DEV/TEST.
- Aplikacje definiują własny zakres danych, harmonogram, retencję, RPO/RTO, procedury odzyskiwania i wymagania prawne. Ustalenia Ceremoniale zapisano w jego dokumentacji wdrożeniowej. Politykę kopii samego HomeLab ustalimy niezależnie, odpowiednio do ról usług.
- Aktualizacja 2026-12-10: dla pierwszego projektu dostawca potwierdził zasadniczą kompatybilność VPS z K3s oraz możliwość użycia dodatkowego sieciowego magazynu kopii. Odbiór rzeczywisty, w tym CNI, pozostaje otwarty. HomeLab pobiera szyfrowane kopie z wydzielonego magazynu przez ograniczone połączenie Tailscale; nie zakłada, że snapshot VPS obejmuje osobny dysk. Testy transferu, opóźnień i odtwarzania pozostają w etapach 08/09/11. Szczegóły konkretnego VPS i warunki jego zakupu pozostają w prywatnym repozytorium aplikacji.
- Szczegóły interfejsu: [ADR CI/CD i backupy](docs/adr/2026-12-08-ci-cd-backup.md).

## Roadmapa wysokiego poziomu

| Etap | Zakres | Kryterium ukończenia |
|---|---|---|
| 0. Sprzęt | Zakup, rozbudowa, diagnostyka, decyzje o zasobach | Zweryfikowane hosty gotowe do instalacji |
| 1. Fundament | Linux, wirtualizacja, sieć, prywatny dostęp, hardening, minimalny monitoring i backup | Bezpieczny dostęp i sprawdzona kopia konfiguracji |
| 2. IaC | Git, Terraform/OpenTofu, Cloud-Init, Ansible | Odtworzenie testowej VM i konfiguracji z kodu |
| 3. Kubernetes Foundation | K3s, dostęp API, RBAC, ingress/TLS, storage, namespace, limity, Helm, Argo CD | Przykładowa aplikacja wdrażana deklaratywnie z Git; test odtworzenia klastra |
| 4. CI/CD | Jenkins Controller/Agent, JCasC, build, testy, GHCR, GitOps | Projekt referencyjny trafia automatycznie do TEST zgodnie z kontraktem aplikacji |
| 5. DevSecOps | SAST, SCA, sekrety, SBOM, podpisy, quality gates, DAST | Niezgodny artefakt zostaje zablokowany przed promocją |
| 6. Utrzymanie | Monitoring, alerty, logi, aktualizacje hostów, backup, rollback | Wykrycie awarii i zmierzony test odtworzenia |
| 7. Release Engineering | Wersjonowanie, symulowane instalacje on-premises, Aftory, regresja Ceremoniale | Test scenariusza wydania, aktualizacji i awarii |
| 8. Kubernetes Advanced | Rolling updates, self-healing, autoscaling w granicach zasobów, NetworkPolicy, testy awarii, GitOps rollback | Zweryfikowana odporność aplikacji na restart podów i kontrolowana aktualizacja |
| 9. Platform Engineering | Współdzielone szablony, onboarding projektów, dashboard, dokumentacja | Dodanie kolejnej aplikacji według wspólnego standardu |

Backup i podstawowe zabezpieczenia zaczynają się przed wdrażaniem ważnych usług, nie dopiero na końcu. Etapy mogą być iteracyjne. Nie ustalamy jeszcze terminów ani alokacji zasobów.

## Organizacja repozytorium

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

- Dokończenie odbioru Dell 3040 i fizycznej sieci; weryfikacja anomalii SMM, ocena MMIO/SMT, test lokalnej konsoli oraz niezależnego klienta, pierwszy planowy backup, test odtworzenia i niezależna zaszyfrowana kopia. Dokładna alokacja CPU, RAM i dysków po odbiorze.
- Odbiór fizyczny uzgodnionej topologii sieci, tryby routerów, adresacja, szczegółowe ACL/grants i firewall; weryfikacja interfejsu odbioru kopii oraz test transferu i odtwarzania.
- Onboarding pierwszego projektu referencyjnego i weryfikacja wspólnych szablonów CI/CD.
- Dobór szczegółowej konfiguracji IaC, monitoringu, wersji narzędzi sekretów oraz procedur bootstrap/rotacji po weryfikacji wymagań.
- Zasady promocji wydań, testów akceptacyjnych, aktualizacji i rollbacku.
- Dobór topologii klastra, CNI, ingress, storage, polityk dostępu i budżetu zasobów po zakupie sprzętu; odbiór zaakceptowanego modelu zarządzania sekretami. Docelowo Kubernetes jest wymagany, ale liczba węzłów i konkretne komponenty nie są jeszcze przesądzone.

Poza zakresem początkowym: usługi smart home, rozbudowana prywatna chmura, deklarowanie HA i wdrożenie produkcyjne przed weryfikacją gotowości VPS i aplikacji. Immich pozostaje opcjonalny i wymaga niezależnej izolacji danych oraz backupu.
