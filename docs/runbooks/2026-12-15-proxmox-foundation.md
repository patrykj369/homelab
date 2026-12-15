# Runbook — instalacja i odbiór Proxmox VE na Dellu (2026-12-15)

> Stan faktyczny na koniec sesji 2026-12-15. Odbiór częściowy; konfiguracja ręczna, jeszcze nie zautomatyzowana w IaC. Źródło: wyniki poleceń i zrzuty z sesji instalacyjnej właściciela. Nie publikujemy surowych logów, numerów seryjnych, UUID, rzeczywistej adresacji ani nazw hostów. Polecenia odnoszą się do stanu tej instalacji; przed operacjami dyskowymi zawsze ponownie ustalić tożsamość urządzenia.

## 1. Instalacja i aktualizacja

- Dell OptiPlex 5080 Micro, Intel Core i5-10500T (6C/12T, VT-x), 32 GB RAM (31 GiB widoczne, 29 GiB dostępne po restarcie), 8 GiB swap.
- BIOS przygotowany wcześniej; Proxmox VE 9.3.1 z USB, ext4 + LVM-thin na Samsung PM991a 256 GB. Region Poland, Europe/Warsaw, klawiatura pl; statyczny IPv4 zarządzania przez Ethernet i lokalny router jako DNS/brama.
- Dostęp WWW na HTTPS/8006 w LAN działa. Nie skonfigurowano jeszcze docelowego dostępu prywatnego, indywidualnego konta, 2FA ani firewalla.
- Wyłączono PVE Enterprise i Ceph Tentacle Enterprise; dodano PVE No-Subscription (Debian Trixie). Pozostawiono Debian, updates i security. Bez modyfikacji interfejsu w celu ukrywania komunikatu subskrypcji.
- Ping do routera średnio 0,457 ms, do publicznego DNS 16,948 ms, w obu próbach 0% strat (po 4 pakiety). Rozwiązywanie nazwy download.proxmox.com i apt update prawidłowe.
- apt update wskazał 49 pakietów; apt full-upgrade zakończony bez widocznego błędu; restart z kernela 7.0.14-30-pve do 7.0.14-34-pve. Po restarcie systemctl --failed: 0 jednostek; apt list --upgradable: brak wyników.

Weryfikacja:

```bash
uname -r
pveversion
systemctl --failed
apt list --upgradable
lsblk -o NAME,SIZE,MODEL,TYPE,FSTYPE,MOUNTPOINTS
free -h
lscpu
```

## 2. CPU i mikrokod

- Pakiet intel-microcode 3.20260925.1~deb13u1 był już aktualny względem APT; aktywna rewizja 0x00000100.
- Początkowo GDS (Downfall) raportował Vulnerable. Konfiguracja kernela: CONFIG_MITIGATION_GDS nieustawione; CONFIG_MICROCODE=y; CONFIG_MITIGATION_MMIO_STALE_DATA=y.
- Wykonano kopię /etc/default/grub do /etc/default/grub.bak, dodano gather_data_sampling=force do GRUB_CMDLINE_LINUX_DEFAULT, wykonano update-grub i restart. Parametr potwierdzony w /proc/cmdline, GDS raportuje Mitigation: Microcode.
- MMIO Stale Data raportowało Clear CPU buffers; SMT vulnerable. SMT pozostaje aktywne (12 wątków). Przed niezaufanymi obciążeniami ocenić izolację i politykę SMT; nie uznawać hosta za w pełni zahardeningowany. Nie uruchamiać niezaufanych publicznych PR na uprzywilejowanych agentach.

```bash
apt policy intel-microcode
journalctl -k -b | grep -i microcode
cat /proc/cmdline
grep . /sys/devices/system/cpu/vulnerabilities/*
```

## 3. Dyski i magazyny

| Parametr | Samsung PM991a 256 GB (NVMe) | Crucial BX500 480 GB (SATA) |
|---|---|---|
| SMART | PASSED, 3% zużycia (szac. 97% pozostało) | PASSED, znormalizowane 99% pozostałej żywotności |
| Czas pracy przy diagnostyce | 1505 h | 7562 h, 7563 h przy pełnym teście |
| Błędy | 0 media/data integrity, 0 wpisów błędów | 0 realokacji, 0 CRC, brak zapisanych błędów |
| Testy | dwa krótkie bez błędów | rozszerzony: Completed without error, 0% remaining |
| Temperatura końcowa | 25,9°C (sensors) | 36°C (SMART RAW_VALUE) |
| Historyczne nieprawidłowe wyłączenia | 42 | 177 |

NVMe: root LV 69,2 GiB (ok. 67,6 GiB systemu plików), swap 8 GiB, LVM-thin 140,9 GiB, EFI/metadane/rezerwa. Przestrzeń VM na początku pusta.

SATA: istniejącą partycję NTFS usunięto w GUI, utworzono Directory/ext4 na dodatkowym SSD i dodano storage. Rezerwę ext4 zmniejszono z 5% do 1% (około 416,7 → 435 GiB dostępnych, 439 GiB całego systemu plików). Nie powtarzać Wipe Disk na działającej konfiguracji — operacja niszczy dane.

```bash
# Zastosowane ustawienia Proxmoxa
pvesm set backup-local --content backup --is_mountpoint 1
pvesm set local --content import,iso,vztmpl

# Zastosowane po identyfikacji dysku SATA i jego partycji:
# tune2fs -m 1 /dev/sda1
```

- backup-local: /mnt/pve/backup-local, content backup, is_mountpoint 1, przypisany do węzła Dell.
- Jednostka systemd .mount korzysta z /dev/disk/by-uuid, WantedBy=multi-user.target; enabled. Po restarcie findmnt potwierdził ext4 rw, pvesm status wszystkie trzy magazyny active; zero nieudanych jednostek.
- Test utworzenia/usunięcia pliku zakończony OK (nie jest to test backupu ani odtworzenia).

```bash
findmnt /mnt/pve/backup-local
df -h /mnt/pve/backup-local
pvesm status
cat /etc/pve/storage.cfg
systemctl is-enabled "$(systemd-escape --path --suffix=mount /mnt/pve/backup-local)"
mountpoint -q /mnt/pve/backup-local && \
  testfile=$(mktemp /mnt/pve/backup-local/.write-test.XXXXXX) && \
  rm -- "$testfile" && echo "Backup storage: OK"
```

is_mountpoint zabezpiecza operacje storage Proxmoxa, nie dowolne zewnętrzne skrypty. Przyszłe kopie Restic muszą niezależnie weryfikować mount. Drugi dysk w tym samym hoście nie jest niezależną kopią DR.

## 4. TRIM i monitoring sprzętu

- systemctl enable --now fstrim.timer wykonane; harmonogram wskazał następne cotygodniowe wykonanie.
- Ręczny TRIM poprawny: root 62,2 GiB, backup-local 439 GiB zgłoszone jako trimmed (nie oznacza wzrostu wolnej przestrzeni).
- Ręczne uruchomienie fstrim.service zakończone sukcesem, log pokazuje EFI i root, nie pokazuje backup-local. Automatyczny TRIM tego magazynu pozostaje niepotwierdzony.
- Końcowe sprawdzenie po restarcie użyło błędnej nazwy fstrim-timer; status właściwego fstrim.timer wymaga ponownego odczytu. Nie uznawać tego za awarię usługi.
- lm-sensors zainstalowane; modprobe coretemp; odczyt po restarcie działa. CPU package 29°C, rdzenie 27–29°C, chipset 29°C, wentylator 1838 RPM. Dell SMM temp8 stale 126°C, pwm1 niedostępne; prawdopodobny błędny odczyt, niepotwierdzony. Log kernela nie zawiera widocznych ostrzeżeń o przegrzaniu. Nie zmieniano sterowania wentylatorem; porównać z diagnostyką BIOS/Dell przed ewentualnym wykluczeniem czujnika z alertów.
- smartmontools enabled/active, DEVICESCAN wykrywa oba SSD, interwał 30 min według logów. Zmiany znormalizowanego atrybutu 194 nie są stopniami C; dla SATA rzeczywista temperatura w RAW_VALUE. Powiadomienia i cykliczne self-testy jeszcze nie skonfigurowane.

```bash
systemctl is-active fstrim.timer smartmontools
systemctl is-enabled fstrim.timer smartmontools
systemctl list-timers fstrim.timer
journalctl -u fstrim.service -n 30 --no-pager
fstrim -v / && fstrim -v /mnt/pve/backup-local
sensors
smartctl -A /dev/sda | grep Temperature
journalctl -k -b | grep -Ei 'thermal|throttl|overheat|temperature'
```

## 5. Następna sesja — otwarte zadania

- [ ] Bezpiecznie zamknąć hosta (shutdown -h now), dopiero po całkowitym wyłączeniu odłączyć zasilanie. Przywrócić zasilanie i sprawdzić start bez przycisku Power. BIOS AC Recovery musi być Power On (Last Power State po prawidłowym zamknięciu może pozostawić host wyłączony). Nie przeprowadzano testu przez odcięcie zasilania pracującego hosta.
- [ ] Po starcie sprawdzić uptime, systemctl --failed, pvesm status, findmnt oraz prawidłową nazwę fstrim.timer i smartmontools.
- [ ] Zapewnić i potwierdzić automatyczny TRIM backup-local; jeśli domyślna usługa go pomija, ustalić jawny harmonogram z kontrolą mountpoint. Wyjaśnić odczyt Dell SMM temp8.
- [ ] Dokończyć hardening: indywidualne konto administracyjne, TOTP/recovery w Bitwarden, SSH z kluczem, firewall, dostęp awaryjny i prywatny dostęp zdalny. Zweryfikować reguły przed ograniczeniem dostępu.
- [ ] Skonfigurować alerty SMART/backup, kopię konfiguracji hosta i retencję, wykonać test backupu i odtworzenia VM/LXC oraz niezależną kopię. Rozważyć UPS.
- [ ] Przygotować Debian na Fujitsu, odebrać szafę i sieć, ustalić budżety zasobów. Dopiero potem szablony i izolowane VM/LXC dla CI oraz usług monitoringu zgodnie z roadmapą.

Nie instalowano Jenkins, Prometheus, Grafana ani Docker na hypervisorze; nie utworzono maszyn wirtualnych lub kontenerów. Docelowa architektura pozostaje bez zmian.
