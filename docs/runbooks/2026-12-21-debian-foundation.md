# Runbook — Debian management foundation (2026-12-21)

[← Dokumentacja](../README.md) · [Roadmap](../../ROADMAP.md)

**Status historyczny (21 grudnia):** instalacja i podstawowa łączność zakończone; pełny odbiór sprzętu, hardening i automatyzacja w toku. Opis zawiera wyłącznie zanonimizowane parametry oraz wyniki testów, nie eksport rzeczywistej konfiguracji.

## Przygotowanie sprzętu (20–21 grudnia)

| Element | Wynik |
|---|---|
| Host | Dell OptiPlex 3040 Micro, Intel Core i5-6500T (4 rdzenie / 4 wątki) |
| BIOS | aktualizacja z 1.3.5 do 1.20.1; ponowny start i wersja potwierdzone |
| RAM | 12 GB: SK Hynix DDR3L 1600 MHz, 8 + 4 GB; docelowo 2 × 8 GB |
| CPU | OCCT, 10 minut: 0 błędów; CPU Package średnio 66,47°C, maksimum 74°C |
| RAM | OCCT Memory kończył się po sekundzie (przyczyna nieustalona); niezależny MemTest64, 6144 MB, 4 wątki, ok. 12 minut: 0 błędów |
| SSD | Samsung PM851 SATA 128 GB; CrystalDiskInfo 89% szacowanej kondycji, ok. 10,9 TB zapisów / 14,5 TB odczytów, brak raportowanych błędów relokacji, programu, kasowania i niekorygowalnych |
| Ograniczenia | Krótkie testy nie gwarantują długotrwałej stabilności. Temperatura i czas pracy SSD nie były raportowane przez użyte narzędzia. |

Początkowo konfiguracja 8 + 4 GB nie uruchamiała się; po aktualizacji BIOS i ponownej próbie komputer wystartował z oboma modułami. Nie ustalono jednoznacznej przyczyny. Dłuższy test pełnej pamięci po dostawie drugiego modułu 8 GB pozostaje otwarty.

## Instalacja systemu

- Czysta instalacja Debian GNU/Linux 13 (Trixie), amd64, z pendrive'a; kernel po instalacji: 6.12.122+deb13-amd64.
- BIOS skonfigurowany pod pracę serwerową; start instalatora i systemu w UEFI potwierdzony przez partycję EFI. Automatyczny start po zaniku i przywróceniu zasilania potwierdzono 2026-12-21. Szczegółowy odbiór pozostałych ustawień, w tym Secure Boot, pozostaje do weryfikacji.
- Instalacja bez środowiska graficznego; SSH server i standardowe narzędzia systemowe. Indywidualne konto administracyjne z sudo; hasło root pozostawiono nieustawione.
- Samodzielny host management poza K3s; root na ext4/LVM, bez szyfrowania dysku (możliwy start bez ręcznego odblokowania, kosztem braku ochrony danych at rest). Sekrety usług nie powinny trafić na host przed ustaleniem polityki dostępu i kopii.

| Układ dysku | Rozmiar raportowany | Przeznaczenie |
|---|---:|---|
| EFI (vfat) | 976 MiB | /boot/efi |
| ext4 | 977 MiB | /boot |
| LVM PV | 117,3 GiB | Grupa woluminów |
| LV root (ext4) | 94,6 GiB | / |
| LV swap | 5,1 GiB | swap |
| Wolne w VG (szacunek) | ok. 17,6 GiB | rezerwa; potwierdzić przez vgs |

Zużycie RAM po pierwszym uruchomieniu ok. 384 MiB. Start po restarcie według obserwacji operatora trwa kilkanaście sekund (bez pomiaru benchmarkowego).

## Sieć i SSH

1. SSH uruchomione i aktywne po instalacji. Potwierdzono logowanie ze stacji administracyjnej i użycie sudo.
2. Ustalono, że konfiguracją sieci zarządza ifupdown; NetworkManager i systemd-networkd nie były aktywne. Utworzono lokalną kopię plików konfiguracji sieci i DNS.
3. Zmieniono interfejs Ethernet z DHCP na statyczny w `/etc/network/interfaces`, z zachowaniem bramy. Po restarcie potwierdzono SSH na nowym adresie; identyczny klucz hosta został rozpoznany przez klienta.
4. Ping do bramy i publicznego adresu IP: po 4 pakiety, 0% utraty. DNS początkowo nie działał, ponieważ po wyłączeniu DHCP plik `/etc/resolv.conf` nie zawierał serwera nazw.
5. Ustawiono DNS routera w `/etc/resolv.conf`. Rozwiązywanie nazw, ping do repozytorium Debiana i APT potwierdzone. Trwałość DNS i statycznej adresacji potwierdzono po zaniku i przywróceniu zasilania; `getent hosts deb.debian.org` zwraca wynik.
6. `apt update` oraz `apt full-upgrade`: sukces, brak pakietów do aktualizacji. Po końcowym teście zasilania system uruchomił się automatycznie; ponowne logowanie SSH nie zostało osobno potwierdzone w raporcie operatora.

Szablon statycznej konfiguracji (placeholdery należy zastąpić prywatnymi wartościami poza Git):
```ini
source /etc/network/interfaces.d/*
auto lo
iface lo inet loopback

auto <LAN_INTERFACE>
iface <LAN_INTERFACE> inet static
    address <HOST_ADDRESS>/<PREFIX>
    gateway <LAN_GATEWAY>
```
`/etc/resolv.conf`:
```text
nameserver <LAN_DNS>
```

Przed zmianą adresacji należy sprawdzić konflikty i pulę DHCP oraz zachować lokalną konsolę. Nie kopiować rzeczywistych plików, kluczy SSH, zrzutów ekranu ani identyfikatorów do repozytorium.

## Weryfikacja po końcowym restarcie

```bash
hostnamectl
ip -br addr
ip route
cat /etc/resolv.conf
getent hosts deb.debian.org
systemctl is-active ssh
systemctl --failed
free -h
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS
sudo vgs
```

Wyniki zawierające dane prywatne pozostają lokalne. W publicznej dokumentacji zapisujemy wyłącznie wynik testu.

## Otwarty odbiór i następne kroki (stan 21 grudnia)

Aktualny stan po kolejnych sesjach: [runbook 22–23 grudnia](2026-12-23-debian-hardening-backup.md). Poniższe punkty zachowano jako historyczny zapis planu.

- [x] Automatyczny start po zaniku i powrocie zasilania; statyczna adresacja i DNS zachowane (2026-12-21).
- [ ] Potwierdzić ponowne SSH i brak uszkodzonych jednostek systemd po końcowym teście zasilania.
- [ ] Dokładniejszy test pamięci po montażu docelowych 16 GB, diagnostyka sprzętu w Linux i SMART. Drugi moduł 8 GB jest oczekiwany.
- [ ] Mikrokod CPU, podstawowe narzędzia, SMART/TRIM i aktualizacje bezpieczeństwa.
- [ ] SSH ED25519: test logowania kluczem przed wyłączeniem haseł, weryfikacja uprawnień sudo, zakaz bezpośredniego logowania root; firewall po potwierdzeniu dostępu lokalnego. SSH obecnie działa z hasłem — hardening nie jest zakończony.
- [ ] Migracja MikroTika hAP ax² (router dostarczony 2026-12-21), docelowy DNS, segmentacja i prywatne ścieżki dostępu (Tailscale oraz Back To Home).
- [ ] Monitoring, powiadomienia i backup konfiguracji management, test odtworzenia oraz niezależna kopia.
- [ ] Dopiero po odbiorze fundamentu przejść do IaC i Jenkins Foundation zgodnie z roadmapą.

