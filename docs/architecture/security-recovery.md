# Security, backup i Disaster Recovery

[← HomeLab](../../README.md) · [Roadmap](../../ROADMAP.md)

## Zarządzanie sekretami — zaakceptowany plan

- Sealed Secrets i kubeseal dla GitOps: oddzielny kontroler i klucze w K3s TEST i PROD; aplikacje konsumują zwykłe Kubernetes Secrets. Argo CD nie odszyfrowuje manifestów. Włączyć szyfrowanie Secrets at rest w K3s (preferowany secretbox po potwierdzeniu wersji).
- SOPS + age dla sekretów hostów, Ansible i Terraform; oddzielne klucze i dostęp per środowisko. Jenkins Credentials wyłącznie dla CI, bez sekretów aplikacji PROD ani kluczy odszyfrowujących PROD.
- Materiały odzyskiwania i hasła administracyjne w Bitwarden (zatwierdzony wybór, istniejąca licencja), z niezależną zaszyfrowaną kopią offline. Klucze Sealed Secrets, age, token K3s, poświadczenia bootstrap i hasła Restic dostępne także po utracie obu hostów; nie przechowywać hasła wyłącznie w kopii, którą otwiera.
- Sekrety i ich klucze nie trafiają do publicznego repozytorium. Zaszyfrowane manifesty środowisk w prywatnym GitOps; bez plaintextu w Git, logach i artefaktach. Kontroler i wymagane Secret gotowe przed PreSync migracji; test rotacji oraz odtworzenia klastra bez HomeLab.
- Vault/OpenBao i External Secrets Operator pozostają poza MVP. Szczegóły: [ADR — zarządzanie sekretami](../adr/2026-12-08-secrets-management.md).

## Backup, retencja i Disaster Recovery

- HomeLab utrzymuje kopie konfiguracji hostów, VM, Jenkins oraz niezależny magazyn zaszyfrowanych kopii aplikacji (Restic; pg_dump dla PostgreSQL). Preferowany transfer inicjowany z HomeLab i minimalne uprawnienia; źródłowy VPS nie ma praw do usuwania niezależnej kopii.
- Platforma monitoruje poprawność i wiek kopii, ponawia transfer po awarii łączności, zapewnia miejsce na izolowane testy odtworzenia. Nie kopiujemy danych PROD do zwykłego DEV/TEST.
- Aplikacje definiują własny zakres danych, harmonogram, retencję, RPO/RTO, procedury odzyskiwania i wymagania prawne. Ustalenia Ceremoniale zapisano w jego dokumentacji wdrożeniowej. Politykę kopii samego HomeLab ustalimy niezależnie, odpowiednio do ról usług.
- Aktualizacja 2026-12-10: dla pierwszego projektu dostawca potwierdził zasadniczą kompatybilność VPS z K3s oraz możliwość użycia dodatkowego sieciowego magazynu kopii. Odbiór rzeczywisty, w tym CNI, pozostaje otwarty. HomeLab pobiera szyfrowane kopie z wydzielonego magazynu przez ograniczone połączenie Tailscale; nie zakłada, że snapshot VPS obejmuje osobny dysk. Testy transferu, opóźnień i odtwarzania pozostają w etapach 08/09/11. Szczegóły konkretnego VPS i warunki jego zakupu pozostają w prywatnym repozytorium aplikacji.
- Szczegóły interfejsu: [ADR CI/CD i backupy](../adr/2026-12-08-ci-cd-backup.md).

## Stan i weryfikacja

- Network: aktualizacja systemu i firmware, podstawowy hardening i weryfikacja łączności po migracji; dostęp administracyjny pozostaje prywatny. Wykonano kopie binarne i eksporty tekstowe przed zmianami i po migracji, przechowywane poza routerem. Odtworzenie kopii przedmigracyjnej potwierdzono; końcowej kopii nie odtwarzano na działającej sieci. Automatyzacja i niezależna weryfikacja kopii to kolejny etap. Surowe pliki konfiguracyjne nie są publikowane. [Runbook](../runbooks/2026-12-30-mikrotik-cutover.md).

- Compute: podstawowy hardening, firewall, TOTP i SSH ED25519, powiadomienia i lokalna kopia konfiguracji są wdrożone. [Runbook](../runbooks/2026-12-20-proxmox-hardening.md).
- Management: SSH ED25519, zakaz root i haseł, nftables, SMART/TRIM, automatyczne aktualizacje Debian Security i SMTP. Szyfrowane repozytorium Restic, timer 03:00, retencja 30 dni, odtworzenie trzech plików i kontrolowany alert systemd zweryfikowane. [Runbook](../runbooks/2026-12-23-debian-hardening-backup.md) · [szablony](../../backup/management-config/README.md).
- Compute: lokalne archiwa konfiguracji zawierają wrażliwe dane i nie są zaszyfrowane; odtworzenie, rzeczywisty cykl timera i kontrolowany OnFailure pozostają otwarte.
- Management: jedyny SSD zawiera system i zaszyfrowane repozytorium; plik hasła root:root 0600 jest wykluczony z kopii, niezależny sekret w Bitwarden. System nie jest szyfrowany, więc dostęp do dysku/hosta nadal stanowi ryzyko, nawet przy szyfrowaniu repozytorium. Po montażu szafy dodatkowe repozytorium na compute; transport, uprawnienia, niezależne klucze i odtwarzanie do odbioru. Kopia lokalna nie jest DR; oba hosty w tej samej lokalizacji nie chronią przed utratą lokalizacji. Pierwsze planowe wykonanie, rzeczywiste wygasanie kopii i niezależna kopia nadal otwarte.
