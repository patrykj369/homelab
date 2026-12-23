# Backup konfiguracji management (Restic)

[← HomeLab](../../README.md) · [Runbook i testy](../../docs/runbooks/2026-12-23-debian-hardening-backup.md)

Zanonimizowany wzorzec działającego mechanizmu (Debian 13, Restic 0.18.0). Nazwy jednostek i ścieżki są przykładowe; nie jest to surowy eksport hosta. Wzorzec dodaje jawny warunek podstawienia konta i sprawdzenie authorized_keys. Nie wykonywać go bez adaptacji; nie instalować równolegle z istniejącym harmonogramem. Testy z runbooka dotyczą rzeczywistej implementacji, nie tego zmodyfikowanego wzorca.

| Plik | Rola |
|---|---|
| [homelab-management-backup](homelab-management-backup) | manifest, backup, check, retencja, check |
| [homelab-management-backup.service](homelab-management-backup.service) | oneshot z OnFailure |
| [homelab-management-backup.timer](homelab-management-backup.timer) | 03:00, Persistent |
| [homelab-service-alert](homelab-service-alert) | e-mail bez pełnych logów |
| [homelab-alert@.service](homelab-alert@.service) | szablon obsługi błędów |

## Wdrożenie na nowym hoście

1. Zapewnić Restic, flock (util-linux), działający sendmail i alias root, sprawdzić wysyłkę testową. Przygotować repozytorium i plik hasła w katalogach root-only 0700, hasło 0600. Zapisać hasło niezależnie (Bitwarden), nie w Git. Nie umieszczać pliku hasła pod inną nazwą w backupowanym katalogu.
2. Dostosować ADMIN_HOME, REPOSITORY, PASSWORD_FILE w prywatnej kopii skryptu; sprawdzić wykluczenie hasła. Na istniejącym hoście użyć jego istniejącego repozytorium, nie inicjalizować nowego bez decyzji. Przy pierwszym wdrożeniu: `sudo restic --repo /var/backups/restic-management --password-file /etc/restic/management.password init`.
3. Przejrzeć zakres (zawiera poufne dane /etc, w tym SMTP i klucze hosta; nigdy nie publikować). Instalacja po adaptacji:

```bash
sudo install -o root -g root -m 0700 homelab-management-backup /usr/local/sbin/
sudo install -o root -g root -m 0700 homelab-service-alert /usr/local/sbin/
sudo install -o root -g root -m 0644 homelab-management-backup.service /etc/systemd/system/
sudo install -o root -g root -m 0644 homelab-management-backup.timer /etc/systemd/system/
sudo install -o root -g root -m 0644 homelab-alert@.service /etc/systemd/system/
sudo bash -n /usr/local/sbin/homelab-management-backup
sudo bash -n /usr/local/sbin/homelab-service-alert
sudo systemd-analyze verify /etc/systemd/system/homelab-management-backup.{service,timer} /etc/systemd/system/homelab-alert@.service
sudo systemctl daemon-reload
```

4. Przed pierwszym uruchomieniem zweryfikować politykę retencji przez `restic forget --dry-run` z tymi samymi filtrami co w skrypcie; skrypt używa prune i usuwa wygasłe kopie. Następnie ręczne uruchomienie usługi, sprawdzenie Result, journal i snapshotów. Po sukcesie włączyć wyłącznie timer.
5. Odtworzyć wybrane niesekretne pliki do izolowanego, root-only katalogu (restore --include --target --verify); porównać cmp z oryginałami, nie nadpisywać systemu. Sprawdzić, że hasło nie występuje w snapshotcie. Usunąć po teście odszyfrowane dane z katalogu roboczego.
6. Kontrolowany test alertu przez osobną tymczasową jednostkę systemd-run z OnFailure=homelab-alert@homelab-backup-alert-test.service i /usr/bin/false; potwierdzić e-mail, reset-failed tylko jednostki testowej. Nie niszczyć repozytorium w celu testu. Zweryfikować pierwszy planowy backup i monitorować wiek ostatniej kopii.

## Ograniczenia

Retencja to 30 dni względem najnowszego snapshotu i co najmniej jedna najnowsza kopia, nie gwarancja 30 kopii ani RPO. Dane hosta nie są szyfrowane na dysku; hasło repozytorium jest dostępne lokalnie dla root. Zabezpieczyć host i niezależną kopię sekretów. Lokalny backup nie chroni przed utratą SSD, hosta ani przejęciem konta root. Po montażu dodatkowe repozytorium na compute; transport, uprawnienia, niezależne klucze i odtwarzanie wymagają osobnego odbioru. Przy większych danych dostosować częstotliwość check/prune i timeout. Nie backupujemy jeszcze danych aplikacyjnych ani całego systemu.
