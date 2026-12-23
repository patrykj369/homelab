# Runbook — Debian management: hardening, monitoring i backup (2026-12-22–23)

[← Dokumentacja](../README.md) · [Roadmap](../../ROADMAP.md) · [Instalacja 21 grudnia](2026-12-21-debian-foundation.md)

**Status:** podstawowa konfiguracja lokalna i testy funkcjonalne zakończone. Nie jest to odbiór całej infrastruktury ani deklaracja DR. Wyniki są zanonimizowane, bez eksportu prywatnej konfiguracji.

## 22 grudnia — utrzymanie i bezpieczeństwo

- Po powrocie zasilania potwierdzono SSH, statyczną adresację, DNS, NTP (strefa Europe/Warsaw) i APT; brak jednostek failed.
- Narzędzia diagnostyczne: curl, wget, git, rsync, jq, htop, tree, lsof, dnsutils, traceroute, tcpdump, ethtool, pciutils, usbutils, smartmontools, lm-sensors, unzip, ca-certificates, bash-completion.
- Intel microcode z non-free-firmware: zainstalowana wersja była aktualna względem repozytorium, initramfs zawiera mikrokod. CPU zgłaszał GDS bez dostępnej mitygacji mikrokodem. Wprowadzono `gather_data_sampling=force` w GRUB, z kopią konfiguracji, update-grub i restartem. Wynik: `Mitigation: AVX disabled, no microcode`. Wyłączenie AVX/AVX2 ogranicza kompatybilność i wydajność niektórych aplikacji; zaakceptowane dla roli management, nie jest to decyzja dla compute.
- SMART: ogólny stan PASSED, dwa krótkie self-testy bez błędów. smartmontools aktywny; urządzenie nie udostępnia atrybutów 197/198, a model nie został rozpoznany w bazie smartd. Nie interpretuje się tego automatycznie jako awarii ani gwarancji kondycji. Ręczny TRIM na EFI, /boot i root LVM zakończony sukcesem, tygodniowy fstrim.timer aktywny po restarcie.
- Aktualizacje: unattended-upgrades skonfigurowane dla origin Debian / trixie-security / Debian-Security, bez automatycznych restartów i autoremove. Włączono apt-daily.timer oraz apt-daily-upgrade.timer. Dry-run potwierdził filtr źródeł i brak pakietów do aktualizacji w tamtej chwili. Aktualizacje spoza security pozostają ręczne.
- SMTP: msmtp + msmtp-mta, Gmail port 587 STARTTLS z weryfikacją CA, odrębne hasło aplikacji; root-only konfiguracja 0600, alias root. Test sendmail dotarł do skrzynki. Sekrety odtwarzania przechowywać niezależnie w Bitwarden. Brak danych dostępowych w Git.

## Hardening SSH i firewall

Dedykowany klucz ED25519 chroniony passphrase, prywatny klucz na stacji administracyjnej, katalog .ssh 0700 i authorized_keys 0600. Najpierw pozytywny test klucza i sudo; następnie kopia konfiguracji, drop-in sshd i walidacja `sshd -t`, `sshd -T`, reload bez zamykania istniejącej sesji.

| Dyrektywa | Wartość |
|---|---|
| PermitRootLogin | no |
| PubkeyAuthentication | yes |
| PasswordAuthentication, KbdInteractiveAuthentication, PermitEmptyPasswords | no |
| AuthenticationMethods | publickey |
| MaxAuthTries / LoginGraceTime | 3 / 30 |
| X11Forwarding / UsePAM | no / yes |
| LogLevel | VERBOSE |

Pozytywne logowanie kluczem, negatywne logowanie hasłem i root potwierdzone. Sudo nadal wymaga hasła konta. Model 2FA dla management pozostaje do oceny.

nftables: osobna tabela inet (bez globalnego flush), input i forward DROP, output ACCEPT, loopback oraz established/related ACCEPT, invalid DROP, ICMP i ICMPv6 dozwolone. Nowe TCP/22 tylko z prywatnego adresu stacji administracyjnej na interfejsie LAN, pozostałe nowe SSH odrzucane (także IPv6). Zapisano kopię, sprawdzono składnię, uruchomiono tymczasowy 5-minutowy timer rollback usuwający tabelę testową, wprowadzono reguły i sprawdzono nową sesję oraz DNS/APT. Po pozytywnym teście timer anulowano (samego rollbacku nie uruchomiono); reguły zapisano i włączono nftables. Restart potwierdził aktywność, reguły i nową sesję. Fizyczny test blokady z niezależnego klienta IPv4/IPv6 odłożono z powodu odłączonego compute. Przed zmianą adresacji, interfejsów, Docker, VPN i forwardingiem konieczny osobny przegląd i dostęp konsolowy.

## 23 grudnia — sprzęt i powiadomienia

| Test | Wynik |
|---|---|
| RAM | 2 × 8 GB SK Hynix DDR3L, 1600 MT/s; Linux ok. 15 GiB |
| memtester 4.7.1 | 12 GiB, mlock OK, 2 pełne cykle, wszystkie wzorce OK, kod 0, ok. 2 godziny |
| Zimny start | pozytywny według operatora; po pierwszym montażu wystąpił czarny ekran, kolejny restart pomógł, przyczyna nieustalona |
| Logi | EDAC bez ECC; bez zgłoszonych MCE/I/O w sprawdzonych logach. Journald zastąpił nieprawidłowo zamknięte pliki po odcięciu zasilania; SGX nieużywane |
| Temperatura końcowa | CPU 31°C, PCH 42°C w spoczynku |

Test w userspace nie obejmuje całej pamięci fizycznej. Pełny test offline i Secure Boot nadal otwarte.

SMART: domyślne DEVICESCAN z `-m root -M exec /usr/share/smartmontools/smartd-runner`; do próby tymczasowo dodano `-M test`, zrestartowano smartmontools. SMTP 250/EX_OK i odbiór wiadomości potwierdzone; po próbie usunięto parametr testowy i zrestartowano usługę. Odczyty SMART co ok. 30 min.
APT: `Unattended-Upgrade::Mail "root";` i `Unattended-Upgrade::MailReport "only-on-error";` potwierdzone przez apt-config; rzeczywisty raport błędu nie był testowany.

## Backup management (Restic 0.18.0)

- Decyzja: szyfrowane repozytorium lokalne na tym samym SSD na czas montażu szafy; dodatkowe repozytorium na compute po integracji. Nie chroni przed utratą dysku/hosta. Hasło w Bitwarden i pliku root:root 0600 wykluczonym z backupu; repozytorium i katalog konfiguracji 0700. Systemowy SSD nie ma szyfrowania at rest.
- Zakres: /etc, /usr/local/bin, /usr/local/sbin, authorized_keys konta administracyjnego oraz manifest pakietów (dpkg-query, apt-mark). Nie jest to obraz systemu ani kopia przyszłych danych aplikacji.
- Pierwszy snapshot: 586 plików, 178 katalogów, 1,735 MiB źródła, ok. 684 KiB zapisanych danych (całe repozytorium ok. 1,8 MiB). Sprawdzenie `check --read-data` bez błędów; w snapshotcie potwierdzono brak pliku hasła.
- Odtworzenie do izolowanego katalogu root-only z `--verify`: konfiguracja nftables, SSH i APT. Porównanie cmp wszystkich trzech plików z oryginałami: PASS. Nie testowano pełnej odbudowy hosta.
- Skrypt: fail-fast, umask 077, flock, manifest pakietów, snapshot, pełne check przed retencją i po niej, zakres host+tag, keep-within 30d względem najnowszego snapshotu i keep-last 1, prune. Ręczne wykonanie i wykonanie z systemd zakończone kodem 0; trzy snapshoty zachowane, brak kopii wystarczająco starych do testu usunięcia.
- Timer codziennie 03:00 (Persistent=true), aktywny; pierwsze wykonanie według harmonogramu jeszcze nie potwierdzone. Usługa oneshot z ograniczonym priorytetem CPU/I/O i timeout 15 min. Przy wzroście repozytorium przegląd częstotliwości pełnego check/prune i timeout.
- Szablon OnFailure wysyła nazwę hosta, usługi, czas i wskazówkę do lokalnego journalctl, nie pełne logi. Kontrolowana awaria osobnej tymczasowej jednostki (/usr/bin/false) uruchomiła ten sam handler, SMTP 250/EX_OK i odbiór Gmail potwierdzone. Stan awarii testu wyczyszczony. Nie wywoływano prawdziwego błędu backupu; konfiguracja jego OnFailure zweryfikowana przez systemctl show.
- [Zanonimizowane szablony i instrukcja](../../backup/management-config/README.md).

## Audyt końcowy (23 grudnia)

| Obszar | Wynik |
|---|---|
| systemctl --failed | 0 |
| ssh, nftables, smartmontools, fstrim, oba timery APT i timer backupu | active |
| RAM / swap | ok. 463 MiB użyte, 15 GiB dostępne wg free, swap 0 |
| Root | ok. 87 GiB dostępne, 2% wykorzystania |
| Load average | 0,01 / 0,03 / 0,06 (odczyt spoczynkowy) |
| Nasłuch TCP | jedynie SSH, IPv4 i IPv6; dostęp ogranicza firewall |
| Backup | Result=success, ExecMainStatus=0, OnFailure ustawione |
| APT | odświeżenie OK, 1 oczekująca aktualizacja bezpieczeństwa sudo; instalacja niepotwierdzona |
| GDS | Mitigation: AVX disabled, no microcode |

## Otwarte zadania

- [ ] Zainstalować aktualizację sudo i zweryfikować ponowne sudo/APT.
- [ ] Pierwszy planowy backup, rzeczywiste wygaśnięcie snapshotów, raport błędu unattended-upgrades.
- [ ] Pełny test RAM offline, Secure Boot, model 2FA, lokalna konsola oraz negatywny test SSH z niezależnego źródła IPv4/IPv6.
- [ ] Montaż RACK, MikroTik, switch, migracja adresacji, reguły dostępu i VPN; następnie niezależne składowanie kopii management na compute, test transferu oraz odtwarzania poza hostem.
- [ ] Przed IaC/Jenkins zatwierdzić alokację zasobów i odbiór fundamentów.

Nie publikujemy rzeczywistej adresacji, nazw użytkowników, numerów seryjnych, identyfikatorów kopii, kluczy, haseł, surowych logów ani zrzutów ekranu.
