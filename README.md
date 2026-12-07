# HomeLab — Software Delivery & Infrastructure Automation

> Status: koncepcja (2026-12-06). Dokument opisuje plan, nie stan wdrożony.

## Cel

HomeLab to prywatna, dwuhostowa platforma inżynierska służąca do rozwijania kompetencji DevOps, Cloud, DevSecOps, SRE i Platform Engineering oraz do rzeczywistej automatyzacji infrastruktury, budowania, testowania, wydawania, wdrażania i utrzymania własnych aplikacji.

Pierwsze projekty: Caeremoniale, Aftory oraz kolejne aplikacje. Aftory jest platformą zarządzania wydaniami i bezpieczeństwem oprogramowania producentów instalowanego w niezależnych środowiskach on-premises. HomeLab ma także umożliwiać symulowanie takich środowisk. Usługi domowe nie determinują architektury; Immich może zostać dodany opcjonalnie.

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
| Access | SSH, Tailscale lub równoważny prywatny dostęp, TLS, firewall | Dostęp bez publicznego wystawiania paneli |
| Recovery | Backup konfiguracji, VM i baz; Restic lub odpowiednik | Kopie niezależne od hostów i testy odtwarzania |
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
6. Zatwierdzony artefakt jest promowany bez ponownego budowania do kolejnych środowisk przez zmianę deklaratywnej konfiguracji. Produkcja pozostaje zewnętrzna; jej ewentualna migracja do Kubernetes wymaga osobnej decyzji i planu.
7. Weryfikacja działania, monitoring, historia wdrożeń i procedura rollbacku. Migracje baz danych wymagają osobnego planu kompatybilności i odtwarzania.

Dostęp do produkcji jest odseparowany od zwykłego CI. Nie uruchamiamy niezaufanego kodu z publicznych pull requestów na uprzywilejowanym domowym runnerze. Zachowujemy istniejące pipeline'y aplikacji, dopóki ich ewentualna migracja nie zostanie osobno uzgodniona.

## Zastosowania

**Caeremoniale:** pierwszy projekt referencyjny wdrażany do Kubernetes. Zachowujemy architekturę modularnego monolitu; nie wymuszamy mikroserwisów. Osobny etap przygotowania aplikacji do pracy z wieloma replikami, deklaratywnej konfiguracji i bezpiecznego zarządzania stanem. Powtarzalne środowiska testowe, regresja przepływów biznesowych, kontrola migracji, smoke testy i promocja wydań. Wyłącznie dane syntetyczne lub właściwie zanonimizowane, bez rzeczywistych danych członków LSO.

**Aftory:** testy wydawania i instalacji różnych wersji aplikacji w niezależnych symulowanych środowiskach odbiorców, raportowania wersji, podatności, rozbieżności, aktualizacji i awarii. HomeLab jest środowiskiem testowym produktu, nie narzuca mu odpowiedzialności za wykonywanie aktualizacji.

**Kolejne projekty:** współdzielone szablony CI/CD, standardy wdrożeniowe, monitorowanie, bezpieczeństwo i dokumentacja operacyjna.

## Kubernetes, Helm i GitOps — standard platformy

Decyzja z 2026-12-06: Kubernetes jest obowiązkowym elementem docelowego HomeLab i podstawowym runtime aplikacji. Preferujemy K3s ze względu na zasoby; ostateczny układ control plane/worker oraz wirtualizacji ustalimy po zakupie sprzętu. Początkowo wystarczy pojedynczy węzeł, bez deklaracji HA. Helm i Argo CD wchodzą do podstawowego procesu dostarczania. Jenkins odpowiada za CI, a Argo CD za uzgadnianie stanu wdrożeń; Ansible nie zarządza tymi samymi zasobami aplikacji równolegle. Docker Compose pozostaje wspierany dla lokalnego developmentu i symulacji środowisk odbiorców.

- Kubernetes: Deployments, Services, ingress/TLS, probes, limity zasobów, RBAC, trwałość danych, polityki sieciowe, rolling updates i self-healing.
- Helm: chart aplikacji z oddzielną konfiguracją środowisk; bez sekretów w Git.
- Argo CD: deklaratywna konfiguracja w Git, kontrolowana promocja digestu, wykrywanie driftu, synchronizacja i rollback przez Git.
- DEV/TEST/STAGING: logiczne środowiska w namespace; namespace sam w sobie nie jest granicą bezpieczeństwa — wymagane RBAC, limity i właściwe polityki sieciowe. Nie wszystkie środowiska muszą pracować równocześnie.
- CI i dostęp administracyjny są odseparowane od aplikacji; agent nie wymaga szerokich uprawnień do klastra.
- Repliki na jednym fizycznym hoście nie zapewniają HA w razie awarii hosta. Bazy i migracje wymagają niezależnej strategii trwałości, backupu i rollbacku.

### Gotowość Caeremoniale do Kubernetes

Plan wymaga osobnego audytu i implementacji w repozytorium aplikacji. Poniższe punkty to kryteria gotowości, nie stwierdzenie istniejących usterek:

1. Zachować modularny monolit; kontenery aplikacji możliwe do odtworzenia i skalowania niezależnie od trwałych danych.
2. Zweryfikować konfigurację, sekrety, sesje, klucze kryptograficzne, pliki, cache i stan lokalny pod kątem wielu replik; przenieść wymagany stan do odpowiednich współdzielonych usług.
3. Dodać lub zweryfikować startup/readiness/liveness probes, graceful shutdown, logi stdout/stderr, metryki i obsługę sygnałów zakończenia.
4. Zapewnić bezpieczne migracje bazy danych (kontrolowany pojedynczy Job lub równoważny etap; nie niezależnie w każdej replice), zgodność wersji i plan odzyskiwania. Zweryfikować zadania cykliczne, kolejki i blokady rozproszone.
5. Przygotować bezpieczne obrazy i Helm Chart: Deployment, Service, Ingress, konfiguracja, referencje do sekretów, zasoby, probes i polityki dostępu. Trwałość bazy i plików według odrębnej decyzji.
6. Sprawdzić działanie jednej i dwóch replik, rolling update, restart poda, sesje i operacje na danych, migracje, zadania w tle oraz regresję biznesową.
7. Zachować działające wdrożenie Docker Compose do czasu weryfikacji nowego modelu. Produkcję przenosić wyłącznie po osobnej decyzji, testach i planie migracji.

Aftory również może działać na Kubernetes w HomeLab, ale środowiska symulowanych odbiorców powinny obejmować także instalacje poza Kubernetes; nie narzucamy klientom jednego sposobu hostowania.

Dokumentacja: [K3s](https://docs.k3s.io/), [Kubernetes](https://kubernetes.io/docs/concepts/overview/), [Helm](https://helm.sh/docs/), [Argo CD](https://argo-cd.readthedocs.io/en/stable/).

## Roadmapa wysokiego poziomu

| Etap | Zakres | Kryterium ukończenia |
|---|---|---|
| 0. Sprzęt | Zakup, rozbudowa, diagnostyka, decyzje o zasobach | Zweryfikowane hosty gotowe do instalacji |
| 1. Fundament | Linux, wirtualizacja, sieć, prywatny dostęp, hardening, minimalny monitoring i backup | Bezpieczny dostęp i sprawdzona kopia konfiguracji |
| 2. IaC | Git, Terraform/OpenTofu, Cloud-Init, Ansible | Odtworzenie testowej VM i konfiguracji z kodu |
| 3. Kubernetes Foundation | K3s, dostęp API, RBAC, ingress/TLS, storage, namespace, limity, Helm, Argo CD | Przykładowa aplikacja wdrażana deklaratywnie z Git; test odtworzenia klastra |
| 4. CI/CD i gotowość Caeremoniale | Jenkins Controller/Agent, JCasC, build, testy, GHCR, audyt aplikacji, chart i GitOps | Caeremoniale trafia automatycznie do testowego namespace; test dwóch replik |
| 5. DevSecOps | SAST, SCA, sekrety, SBOM, podpisy, quality gates, DAST | Niezgodny artefakt zostaje zablokowany przed promocją |
| 6. Utrzymanie | Monitoring, alerty, logi, aktualizacje hostów, backup, rollback | Wykrycie awarii i zmierzony test odtworzenia |
| 7. Release Engineering | Wersjonowanie, symulowane instalacje on-premises, Aftory, regresja Caeremoniale | Test scenariusza wydania, aktualizacji i awarii |
| 8. Kubernetes Advanced | Rolling updates, self-healing, autoscaling w granicach zasobów, NetworkPolicy, testy awarii, GitOps rollback | Zweryfikowana odporność aplikacji na restart podów i kontrolowana aktualizacja |
| 9. Platform Engineering | Współdzielone szablony, onboarding projektów, dashboard, dokumentacja | Dodanie kolejnej aplikacji według wspólnego standardu |

Backup i podstawowe zabezpieczenia zaczynają się przed wdrażaniem ważnych usług, nie dopiero na końcu. Etapy mogą być iteracyjne. Nie ustalamy jeszcze terminów ani alokacji zasobów.

## Organizacja repozytorium

README jest punktem wejścia i opisem koncepcji. W miarę realizacji wydzielimy `docs/architecture/`, `docs/adr/` (decyzje i uzasadnienia), `docs/runbooks/`, `ROADMAP.md`, `terraform/`, `ansible/`, `jenkins/`, `compose/`, `monitoring/`, `security/` `kubernetes/`, `helm/`, `gitops/`. Nie tworzymy pustych katalogów ani konfiguracji przed uzgodnieniem szczegółów.

Repozytorium jest publiczne. Nie zapisujemy sekretów, kluczy, tokenów, rzeczywistej adresacji, prywatnych danych, surowych logów ani stanów Terraform. Ustalenia zmieniamy poprzez commity lub PR; decyzje istotne architektonicznie dokumentujemy wraz z kontekstem i konsekwencjami.

## Otwarte decyzje

- Dobór sprzętu, RAM, dysków, systemów i alokacji zasobów po zakupie.
- Rzeczywista topologia sieci, izolacja środowisk, sposób dostępu i magazyn kopii.
- Audyt Caeremoniale jako pierwszego projektu referencyjnego i analiza istniejących pipeline'ów przed zmianami.
- Dobór narzędzi IaC, sekretów i monitoringu po weryfikacji wymagań.
- Zasady promocji wydań, testów akceptacyjnych, aktualizacji i rollbacku.
- Dobór topologii klastra, CNI, ingress, storage, polityk dostępu i budżetu zasobów po zakupie sprzętu; wybór modelu zarządzania sekretami. Docelowo Kubernetes jest wymagany, ale liczba węzłów i konkretne komponenty nie są jeszcze przesądzone.

Poza zakresem początkowym: usługi smart home, rozbudowana prywatna chmura, deklarowanie HA i natychmiastowa migracja zewnętrznej produkcji do Kubernetes. Immich pozostaje opcjonalny i wymaga niezależnej izolacji danych oraz backupu.
