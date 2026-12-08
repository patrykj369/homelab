# HomeLab — Software Delivery & Infrastructure Automation

> Status: koncepcja z decyzjami z 2026-12-08. Dokument opisuje plan, nie stan wdrożony.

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
| Compute | Preferowany Proxmox VE, Linux VM, Jenkins Agent, Docker/BuildKit | Izolowane buildy, testy i środowiska aplikacji |
| Delivery | GitHub, GHCR, Helm, Argo CD | Wersjonowane artefakty, deklaratywne wdrożenia i promocja wydań |
| Runtime | Kubernetes (preferowane K3s), Ingress, Service, PVC | Podstawowe środowisko uruchamiania aplikacji i testów |
| Security | Trivy, Semgrep, Gitleaks, SBOM, Cosign, OWASP ZAP | Kontrola kodu, zależności, obrazów i wydań |
| Operations | Prometheus, Grafana, Uptime Kuma, opcjonalnie Loki/Alloy | Metryki, dostępność, alerty i logi |
| Access | Cloudflare Tunnel, Cloudflare Access, Tailscale, SSH, TLS, firewall | Publiczne aplikacje i odseparowany prywatny dostęp administracyjny |
| Recovery | Restic, pg_dump, dodatkowy magazyn VPS i niezależna kopia w HomeLab | Szyfrowane kopie, retencja i testy odtwarzania |
| Development / compatibility | Docker Compose | Lokalne uruchamianie, testy integracyjne i środowiska odbiorców niewykorzystujące Kubernetes |

Wybory narzędzi są propozycją architektoniczną, a nie potwierdzoną implementacją. Terraform i Ansible mają rozdzielone zakresy: tworzenie zasobów i konfiguracja systemów. Jenkins Controller nie wykonuje buildów (zero executorów). Agent nie otrzymuje nieograniczonego dostępu do hosta ani sekretów produkcyjnych.

## Architektura fizyczna — szafa RACK

Planowany układ kompaktowej szafy RACK 10″ 6U, z dwoma hostami fizycznymi i wyposażeniem sieciowym.

![HomeLab — planowany układ szafy RACK 10″ 6U](docs/architecture/homelab-rack-6u.svg)

[Otwórz diagram SVG w pełnym rozmiarze](docs/architecture/homelab-rack-6u.svg)

| Pozycja | Wyposażenie | Rola |
|---|---|---|
| 6U | Patch panel, 12 × RJ45 | Organizacja okablowania |
| 5U | Switch, 8 × 1 GbE | Łączność sieciowa |
| 4U | Router | LAN / WAN |
| 3U | Dell OptiPlex 5080 Micro, 32 GB RAM, 256 GB NVMe | Compute |
| 1–2U | Fujitsu S720 | Infrastructure / Management |

Planowane jest również umieszczenie listwy zasilającej PDU z tyłu szafy, jeżeli pozwolą na to głębokość i okablowanie. Diagram jest poglądowy; zakup szafy, dobór półek, dopasowanie routera, wymiary użytkowe i wentylacja wymagają jeszcze weryfikacji. Nie przedstawia stanu wdrożonego ani rzeczywistej topologii sieci.

## Model dostarczania oprogramowania

1. Zmiana kodu w GitHub uruchamia pipeline (początkowo polling lub bezpieczny mechanizm wyzwalania).
2. Jenkins Controller deleguje zadanie do izolowanego Agenta.
3. Agent buduje aplikację i uruchamia testy jednostkowe, integracyjne oraz analizę bezpieczeństwa.
4. Po spełnieniu bramek jakości publikuje wersjonowany obraz do GHCR; docelowo SBOM, raporty i podpis.
5. Jenkins proponuje zmianę digestu obrazu i konfiguracji Helm w GitOps poprzez PR. Argo CD synchronizuje zatwierdzony stan z Kubernetes; po wdrożeniu wykonywane są smoke testy, testy E2E i wybrane DAST.
6. Zatwierdzony artefakt jest promowany bez ponownego budowania do kolejnych środowisk przez zmianę deklaratywnej konfiguracji. Produkcja pozostaje na zewnętrznym VPS; planowany K3s i lokalne Argo CD są uwarunkowane zgodnością techniczną VPS oraz testami gotowości aplikacji. Promocja PROD wymaga zatwierdzonego PR.
7. Weryfikacja działania, monitoring, historia wdrożeń i procedura rollbacku. Migracje baz danych wymagają osobnego planu kompatybilności i odtwarzania.

Dostęp do produkcji jest odseparowany od zwykłego CI. Nie uruchamiamy niezaufanego kodu z publicznych pull requestów na uprzywilejowanym domowym runnerze. Zachowujemy istniejące pipeline'y aplikacji, dopóki ich ewentualna migracja nie zostanie osobno uzgodniona.

## Zastosowania

**Ceremoniale:** pierwszy projekt referencyjny wdrażany do Kubernetes. Zachowujemy architekturę modularnego monolitu; nie wymuszamy mikroserwisów. Osobny etap przygotowania aplikacji do pracy z wieloma replikami, deklaratywnej konfiguracji i bezpiecznego zarządzania stanem. Powtarzalne środowiska testowe, regresja przepływów biznesowych, kontrola migracji, smoke testy i promocja wydań. Wyłącznie dane syntetyczne lub właściwie zanonimizowane, bez rzeczywistych danych członków LSO.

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

### Gotowość Ceremoniale do Kubernetes

Plan wymaga osobnego audytu i implementacji w repozytorium aplikacji. Poniższe punkty to kryteria gotowości, nie stwierdzenie istniejących usterek:

1. Zachować modularny monolit; kontenery aplikacji możliwe do odtworzenia i skalowania niezależnie od trwałych danych.
2. Zweryfikować konfigurację, sekrety, sesje, klucze kryptograficzne, pliki, cache i stan lokalny pod kątem wielu replik; przenieść wymagany stan do odpowiednich współdzielonych usług.
3. Dodać lub zweryfikować startup/readiness/liveness probes, graceful shutdown, logi stdout/stderr, metryki i obsługę sygnałów zakończenia.
4. Zapewnić bezpieczne migracje bazy danych (kontrolowany pojedynczy Job lub równoważny etap; nie niezależnie w każdej replice), zgodność wersji i plan odzyskiwania. Zweryfikować zadania cykliczne, kolejki i blokady rozproszone.
5. Przygotować bezpieczne obrazy i Helm Chart: Deployment, Service, Ingress, konfiguracja, referencje do sekretów, zasoby, probes i polityki dostępu. Trwałość bazy i plików według odrębnej decyzji.
6. Sprawdzić działanie jednej i dwóch replik, rolling update, restart poda, sesje i operacje na danych, migracje, zadania w tle oraz regresję biznesową.
7. Zachować działające wdrożenie Docker Compose do czasu weryfikacji nowego modelu. Wdrożenie produkcyjne K3s wykonać dopiero po potwierdzeniu zgodności VPS, testach i przygotowaniu planu migracji/odtworzenia.

Aftory również może działać na Kubernetes w HomeLab, ale środowiska symulowanych odbiorców powinny obejmować także instalacje poza Kubernetes; nie narzucamy klientom jednego sposobu hostowania.

Dokumentacja: [K3s](https://docs.k3s.io/), [Kubernetes](https://kubernetes.io/docs/concepts/overview/), [Helm](https://helm.sh/docs/), [Argo CD](https://argo-cd.readthedocs.io/en/stable/).

## Podział HomeLab / VPS — decyzje 2026-12-08

Produkcja Ceremoniale nie zależy od działania infrastruktury domowej. HomeLab odpowiada za CI, środowiska nieprodukcyjne i zarządzanie; VPS za runtime PROD. Plan nie stanowi deklaracji HA.

| Zasób | Platforma i rola | Planowane usługi |
|---|---|---|
| Fujitsu S720 (8 GB RAM, 128 GB SSD po rozbudowie RAM) | Debian, Docker; management poza K3s | Jenkins Controller (0 executorów), Ansible, Tailscale, opcjonalny router podsieci administracyjnej, Uptime Kuma, obsługa kopii i alertów |
| Dell OptiPlex 5080 Micro (i5-10500T, 32 GB RAM, 256 GB NVMe) | Preferowany Proxmox VE; compute | Izolowane VM dla Jenkins Agent / BuildKit / Trivy oraz K3s DEV/TEST, lokalne Argo CD, testowe bazy, Prometheus/Grafana; opcjonalny GitHub Runner tylko dla uzasadnionych zadań |
| Zewnętrzny VPS (plan 4 vCPU, 8 GB RAM) | Dedykowany K3s PROD, pojedynczy węzeł, warunkowo | Argo CD non-HA, cloudflared, Traefik, Ceremoniale frontend/API, zadania w tle, PostgreSQL, trwałe dane, backup i prywatny dostęp administracyjny |

Dokładne budżety vCPU, RAM, dysków, VM, namespace i limity podów ustalimy po diagnostyce sprzętu oraz pomiarach. Ciężkie buildy nie działają na Fujitsu. Dysk backupowy HomeLab wymaga osobnego doboru. Szczegóły VPS (K3s/containerd, cgroups, CNI, PVC, Tailscale/TUN) wymagają testu przed wdrożeniem.

### CI/CD i GitOps

- Jenkins wykonuje CI: build, testy, skanowanie, publikacja obrazu do GHCR i propozycja zmiany konfiguracji GitOps. Nie posiada kubeconfig ani uprawnień administracyjnych PROD.
- Dwie niezależne instancje Argo CD, po jednej w K3s HomeLab i VPS. Obie pobierają deklaracje z Git, a kubelet pobiera obrazy z GHCR. TEST może synchronizować automatycznie; PROD wyłącznie ze ścieżki/gałęzi chronionej, po akceptacji PR. Promocja tego samego digestu, bez ponownego budowania. Produkcja nie zależy od dostępności Jenkins ani HomeLab.
- Osobne uprawnienia repozytoriów i GHCR, minimalny RBAC, oddzielne sekrety TEST/PROD. Rollback poprzez Git revert i sprawdzenie zgodności migracji bazy.
- Osobne repozytoria GitOps aplikacji (np. ceremoniale-gitops, aftory-gitops) są docelową propozycją organizacji; nie zostały jeszcze utworzone w ramach tej decyzji.

### Dostęp publiczny i administracyjny

- Cloudflare Tunnel: publiczny HTTPS Ceremoniale PROD przez oddzielny konektor cloudflared na VPS, docelowo w K3s, do wewnętrznego Traefik/Service. Połączenie wychodzące; nie publikujemy portów origin. Opcjonalny oddzielny tunel TEST w HomeLab, chroniony Cloudflare Access, tylko jeśli wymagany dostęp dla testerów.
- Tailscale: prywatny tailnet administratora, HomeLab i VPS. Instalacja preferencyjnie na hostach/VM, niezależnie od K3s. SSH, Proxmox, Jenkins, Grafana, Argo CD i Kubernetes API dostępne wyłącznie przez dozwolone prywatne trasy/porty; PostgreSQL nie jest publiczny. Dostęp do paneli wymaga również ich własnego uwierzytelnienia.
- Ograniczyć dostęp za pomocą ACL/grants, firewall i tożsamości urządzeń; nie reklamować całej domowej LAN bez potrzeby. Fujitsu może pełnić rolę routera podsieci administracyjnej. VPS nie otrzymuje ogólnego dostępu do HomeLab. Dopuszczone są wyłącznie potrzebne przepływy monitoringu i backupu.
- Cloudflare i Tailscale działają równolegle; publiczny ruch produkcyjny nie przechodzi przez HomeLab ani tailnet. Awaria Tailscale ogranicza administrację, a nie publiczne działanie aplikacji. W razie ograniczeń TUN na VPS należy zweryfikować tryb userspace i dostęp awaryjny u dostawcy.
- Dokumentacja: [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/), [Tailscale subnet routers](https://tailscale.com/docs/features/subnet-routers), [Argo CD auto sync](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/).

### Zarządzanie sekretami — zaakceptowany plan

- Sealed Secrets i kubeseal dla GitOps: oddzielny kontroler i klucze w K3s TEST i PROD; aplikacje konsumują zwykłe Kubernetes Secrets. Argo CD nie odszyfrowuje manifestów. Włączyć szyfrowanie Secrets at rest w K3s (preferowany secretbox po potwierdzeniu wersji).
- SOPS + age dla sekretów hostów, Ansible i Terraform; oddzielne klucze i dostęp per środowisko. Jenkins Credentials wyłącznie dla CI, bez sekretów aplikacji PROD ani kluczy odszyfrowujących PROD.
- Materiały odzyskiwania i hasła administracyjne w KeePassXC lub Bitwarden (wybór konkretnego narzędzia otwarty), z niezależną zaszyfrowaną kopią offline. Klucze Sealed Secrets, age, token K3s, poświadczenia bootstrap i hasła Restic dostępne także po utracie obu hostów; nie przechowywać hasła wyłącznie w kopii, którą otwiera.
- Sekrety i ich klucze nie trafiają do publicznego repozytorium. Zaszyfrowane manifesty środowisk w prywatnym GitOps; bez plaintextu w Git, logach i artefaktach. Kontroler i wymagane Secret gotowe przed PreSync migracji; test rotacji oraz odtworzenia klastra bez HomeLab.
- Vault/OpenBao i External Secrets Operator pozostają poza MVP. Szczegóły: [ADR — zarządzanie sekretami](docs/adr/2026-12-08-secrets-management.md).

### Backup, retencja i Disaster Recovery — zaakceptowany plan

- Zakres: spójne logiczne kopie PostgreSQL (pg_dump), pliki aplikacji, potrzebna konfiguracja oraz zabezpieczone materiały niezbędne do odtworzenia sekretów i kluczy; konfiguracja deklaratywna w Git nie zastępuje backupu danych. Dla HomeLab również konfiguracja Jenkins, hostów i VM zgodnie z ich rolą.
- Narzędzia: pg_dump + szyfrowane repozytoria Restic. Kopie produkcji co godzinę; dodatkowo przed migracją bazy. Harmonogram i czas transferu muszą zapewnić cele RPO/RTO.
- Dwie lokalizacje kopii poza dyskiem roboczym: dodatkowy magazyn VPS (plan początkowy 125 GB, po sprawdzeniu warunków) oraz niezależny magazyn w HomeLab. Nextcloud pozostaje alternatywnym backendem, nie wymogiem instalacji. Magazyn dostawcy nie jest traktowany jako jedyna kopia ani jako dysk bazy.
- Preferowany transfer do HomeLab inicjowany z HomeLab z ograniczonymi uprawnieniami; klucze i dostęp do usuwania kopii odseparowane od aplikacji, CI i źródłowego VPS. Utrata łączności z HomeLab nie blokuje backupu lokalnego VPS; alert i ponowienie transferu po przywróceniu łączności.
- Retencja Restic: 24 godzinowe, 7 dziennych, 4 tygodniowe, 6 miesięcznych (reguły mogą się pokrywać, nie oznaczają 41 niezależnych pełnych kopii). Uruchamiać forget/prune okresowo, osobno od tworzenia kopii, po weryfikacji poprawności polityki.
- Cele MVP: RPO <= 1 h, RTO <= 4 h, automatyzacja i monitoring poprawności/wieku ostatniej kopii, test odtworzenia co miesiąc do izolowanego środowiska. Cele wymagają pomiaru, nie stanowią gwarancji; dodatkowo monitorować wiek ostatniej niezależnej kopii.
- Retencja danych osobowych, dostęp do kopii oraz procedura usuwania danych wymagają osobnego uzgodnienia z polityką aplikacji. Nie kopiować rzeczywistych danych PROD do DEV/TEST.

## Roadmapa wysokiego poziomu

| Etap | Zakres | Kryterium ukończenia |
|---|---|---|
| 0. Sprzęt | Zakup, rozbudowa, diagnostyka, decyzje o zasobach | Zweryfikowane hosty gotowe do instalacji |
| 1. Fundament | Linux, wirtualizacja, sieć, prywatny dostęp, hardening, minimalny monitoring i backup | Bezpieczny dostęp i sprawdzona kopia konfiguracji |
| 2. IaC | Git, Terraform/OpenTofu, Cloud-Init, Ansible | Odtworzenie testowej VM i konfiguracji z kodu |
| 3. Kubernetes Foundation | K3s, dostęp API, RBAC, ingress/TLS, storage, namespace, limity, Helm, Argo CD | Przykładowa aplikacja wdrażana deklaratywnie z Git; test odtworzenia klastra |
| 4. CI/CD i gotowość Ceremoniale | Jenkins Controller/Agent, JCasC, build, testy, GHCR, audyt aplikacji, chart i GitOps | Ceremoniale trafia automatycznie do testowego namespace; test dwóch replik |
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

- Diagnostyka wybranych hostów i dokładna alokacja CPU, RAM i dysków; dobór niezależnego dysku backupowego.
- Rzeczywista topologia sieci, szczegółowe ACL/grants i firewall; weryfikacja magazynu kopii VPS oraz test transferu i odtwarzania.
- Potwierdzenie zgodności VPS z K3s, containerd, CNI, PVC i Tailscale; pomiar kosztu zasobów Argo CD. Plan produkcyjny pozostaje warunkowy.
- Audyt Ceremoniale jako pierwszego projektu referencyjnego i analiza istniejących pipeline'ów przed zmianami.
- Dobór szczegółowej konfiguracji IaC, monitoringu, wersji narzędzi sekretów oraz menedżera haseł i procedur bootstrap/rotacji po weryfikacji wymagań.
- Zasady promocji wydań, testów akceptacyjnych, aktualizacji i rollbacku.
- Dobór topologii klastra, CNI, ingress, storage, polityk dostępu i budżetu zasobów po zakupie sprzętu; odbiór zaakceptowanego modelu zarządzania sekretami. Docelowo Kubernetes jest wymagany, ale liczba węzłów i konkretne komponenty nie są jeszcze przesądzone.

Poza zakresem początkowym: usługi smart home, rozbudowana prywatna chmura, deklarowanie HA i wdrożenie produkcyjne przed weryfikacją gotowości VPS i aplikacji. Immich pozostaje opcjonalny i wymaga niezależnej izolacji danych oraz backupu.
