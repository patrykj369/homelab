# ADR — Zarządzanie sekretami HomeLab / VPS
Data: 2026-12-08. Status: zaakceptowana decyzja projektowa; implementacja i odbiór pozostają otwarte.

## Kontekst i decyzja

Standard platformy: K3s TEST w HomeLab, niezależne klastry produkcyjne aplikacji, Jenkins CI w HomeLab, Argo CD w każdym klastrze. Produkcja nie zależy od domowego magazynu sekretów. Na początkowym etapie platformy nie wdrażamy centralnego Vault/OpenBao ani External Secrets Operator; wrócimy do nich w przypadku potrzeby dynamicznych sekretów, audytu lub integracji z zewnętrznym magazynem.

| Obszar | Rozwiązanie |
| --- | --- |
| Kubernetes / GitOps | Sealed Secrets (kontroler w każdym klastrze, kubeseal na stacji administracyjnej) |
| Sekrety hostów, Ansible, Terraform | SOPS + age, osobne klucze i odbiorcy per środowisko |
| CI | Jenkins Credentials, zakres per projekt/folder i minimalne uprawnienia |
| Materiały administracyjne i odzyskiwania | Bitwarden (istniejąca licencja, wybór zatwierdzony), niezależna zaszyfrowana kopia offline |
| Magazyn Kubernetes | szyfrowanie Secrets at rest w K3s, preferowany secretbox po potwierdzeniu zgodności wersji |

## Zasady przepływu

- Każdy klaster ma własną parę kluczy Sealed Secrets; używamy zweryfikowanego publicznego certyfikatu właściwego klastra oraz domyślnego ścisłego zakresu nazwa + namespace. W prywatnym repozytorium GitOps zapisujemy wyłącznie zaszyfrowane SealedSecret, nigdy zwykłe Secret z data/stringData. Publiczny HomeLab zawiera dokumentację i niesekretne szablony, nie rzeczywiste manifesty środowisk, klucze ani adresację.
- Argo CD synchronizuje manifesty, kontroler odszyfrowuje je wewnątrz klastra, a aplikacje korzystają z Kubernetes Secret. Kontroler i jego CRD, namespace, poświadczenia bootstrap oraz gotowe Secret muszą istnieć przed synchronizacją zależnych workloadów, w tym PreSync Job migracji; oddzielna aplikacja GitOps i jawna bramka gotowości zamiast polegania na samych sync waves pomiędzy fazami.
- Sealed Secrets: poświadczenia PostgreSQL, SMTP, API, cloudflared, imagePullSecrets, opcjonalne klucze TLS (lub cert-manager). Argo CD musi dostać początkowe poświadczenia prywatnego Git poza zależną synchronizacją. Tailscale rejestrować bezpiecznie na hostach, z ograniczonymi tokenami; Restic otrzymuje osobne poświadczenia dla repozytoriów i ról.
- SOPS + age: szyfrujemy wyłącznie potrzebne wartości; klucze prywatne poza Git i poza zwykłym CI. Terraform state może zawierać sekrety mimo sensitive=true: przechowywać w chronionym, szyfrowanym backendzie z kontrolą dostępu, nie w publicznym repo. Unikać przekazywania sekretów przez argumenty CLI, logi, artefakty i build args.
- Jenkins: GitHub App lub minimalne poświadczenia Git/GHCR do CI, oddzielne od poświadczeń odczytu PROD. Brak kubeconfig PROD, kluczy Sealed Secrets/age PROD i danych aplikacji PROD. Zaufane izolowane agenty; maskowanie logów nie jest granicą bezpieczeństwa.
- RBAC minimalny, separacja namespace i tożsamości, bez udostępniania Secret frontendowi. Szyfrowanie K3s at rest nie chroni przed uprawnionym odczytem API ani przejęciem hosta. Ograniczyć dostęp do datastore, PVC i kluczy. Rotacja poświadczeń okresowo oraz natychmiast po incydencie; zmiana Secret w zmiennej środowiskowej wymaga kontrolowanego restartu poda. Odnowienie klucza kontrolera nie zastępuje rotacji hasła aplikacji.

## Bootstrap i Disaster Recovery

1. Przygotować bezpieczny dostęp administracyjny i K3s z szyfrowaniem danych; w razie odtwarzania datastore zabezpieczyć także token serwera i materiały szyfrowania zgodnie z dokumentacją K3s.
2. Zainstalować kontroler Sealed Secrets i odtworzyć wszystkie potrzebne klucze szyfrujące danego klastra przed odszyfrowaniem starych manifestów. Klucze backupować po zmianie/odnowieniu, przechowywać zaszyfrowane poza klastrem i niezależnie od dostępności HomeLab.
3. Uruchomić Argo CD z minimalnymi poświadczeniami Git, odtworzyć sekrety i zweryfikować gotowość przed migracją i startem workloadów. Odtworzyć dane i klucze aplikacji zgodnie z jej własnym planem DR.
4. Zachować niezależny zestaw odzyskiwania: klucze age i Sealed Secrets TEST/PROD, poświadczenia bootstrap Git/GHCR/administracyjne, hasła Restic, instrukcje i dostęp awaryjny do dostawcy. Hasło Restic nie może istnieć wyłącznie w backupie, który ono otwiera. Oddzielić klucze od kopii danych i ograniczyć dostęp do obu. Nie zapisywać wartości w dokumentacji.
5. Odbiór na fikcyjnych danych: sprawdzić odrzucenie sekretu TEST w PROD, brak plaintextu w Git/logach, szyfrowanie datastore, kolejność PreSync, rotację i ponowny start, odtworzenie na nowym klastrze bez działającego HomeLab. Powiązać test z comiesięcznym testem backup/restore. Brak testów runtime w tej decyzji.

## Referencje
- [Sealed Secrets](https://github.com/bitnami-labs/sealed-secrets)
- [SOPS](https://getsops.io/)
- [K3s Secrets Encryption](https://docs.k3s.io/security/secrets-encryption)
- [Argo CD Secret Management](https://argo-cd.readthedocs.io/en/stable/operator-manual/secret-management/)
- [Jenkins Credentials](https://www.jenkins.io/doc/book/using/using-credentials/)
- [ADR CI/CD i backupy](2026-12-08-ci-cd-backup.md)
