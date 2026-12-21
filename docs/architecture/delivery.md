# Software Delivery, CI/CD i Kubernetes

[← HomeLab](../../README.md) · [Roadmap](../../ROADMAP.md)

## Model dostarczania oprogramowania

1. Zmiana kodu w GitHub uruchamia pipeline (początkowo polling lub bezpieczny mechanizm wyzwalania).
2. Jenkins Controller deleguje zadanie do izolowanego Agenta.
3. Agent buduje aplikację i uruchamia testy jednostkowe, integracyjne oraz analizę bezpieczeństwa.
4. Po spełnieniu bramek jakości publikuje wersjonowany obraz do GHCR; docelowo SBOM, raporty i podpis.
5. Jenkins proponuje zmianę digestu obrazu i konfiguracji Helm w GitOps poprzez PR. Argo CD synchronizuje zatwierdzony stan z Kubernetes; po wdrożeniu wykonywane są smoke testy, testy E2E i wybrane DAST.
6. Zatwierdzony artefakt jest promowany bez ponownego budowania do kolejnych środowisk przez zmianę deklaratywnej konfiguracji. Produkcja pozostaje niezależna od HomeLab; szczegóły infrastruktury docelowej określa aplikacja. Promocja PROD wymaga zatwierdzonego PR.
7. Weryfikacja działania, monitoring, historia wdrożeń i procedura rollbacku. Migracje baz danych wymagają osobnego planu kompatybilności i odtwarzania.

Dostęp do produkcji jest odseparowany od zwykłego CI. Nie uruchamiamy niezaufanego kodu z publicznych pull requestów na uprzywilejowanym domowym runnerze. Zachowujemy istniejące pipeline'y aplikacji, dopóki ich ewentualna migracja nie zostanie osobno uzgodniona.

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

## CI/CD i GitOps

- Jenkins wykonuje CI: build, testy, skanowanie, publikacja obrazu do GHCR i propozycja zmiany konfiguracji GitOps. Nie posiada kubeconfig ani uprawnień administracyjnych PROD.
- Argo CD TEST w HomeLab oraz niezależna instancja Argo CD w każdym zewnętrznym klastrze produkcyjnym zarządzanym przez aplikację. Instancje pobierają deklaracje z Git, a kubelet pobiera obrazy z GHCR. TEST może synchronizować automatycznie; PROD wyłącznie ze ścieżki/gałęzi chronionej, po akceptacji PR. Promocja tego samego digestu, bez ponownego budowania. Produkcja nie zależy od dostępności Jenkins ani HomeLab.
- Osobne uprawnienia repozytoriów i GHCR, minimalny RBAC, oddzielne sekrety TEST/PROD. Rollback poprzez Git revert i sprawdzenie zgodności migracji bazy.
- Konfiguracja GitOps aplikacji należy do jej prywatnego repozytorium lub wydzielonego repozytorium GitOps. W HomeLab pozostają bootstrap Argo CD TEST i współdzielone usługi platformy.

## Kompetencje i docelowe możliwości

Poniższa mapa opisuje obszary kompetencji, nie kolejność wdrażania. Jedyną obowiązującą kolejność i kryteria odbioru określa [ROADMAP.md](../../ROADMAP.md).

| Obszar | Zakres | Kryterium ukończenia |
|---|---|---|
| Sprzęt | Zakup, rozbudowa, diagnostyka, decyzje o zasobach | Zweryfikowane hosty gotowe do instalacji |
| Fundament | Linux, wirtualizacja, sieć, prywatny dostęp, hardening, minimalny monitoring i backup | Bezpieczny dostęp i sprawdzona kopia konfiguracji |
| IaC | Git, Terraform/OpenTofu, Cloud-Init, Ansible | Odtworzenie testowej VM i konfiguracji z kodu |
| Kubernetes Foundation | K3s, dostęp API, RBAC, ingress/TLS, storage, namespace, limity, Helm, Argo CD | Przykładowa aplikacja wdrażana deklaratywnie z Git; test odtworzenia klastra |
| CI/CD | Jenkins Controller/Agent, JCasC, build, testy, GHCR, GitOps | Projekt referencyjny trafia automatycznie do TEST zgodnie z kontraktem aplikacji |
| DevSecOps | SAST, SCA, sekrety, SBOM, podpisy, quality gates, DAST | Niezgodny artefakt zostaje zablokowany przed promocją |
| Utrzymanie | Monitoring, alerty, logi, aktualizacje hostów, backup, rollback | Wykrycie awarii i zmierzony test odtworzenia |
| Release Engineering | Wersjonowanie, symulowane instalacje on-premises, Aftory, regresja Ceremoniale | Test scenariusza wydania, aktualizacji i awarii |
| Kubernetes Advanced | Rolling updates, self-healing, autoscaling w granicach zasobów, NetworkPolicy, testy awarii, GitOps rollback | Zweryfikowana odporność aplikacji na restart podów i kontrolowana aktualizacja |
| Platform Engineering | Współdzielone szablony, onboarding projektów, dashboard, dokumentacja | Dodanie kolejnej aplikacji według wspólnego standardu |

Backup i podstawowe zabezpieczenia zaczynają się przed wdrażaniem ważnych usług, nie dopiero na końcu. Etapy mogą być iteracyjne. Nie ustalamy jeszcze terminów ani alokacji zasobów.
