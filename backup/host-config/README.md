# Host configuration backup — wariant referencyjny

Wdrożenie 2026-12-20 opisuje [runbook](../../docs/runbooks/2026-12-20-proxmox-hardening.md). Kod odtwarza sprawdzoną lokalnie logikę backupu, z neutralną etykietą archiwum/alertów i opcjonalnym prywatnym plikiem środowiska. Wariant publiczny nie został jeszcze uruchomiony na docelowym hoście; nie zastępuje istniejącej instalacji. Zmiany produkcyjne wymagają osobnego odbioru.

## Wymagania i instalacja (ręczna, na czystym hoście)

- Proxmox VE, Python 3 z sqlite3, GNU tar/find, util-linux (flock, mountpoint), działający lokalny sendmail i matcher powiadomień.
- Weryfikacja rzeczywistego mountu dodatkowego SSD w /mnt/pve/backup-local. Sam mountpoint nie weryfikuje tożsamości dysku.
- Skrypty jako root, nie uruchamiać na niezaufanym runnerze. Z katalogu tego runbooka:

~~~bash
install -m 0700 homelab-host-backup homelab-host-backup-alert /usr/local/sbin/
install -m 0644 *.service *.timer /etc/systemd/system/
bash -n /usr/local/sbin/homelab-host-backup
bash -n /usr/local/sbin/homelab-host-backup-alert
systemd-analyze verify /etc/systemd/system/homelab-host-backup*
systemctl daemon-reload
systemctl start homelab-host-backup.service
journalctl -u homelab-host-backup.service -n 30 --no-pager
systemctl enable --now homelab-host-backup.timer
systemctl list-timers homelab-host-backup.timer
~~~

Domyślna etykieta pliku to compute. Jeżeli instalacja już istnieje, zachować lokalną etykietę przez prywatny plik /etc/default/homelab-host-backup (HOMELAB_NODE_LABEL, uprawnienia 0600) przed zmianą skryptu; inaczej wcześniejsze pliki nie zostaną objęte retencją. Nigdy nie commitować tego pliku. Zmian etykiety, ścieżek i harmonogramu nie wykonywać bez sprawdzenia istniejących backupów.

## Weryfikacja i odzyskiwanie

~~~bash
cd /mnt/pve/backup-local/host-config/
sha256sum -c -- *.sha256
systemctl start homelab-host-backup-alert.service
~~~

Ręczny start alertu powinien dostarczyć wiadomość testową o błędzie; nie dowodzi automatycznego OnFailure. Zweryfikować pierwszy planowy cykl 03:00, retencję na sztucznych plikach i kontrolowany test OnFailure. Nie wymuszać awarii na działającym storage.

Archiwum zawiera sekrety (także SQLite, klucze i pliki /etc) i nie jest szyfrowane. Nie pobierać go do publicznego repo, nie wysyłać mailem. SHA-256 wykrywa przypadkowe uszkodzenia, nie uwierzytelnia archiwum. Kopia na tym samym serwerze nie jest DR. W perspektywie: niezależna szyfrowana kopia i monitoring wieku backupów.

Odtwarzanie wyłącznie na izolowanym hoście testowym: zweryfikować checksum i listę zawartości, rozpakować do katalogu staging 0700, sprawdzić bazę SQLite. Odtworzenie pmxcfs zgodnie z dokumentacją Proxmox na nowej instalacji bez działających VM/CT (zatrzymać pve-cluster, zastąpić bazę z uprawnieniami 0600, zweryfikować konfigurację nazwy hosta, sieci i certyfikatów przed restartem). Nie rozpakowywać /etc bezpośrednio na działającym hoście. Oddzielnie odtworzyć dane VM/CT, których tu nie ma. Pełny test DR pozostaje otwarty.

[Proxmox VE Administration Guide — Recovery](https://pve.proxmox.com/pve-docs/).
