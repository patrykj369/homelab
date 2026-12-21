# Runbook — Proxmox VE: hardening, powiadomienia i kopia konfiguracji (2026-12-20)

> Stan faktyczny z sesji 17 i 20 grudnia; poprzednia instalacja: [foundation](2026-12-15-proxmox-foundation.md). Role „compute” i „management” są neutralnymi etykietami, nie nazwami DNS. Nie publikujemy adresacji, kont osobistych, identyfikatorów urządzeń, surowych logów ani sekretów.

## Odbiór podstawowy

- Dell OptiPlex 5080 Micro, Proxmox VE 9.3.1, kernel 7.0.14-34-pve. Po kontrolowanym shutdown i odłączeniu/przywróceniu zasilania automatyczny start potwierdzony 17 grudnia (nie testowano odcięcia zasilania pracującego hosta).
- 20 grudnia: brak jednostek failed; chrony, fstrim.timer, smartmontools i SSH aktywne; storage local, local-lvm, backup-local dostępne. Nie oznacza to pełnego testu usług ani HA.
- SMART: SATA BX500 480 GB — PASSED, 36°C, szac. 99% trwałości, 7571 h, 178 nieoczekiwanych zaników; NVMe PM991a 256 GB — PASSED, 26°C, 3% zużycia, 1505 h, 43 nieprawidłowe wyłączenia, zero błędów integralności. Historyczne maksimum SATA 70°C i 567 przejść zarządzania termicznego NVMe wymagają obserwacji pod obciążeniem. Dell SMM temp8 nadal podejrzany odczyt, nie wyłączano chłodzenia ani sterownika.
- Lokalna kosmetyczna modyfikacja komunikatu o subskrypcji UI (17 grudnia) została wykonana poza mechanizmem licencjonowania. Nie stanowi licencji, może zostać nadpisana aktualizacją; nie utrwalamy patcha w kodzie repozytorium.

## Dostęp administracyjny

- Indywidualne konto w realm PVE z rolą Administrator na /, bez bezpośredniego konta shell Linux; TOTP i kody odzyskiwania skonfigurowane 17 grudnia.
- root@pam pozostawiony jako awaryjny dostęp GUI; TOTP i recovery skonfigurowane 20 grudnia. Logowanie oboma kontami z TOTP przetestowane. Kody zapisywać poza Git w menedżerze sekretów i kopii offline; fizyczny test odzyskania pozostaje otwarty.
- SSH root z dedykowanym kluczem ED25519 zabezpieczonym passphrase z zaufanej stacji. Logowanie hasłem wyłączone, kluczem działa (także po firewallu/2FA). Lokalna konsola PAM pozostaje niezależna od TOTP w GUI. Nie blokować root bez uzgodnionego, przetestowanego dostępu zastępczego.

Drop-in /etc/ssh/sshd_config.d/00-homelab-hardening.conf (bez danych wrażliwych):

~~~text
PermitRootLogin prohibit-password
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitEmptyPasswords no
~~~

Przed zmianą SSH: zachować istniejącą sesję oraz dostęp lokalny, zweryfikować konfigurację przez `sshd -t`; sprawdzić wynik `sshd -T`, po zmianie przetestować nowe połączenie. Nie publikować kluczy ani plików authorized_keys.

## Firewall hosta

Klasyczny firewall Proxmox (nftables No), Datacenter Firewall Yes, node Firewall Yes; polityka wejściowa DROP, wyjściowa ACCEPT, forward ACCEPT (nie jest to filtracja ruchu VM). Reguły węzła w poniższej kolejności. Placeholdery są celowo niepoprawne jako wartości IP — uzupełnić lokalnie, nigdy w publicznym Git.

| Kolejność | Kierunek / akcja | Protokół | Źródło | Port docelowy |
|---|---|---|---|---|
| 0 | IN ACCEPT | TCP | ADMIN_WORKSTATION_IP/32 | 22 |
| 1 | IN DROP | TCP | dowolne | 22 |
| 2 | IN ACCEPT | TCP | MANAGEMENT_LAN_CIDR | 8006 |
| 3 | IN DROP | TCP | dowolne | 8006 |
| 4 | IN ACCEPT | Ping (ICMP echo request) | MANAGEMENT_LAN_CIDR | — |

Stacja ma stały lokalny adres; nie publikujemy go. Wbudowane wyjątki Proxmox dla usług zarządzania pozostają (np. VNC, SPICE, migracja); jawne reguły 22/8006 występują przed tymi wyjątkami. Zachowano NDP, established/related, smurfs. IPv6: nowe połączenia TCP 22 i 8006 blokowane przez reguły ogólne; nie wyłączano IPv6.

Odbiór: nowe sesje SSH oraz TCP 8006 i ping ze stacji administracyjnej OK, symulacje SSH z innej stacji DROP, GUI z LAN ACCEPT, GUI spoza LAN DROP; aktywne łańcuchy IPv4/IPv6 sprawdzone przez `iptables -S PVEFW-HOST-IN` oraz `ip6tables -S PVEFW-HOST-IN`. Symulacja nie zastępuje testu z fizycznego urządzenia.

Przed zmianą adresacji/VLAN: przygotować nową regułę, zachować dostęp konsolowy i otwartą sesję, testować nowy dostęp przed usunięciem starego. Awaryjnie lokalnie jako root: `pvesh set /cluster/firewall/options --enable 0`; po naprawie ponownie włączyć i sprawdzić. Nie wystawiać portów do Internetu. Testy niezależnego klienta i konsoli pozostają otwarte.

## Powiadomienia

Datacenter → Notifications: oddzielny target SMTP przez Gmail, STARTTLS/587, uwierzytelnienie dedykowanym hasłem aplikacji (2FA dostawcy), odbiorca z profilu indywidualnego administratora. Nie zapisywać adresu, hasła, tokenów ani zrzutów formularzy. Domyślny matcher przekazuje wszystkie obsługiwane zdarzenia do nowego targetu; poprzedni sendmail target nie jest wybrany. Docelowo dedykowane konto pocztowe zamiast prywatnego nadawcy.

Test targetu i test przekazania wiadomości lokalnej do root zakończone odbiorem e-mail:

~~~bash
printf 'Subject: HomeLab test\n\nSystem notification test.\n' | /usr/sbin/sendmail root
~~~

smartd używa `DEVICESCAN -d removable -n standby -m root -M exec /usr/share/smartmontools/smartd-runner`. Oba dyski zarejestrowane w logu. Potwierdzono routing system-mail, a nie rzeczywistą awarię dysku; okresowe self-testy i niezależny monitoring pozostają otwarte. Nie ograniczać matchera tylko do error: system-mail ma severity unknown. SMTP target nie gwarantuje dostawy podczas awarii łącza.

## Backup konfiguracji hosta

Lokalny skrypt Bash z Python sqlite3 (3.46.1 na hoście) wykonuje spójną kopię bazy pmxcfs poprzez SQLite backup API + integrity_check, archiwizuje /etc (bez wirtualnego /etc/pve), opcjonalnie /root/.ssh, /root/.forward, /usr/local/sbin, listy pakietów i wersji. To kopia konfiguracyjna, nie obraz systemu ani dane VM/CT. Weryfikacja tar i SHA-256, mountpoint guard, blokada flock, umask 077, katalog 0700, pliki 0600, usuwanie plików o właściwym prefiksie po 30 pełnych dobach; praca na lokalnym dodatkowym SSD, w odrębnym katalogu host-config poza dump.

Kod referencyjny (zanonimizowany wariant wdrożonego skryptu, z neutralną etykietą archiwum): [backup/host-config](../../backup/host-config/README.md). Timer daily 03:00 czasu lokalnego, Persistent=true; OnFailure uruchamia usługę alertową przekazującą mail do lokalnego root. Wykonano pierwszy ręczny backup i kolejne uruchomienie oneshot przez systemd: integrity_check OK, checksum OK, kod 0; pierwsze archiwum ok. 620 KiB. Ręczne wywołanie usługi alertowej dostarczyło e-mail (nie jest testem przejścia OnFailure). Pierwsze planowe wykonanie 21 grudnia o 03:00 — do weryfikacji. Retencja skonfigurowana, nie testowano wygasłych plików.

### Otwarty odbiór i ryzyka

- [ ] Pierwszy cykl timera, kontrola wieku kopii i OnFailure przy kontrolowanej awarii oraz test retencji na fikcyjnych danych.
- [ ] Odtworzenie konfiguracji na odizolowanym środowisku testowym; baza config.db wymaga procedury recovery pmxcfs, nie nadpisywać żywego systemu. Test odtworzenia VM/CT oddzielnie.
- [ ] Szyfrowana i niezależna kopia poza hostem (Restic zgodnie z ADR); lokalne archiwa nie są zaszyfrowane, zawierają sekrety, SHA-256 to kontrola integralności, nie podpis. Nie umieszczać w Git ani wysyłać mailem.
- [ ] Silniejsze sprawdzenie tożsamości zamontowanego nośnika (UUID prywatnie), nie tylko mountpoint.
- [ ] Test lokalnej konsoli i blokady z fizycznego klienta, ocena MMIO/SMT, anomalia SMM, cykliczne SMART/TRIM.
- [ ] Management: Dell OptiPlex 3040 zamiast Fujitsu; wstępna diagnostyka dysku i instalacja Debian wykonane 2026-12-21; docelowy RAM i hardening pozostają otwarte. [Runbook Debian](2026-12-21-debian-foundation.md). Router MikroTik hAP ax² wybrany, migracja LAN/VLAN, Tailscale i Back To Home przed docelowym wdrożeniem usług.

Dokumentacja producenta: [Proxmox VE guide](https://pve.proxmox.com/pve-docs/), [SQLite backup API](https://docs.python.org/3/library/sqlite3.html#sqlite3.Connection.backup).
