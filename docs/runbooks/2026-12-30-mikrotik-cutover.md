# 2026-12-30 — Migracja routera MikroTik hAP ax²

[← Dokumentacja](../README.md) · [Sieć](../architecture/network.md) · [Roadmap](../../ROADMAP.md)

## Cel i wynik

Zastąpienie dotychczasowego routera MikroTikiem przy zachowaniu istniejącej sieci klienckiej. Router Starlink pozostaje aktywny. Migracja i podstawowe testy użytkowe zakończyły się powodzeniem; nie jest to pełny odbiór fizyczny ani deklaracja bezpieczeństwa całej infrastruktury.

## Przebieg

1. Przygotowanie urządzenia w odseparowanym środowisku, podstawowy hardening i kopia konfiguracji przed aktualizacją.
2. Tymczasowe podłączenie do istniejącej sieci na potrzeby aktualizacji, testów DNS, synchronizacji czasu i Internetu.
3. Aktualizacja RouterOS i firmware RouterBOARD, sprawdzenie restartu i zgodności wersji; test obu pasm Wi-Fi.
4. Odłączenie łącza testowego, przygotowanie docelowej konfiguracji z zachowaniem adresacji klienckiej oraz kopia przed przełączeniem.
5. Podczas przełączenia nastąpiło automatyczne cofnięcie niezatwierdzonych zmian. Odtworzono kopię przedmigracyjną, sprawdzono konfigurację i ponowiono przełączenie.
6. Zweryfikowano łączność po migracji, wykonano kopię binarną i eksport tekstowy końcowej konfiguracji oraz pobrano je poza router.

## Weryfikacja

| Test | Wynik |
|---|---|
| Aktualizacja systemu i firmware | Obie aktualizacje zakończone, urządzenie uruchomiło się prawidłowo |
| Routing, DNS i synchronizacja czasu | OK |
| DHCP i Wi-Fi | OK, oba pasma uruchomione; klienci uzyskują adres i łączność |
| Dostęp użytkowy | Pozytywny test komputera i telefonu po migracji |
| Odtworzenie kopii przedmigracyjnej | OK na tym samym urządzeniu |
| Kopie końcowe | Pliki binarny i tekstowy pobrane poza router; bez ponownego odtwarzania na działającej sieci |

### Pomiar łącza internetowego po migracji

| Połączenie | Pobieranie [Mb/s] | Wysyłanie [Mb/s] | Ping [ms] |
|---|---:|---:|---:|
| Ethernet | 206,83 | 64,93 | 18 |
| Wi-Fi | 212,46 | 46,39 | 18 |

To pojedyncze pomiary dostępu do Internetu przez Starlink, nie benchmark przepustowości LAN ani porównanie maksymalnej wydajności interfejsów. Różnice wyników nie pozwalają stwierdzić przewagi jednej metody połączenia.

## Backup i wnioski operacyjne

Zachowano trzy zestawy kopii: przed aktualizacją, przed migracją i po migracji. Każdy obejmuje kopię binarną do odtworzenia urządzenia oraz eksport tekstowy do przeglądu i dokumentowania zmian. Eksport nie zastępuje pełnej kopii binarnej. Oba formaty należy traktować jako materiały poufne; kopie przechowywać w chronionym magazynie poza routerem. Nie publikować plików ani surowych danych diagnostycznych.

Przed planowanym odłączeniem sesji administracyjnej należy potwierdzić zakończenie transakcyjnego trybu zmian i zachowanie ustawień. W przypadku awarii zachować możliwość lokalnego dostępu i odtworzenia sprawdzonej kopii. Nie zmierzono RTO; odzyskanie kopii przedmigracyjnej nie dowodzi pełnej gotowości DR.

## Kolejne etapy

- Pełny odbiór topologii przewodowej po montażu szafy i testy wszystkich hostów.
- Projekt segmentacji, prywatnego dostępu VPN i monitoringu.
- Polityka ochrony, automatyzacja niezależnych kopii routera i okresowe testy odtworzenia.
- Ewentualne dodatkowe metody administracji przez przeglądarkę — rozważyć w późniejszym etapie.

Nie publikujemy adresacji, identyfikatorów, danych dostępowych, konfiguracji zabezpieczeń ani zrzutów ekranu z paneli administracyjnych.
