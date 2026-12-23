# Sieć i dostęp administracyjny

[← HomeLab](../../README.md) · [Roadmap](../../ROADMAP.md)

## Topologia sieci i mapowanie portów (plan docelowy)

![HomeLab — topologia sieci](homelab-network-topology.svg)

[Otwórz diagram SVG w pełnym rozmiarze](homelab-network-topology.svg)

Router Starlink na pierwszym piętrze pozostaje aktywny (Wi-Fi dla tego piętra); antena jest połączona z nim przewodem zasilająco-transmisyjnym. Oddzielny przewód Ethernet prowadzi do routera Xiaomi zapewniającego dodatkowy zasięg Wi-Fi. Drugi przewód Ethernet z routera Starlink trafia bezpośrednio do WAN (ether1) MikroTika hAP ax² w szafie. Nie włączamy Bypass Mode. Planowany port LAN ether2 łączymy przez PP01 z SW01 D-Linka. Archer AX17 pozostaje dodatkowym AP poza szafą; zakładamy podłączenie do wolnego portu LAN MikroTika, którego wybór i lokalizacja AP wymagają potwierdzenia przy migracji.

D-Link jest centralnym switchem wszystkich pięciu połączeń przewodowych. Każde połączenie LAN przechodzi przez odpowiadający mu pasywny keystone RJ45–RJ45. Porty 01–05 switcha i patchpanelu są przeznaczone do użycia, 06–08 są wolne, a miejsca 09–12 patchpanelu zaślepione. WAN nie przechodzi przez switch ani patchpanel.

| Switch | Patchpanel | Urządzenie / port | Kolor | Przód | Tył |
|---|---|---|---|---|---|
| SW01 | PP01 | MikroTik LAN (ether2, plan) | Zielony | 0,25 m | 1 m |
| SW02 | PP02 | Dell 5080 LAN | Niebieski | 0,25 m | 1 m |
| SW03 | PP03 | Dell 3040 LAN | Pomarańczowy | 0,25 m | 1 m |
| SW04 | PP04 | PC 01 | Czarny (plan) | 0,25 m (plan) | Istniejący przewód, długość do pomiaru |
| SW05 | PP05 | PC 02 | Szary (plan) | 0,25 m (plan) | Istniejący przewód, długość do pomiaru |
| SW06–08 | PP06–08 | Rezerwa | — | — | — |
| — | PP09–12 | Zaślepki | — | — | — |

WAN: istniejący przewód Starlink → MikroTik, czerwone oznaczenie na schemacie (długość i rzeczywisty kolor do weryfikacji). Łącznie pięć krótkich patchcordów z przodu, pięć przewodów od tyłu (w tym dwa istniejące do PC) i jeden przewód WAN. Połączenie AP to dodatkowy przewód poza tym zestawem, do uzgodnienia. Kolory dla PC oraz długości krótkich patchcordów są planowane do potwierdzenia przy montażu; nie zakładamy dodatkowych zakupów bez sprawdzenia zapasu.

Tryb AP Archera, tryb Xiaomi, adresacja, DHCP i reguły dostępu pozostają do weryfikacji. Przy CGNAT oraz ewentualnym podwójnym NAT korzystamy z wychodzących tuneli; nie publikujemy paneli administracyjnych. Wspólny switch nie zapewnia sam w sobie izolacji serwerów od PC; segmentacja i firewall wymagają osobnego projektu. Awaria switcha odetnie urządzenia przewodowe; urządzenia można awaryjnie przepiąć do dostępnych portów LAN MikroTika, o ile pozwoli na to konfiguracja sieci.

## Stan bieżący — 2026-12-23

Oba hosty mają statyczną adresację LAN. Na Debianie potwierdzono ponowne połączenie SSH po zmianie adresu i restarcie, routing do bramy i Internetu oraz rozwiązywanie nazw po ręcznym ustawieniu DNS. Po zaniku i przywróceniu zasilania potwierdzono automatyczny start oraz trwałość adresacji i DNS (`getent hosts deb.debian.org`). MikroTik hAP ax² dostarczono 2026-12-21; konfiguracja i migracja jeszcze nie nastąpiły. Jest to konfiguracja obecnej sieci, nie potwierdzenie migracji MikroTika. Management: SSH wyłącznie klucz ED25519, zakaz root i haseł, nftables domyślnie odrzuca input/forward; nowe SSH IPv4 dopuszczone tylko ze stacji administracyjnej na interfejsie LAN. Pozytywny test i restart OK; niezależny test negatywny IPv4/IPv6 pozostaje otwarty. Przed migracją adresacji, Docker i VPN zweryfikować politykę hosta i dostęp konsolowy. Rzeczywista adresacja i identyfikatory pozostają prywatne.

## Dostęp publiczny i administracyjny

- Cloudflare Tunnel jest standardem publikowania aplikacji; opcjonalne tunele TEST w HomeLab są chronione Cloudflare Access. Dedykowane tunele PROD i ich origin należą do konfiguracji wdrożeniowej aplikacji.
- **Tailscale — podstawowy prywatny dostęp i komunikacja infrastrukturalna:** na hostach/VM, niezależnie od K3s; prywatny dostęp do SSH, Proxmox, Jenkins, Grafana, Argo CD TEST i Kubernetes API oraz wymagane przepływy monitoringu i backupu między HomeLab a VPS. host zarządzający (host zarządzający z Debianem) może pełnić rolę routera wybranych podsieci administracyjnych. Ograniczyć ACL/grants, firewall i reklamowane trasy do niezbędnych zasobów. VPS nie otrzymuje ogólnego dostępu do domowej LAN.
- **MikroTik Back To Home — niezależny awaryjny dostęp administracyjny:** po wdrożeniu hAP ax² uruchomić Back To Home na RouterOS v7. Tunel oparty na WireGuard, z możliwością użycia przekaźnika MikroTik przy braku bezpośredniej osiągalności, pozwoli na dostęp do routera i wybranych zasobów LAN również przy CGNAT Starlinka, bez przekierowania portów. Nie wymaga działającego hosta zarządzającego, hosta compute ani K3s. Dostęp ograniczyć do zaufanych urządzeń i niezbędnych usług administracyjnych; zweryfikować reguły firewalla, IPv4/IPv6 oraz możliwość odwołania dostępu.
- **Decyzja 2026-12-17:** utrzymujemy oba rozwiązania równolegle. Tailscale jest podstawową ścieżką prywatnej komunikacji i integracji z VPS, a Back To Home jest ścieżką awaryjną niezależną od serwerów. Router Starlink pozostaje aktywny (bez Bypass Mode), z Wi-Fi na piętrze; MikroTik pracuje za nim. Nie publikujemy portów administracyjnych do Internetu. Przetestować oba tunele z sieci komórkowej, Back To Home przy wyłączonych obu serwerach oraz ponowne zestawienie po restarcie routera. Back To Home nie zastępuje dostępu w przypadku awarii routera, zasilania lub łącza Starlink. Unikać nakładających się tras VPN i weryfikować uprawnienia osobno dla obu ścieżek. [Dokumentacja MikroTik Back To Home](https://manual.mikrotik.com/docs/network-management/cloud/back-to-home/).
- Produkcyjny ruch publiczny nie przechodzi przez HomeLab ani tailnet. Panele administracyjne pozostają prywatne. Dokumentacja: [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/), [Tailscale subnet routers](https://tailscale.com/docs/features/subnet-routers).
