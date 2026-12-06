# HomeLab — Software Delivery & Infrastructure Automation

> Status: koncepcja (2026-12-06). Dokument opisuje plan, nie stan wdrożony.

## Cel

HomeLab to prywatna, dwuhostowa platforma inżynierska służąca do rozwijania kompetencji DevOps, Cloud, DevSecOps, SRE i Platform Engineering oraz do rzeczywistej automatyzacji infrastruktury, budowania, testowania, wydawania, wdrażania i utrzymania własnych aplikacji.

Pierwsze projekty: Caeremoniale, Aftory oraz kolejne aplikacje. Aftory jest platformą zarządzania wydaniami i bezpieczeństwem oprogramowania producentów instalowanego w niezależnych środowiskach on-premises. HomeLab ma także umożliwiać symulowanie takich środowisk. Usługi domowe nie determinują architektury; Immich może zostać dodany opcjonalnie.

## Zasady projektowe

- Dwa fizyczne hosty o rozdzielonych rolach: zarządzanie oraz wykonywanie obciążeń.
- Automatyzacja przed ręczną administracją; konfiguracja deklaratywna i wersjonowana w Git.
- Najpierw działający proces dostarczania oprogramowania, następnie rozszerzenia edukacyjne.
- Każde narzędzie ma konkretną odpowiedzialność; unikamy dublowania funkcji i nieuzasadnionej złożoności.
- Izolacja CI, środowisk testowych, dostępu produkcyjnego i ewentualnych danych prywatnych.
- Produkcja pozostaje niezależna od dostępności domowej infrastruktury; brak deklaracji HA przy dwóch hostach.
- Dobór zasobów, platformy wirtualizacji i szczegółowej topologii po zakupie i pomiarach. Na razie bez modeli, parametrów sprzętu, adresów IP, nazw rzeczywistych hostów i danych dostępowych.

## Architektura logiczna

```mermaid
flowchart TD
    G[GitHub: kod aplikacji i konfiguracja infrastruktury]
    M[Host zarządzający: Jenkins Controller, IaC, monitoring]
    C[Host obliczeniowy: izolowany CI Agent]
    R[Rejestr artefaktów / GHCR]
    S[Środowiska DEV, TEST, STAGING]
    P[Zewnętrzne środowisko produkcyjne]
    K[Opcjonalne laboratorium K3s / GitOps]
    B[Niezależne kopie zapasowe]
    G --> M
    M --> C
    C --> R
    R --> S
    R --> P
    R --> K
    G --> K
    M --> S
    M -. monitoring .-> P
    M --> B
    S --> B
```

Schemat pokazuje odpowiedzialności, nie fizyczne połączenia ani gotowe reguły dostępu.

| Warstwa | Planowane rozwiązania | Odpowiedzialność |
|---|---|---|
| Management | Debian, Jenkins Controller, Ansible, Terraform/OpenTofu | Orkiestracja, konfiguracja, provisioning |
| Compute | Preferowany Proxmox VE, Linux VM, Jenkins Agent, Docker/BuildKit | Izolowane buildy, testy i środowiska aplikacji |
| Delivery | GitHub, GHCR, Docker Compose, Ansible | Wersjonowane artefakty i powtarzalne wdrożenia |
| Security | Trivy, Semgrep, Gitleaks, SBOM, Cosign, OWASP ZAP | Kontrola kodu, zależności, obrazów i wydań |
| Operations | Prometheus, Grafana, Uptime Kuma, opcjonalnie Loki/Alloy | Metryki, dostępność, alerty i logi |
| Access | SSH, Tailscale lub równoważny prywatny dostęp, TLS, firewall | Dostęp bez publicznego wystawiania paneli |
| Recovery | Backup konfiguracji, VM i baz; Restic lub odpowiednik | Kopie niezależne od hostów i testy odtwarzania |
| Learning lab | K3s, Helm, Argo CD | Opcjonalna orkiestracja i GitOps |

Wybory narzędzi są propozycją architektoniczną, a nie potwierdzoną implementacją. Terraform i Ansible mają rozdzielone zakresy: tworzenie zasobów i konfiguracja systemów. Jenkins Controller nie wykonuje buildów (zero executorów). Agent nie otrzymuje nieograniczonego dostępu do hosta ani sekretów produkcyjnych.

## Model dostarczania oprogramowania

1. Zmiana kodu w GitHub uruchamia pipeline (początkowo polling lub bezpieczny mechanizm wyzwalania).
2. Jenkins Controller deleguje zadanie do izolowanego Agenta.
3. Agent buduje aplikację i uruchamia testy jednostkowe, integracyjne oraz analizę bezpieczeństwa.
4. Po spełnieniu bramek jakości publikuje wersjonowany obraz do GHCR; docelowo SBOM, raporty i podpis.
5. Środowisko testowe otrzymuje konkretny artefakt, najlepiej wskazany digestem; wykonywane są smoke testy, testy E2E i wybrane DAST.
6. Zatwierdzony artefakt może zostać promowany bez ponownego budowania na staging i zewnętrzną produkcję poprzez kontrolowany proces wdrożeniowy.
7. Weryfikacja działania, monitoring, historia wdrożeń i procedura rollbacku. Migracje baz danych wymagają osobnego planu kompatybilności i odtwarzania.

Dostęp do produkcji jest odseparowany od zwykłego CI. Nie uruchamiamy niezaufanego kodu z publicznych pull requestów na uprzywilejowanym domowym runnerze. Zachowujemy istniejące pipeline'y aplikacji, dopóki ich ewentualna migracja nie zostanie osobno uzgodniona.

## Zastosowania

**Caeremoniale:** powtarzalne środowiska testowe, automatyczne testy regresji i przepływów biznesowych, kontrola migracji bazy danych, smoke testy wdrożeń, promocja zatwierdzonych wydań. Wyłącznie dane syntetyczne lub właściwie zanonimizowane, bez danych rzeczywistych członków LSO.

**Aftory:** testy wydawania i instalacji różnych wersji aplikacji w niezależnych symulowanych środowiskach odbiorców, raportowania wersji, podatności, rozbieżności, aktualizacji i awarii. HomeLab jest środowiskiem testowym produktu, nie narzuca mu odpowiedzialności za wykonywanie aktualizacji.

**Kolejne projekty:** współdzielone szablony CI/CD, standardy wdrożeniowe, monitorowanie, bezpieczeństwo i dokumentacja operacyjna.

## Kubernetes, Helm i GitOps — opcjonalny etap

Podstawowy model wdrożeń to Docker Compose + Ansible na Linuxie. Kubernetes nie jest wymagany do uruchomienia CI/CD, testów ani produkcji. Po uzyskaniu stabilnego procesu dostarczania można stworzyć odizolowane laboratorium K3s, początkowo jednowęzłowe i uruchamiane w zależności od dostępnych zasobów.

- Kubernetes: testowanie deklaratywnych wdrożeń, replik, probes, limitów, rolling updates, self-healing i polityk sieciowych.
- Helm: parametryzowane pakiety wdrożeniowe dla różnych środowisk; bez obowiązku przenoszenia istniejących aplikacji.
- Argo CD: model pull-based, w którym Git określa oczekiwany stan klastra, a kontroler go uzgadnia. Jenkins nadal odpowiada za CI, publikowanie artefaktów i propozycję zmiany wersji w Git.
- Porównanie z modelem push-based (Jenkins/Ansible/Compose) na tej samej aplikacji. Brak automatycznej migracji produkcji; decyzja na podstawie potrzeb, kompatybilności, kosztów i zasobów.
- Repliki na jednym fizycznym hoście nie zapewniają HA w razie awarii hosta. Bazy i migracje wymagają niezależnej strategii trwałości, backupu i rollbacku.

Dokumentacja: [Docker Compose production](https://docs.docker.com/compose/how-tos/production/), [Kubernetes](https://kubernetes.io/docs/concepts/overview/), [Helm](https://helm.sh/docs/intro/introduction/), [Argo CD](https://argo-cd.readthedocs.io/en/stable/).

## Roadmapa wysokiego poziomu

| Etap | Zakres | Kryterium ukończenia |
|---|---|---|
| 0. Sprzęt | Zakup, rozbudowa, diagnostyka, decyzje o zasobach | Zweryfikowane hosty gotowe do instalacji |
| 1. Fundament | Linux, wirtualizacja, sieć, prywatny dostęp, hardening, minimalny monitoring i backup | Bezpieczny dostęp i sprawdzona kopia konfiguracji |
| 2. IaC | Git, Terraform/OpenTofu, Cloud-Init, Ansible | Odtworzenie testowej VM i konfiguracji z kodu |
| 3. CI/CD | Jenkins Controller/Agent, JCasC, build, testy, GHCR, Compose, wdrożenie | Jeden projekt automatycznie trafia do środowiska testowego |
| 4. DevSecOps | SAST, SCA, sekrety, SBOM, podpisy, quality gates, DAST | Niezgodny artefakt zostaje zablokowany przed promocją |
| 5. Utrzymanie | Monitoring, alerty, logi, aktualizacje hostów, backup, rollback | Wykrycie awarii i zmierzony test odtworzenia |
| 6. Release Engineering | Wersjonowanie, symulowane instalacje on-premises, Aftory, regresja Caeremoniale | Test scenariusza wydania, aktualizacji i awarii |
| 7. GitOps Lab (opcjonalny) | K3s, Helm, Argo CD, porównanie modeli CD | Powtarzalne wdrożenie aplikacji i test self-healing |
| 8. Platform Engineering | Współdzielone szablony, onboarding projektów, dashboard, dokumentacja | Dodanie kolejnej aplikacji według wspólnego standardu |

Backup i podstawowe zabezpieczenia zaczynają się przed wdrażaniem ważnych usług, nie dopiero na końcu. Etapy mogą być iteracyjne. Nie ustalamy jeszcze terminów ani alokacji zasobów.

## Organizacja repozytorium

README jest punktem wejścia i opisem koncepcji. W miarę realizacji wydzielimy `docs/architecture/`, `docs/adr/` (decyzje i uzasadnienia), `docs/runbooks/`, `ROADMAP.md`, `terraform/`, `ansible/`, `jenkins/`, `compose/`, `monitoring/`, `security/` oraz opcjonalnie `kubernetes/`, `helm/`, `gitops/`. Nie tworzymy pustych katalogów ani konfiguracji przed uzgodnieniem szczegółów.

Repozytorium jest publiczne. Nie zapisujemy sekretów, kluczy, tokenów, rzeczywistej adresacji, prywatnych danych, surowych logów ani stanów Terraform. Ustalenia zmieniamy poprzez commity lub PR; decyzje istotne architektonicznie dokumentujemy wraz z kontekstem i konsekwencjami.

## Otwarte decyzje

- Dobór sprzętu, RAM, dysków, systemów i alokacji zasobów po zakupie.
- Rzeczywista topologia sieci, izolacja środowisk, sposób dostępu i magazyn kopii.
- Wybór pierwszego projektu do integracji i analiza istniejących pipeline'ów przed zmianami.
- Dobór narzędzi IaC, sekretów i monitoringu po weryfikacji wymagań.
- Zasady promocji wydań, testów akceptacyjnych, aktualizacji i rollbacku.
- Ocena potrzeby i kosztu laboratorium Kubernetes po uruchomieniu podstawowego CI/CD.

Poza zakresem początkowym: usługi smart home, rozbudowana prywatna chmura, klaster HA i migracja produkcji do Kubernetes. Immich pozostaje opcjonalny i wymaga niezależnej izolacji danych oraz backupu.
