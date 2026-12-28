# PelletCAN: firmware modułu (ESP32-C6)

Gotowe pliki firmware modułu **PelletCAN**: ESP32-C6 z kontrolerem MCP2515, który łączy kocioł pelletowy **Estyma igneoTouch** (magistrala CAN) z siecią domową, aplikacją na Androida i Home Assistantem. Repozytorium zawiera tylko skompilowane wydania i opis.

## Pliki w wydaniu

| Plik | Do czego |
|---|---|
| `tekla_pellet_flash.bin` | pełny obraz do pierwszego wgrania przez USB (od adresu 0x0) |
| `tekla_pellet.bin` | aktualizacja bezprzewodowa (OTA) modułu, który już działa |
| `tekla_pellet_v1_signed.bin` | aktualizacja ze starego firmware (wersja 1), przez stronę serwisową modułu |
| `latest.json` | informacja o najnowszej wersji (czytają ją aplikacja, Home Assistant i moduł) |

## Pierwsze wgranie (USB)

1. Pobierz `tekla_pellet_flash.bin` z najnowszego wydania.
2. Podłącz moduł do komputera kablem USB.
3. Wgraj obraz, na przykład narzędziem `esptool`:

   ```
   esptool.py --chip esp32c6 write_flash 0x0 tekla_pellet_flash.bin
   ```

Zamiast `esptool` możesz użyć [instalatora w przeglądarce](https://gieoerzet.github.io/TeklaPelletCANv2/installer/) (Chrome lub Edge na komputerze). Jeśli nie pobierze obrazu sam, wskaż w nim ściągnięty plik w sekcji „Ręczny BIN”.

## Pierwsze uruchomienie

Nowy moduł nie zna jeszcze Twojej sieci. Skonfiguruj go jednym z dwóch sposobów:

- **aplikacją na Androida**, przez Bluetooth (karta „Nowy moduł (Bluetooth)”), albo
- **w przeglądarce**: połącz telefon lub komputer z siecią Wi-Fi modułu `TeklaPellet-<xxxxxx>` i otwórz `http://192.168.4.1/`.

Podajesz sieć Wi-Fi i ustalasz **hasło urządzenia**. Zapisz pokazany kod odzyskiwania. Potem dodaj moduł w aplikacji lub w Home Assistant.

## Portal WWW modułu

Od wersji 0.5.52 pod adresem modułu działa lekki portal: podgląd i nastawy kotła oraz ustawienia samego modułu. Po zalogowaniu hasłem tylko odczytuje; zmiany w kotle trzeba osobno włączyć w *Moduł → Dostęp*.

| Pulpit | Harmonogram | Ustawienia modułu |
|---|---|---|
| ![Pulpit](img/portal_pulpit.png) | ![Harmonogram](img/portal_harmonogram.png) | ![Ustawienia modułu](img/portal_modul.png) |

Zrzuty pochodzą z atrapy z danymi przykładowymi. Na prawdziwym module portal nie był jeszcze w pełni sprawdzony.

## Aktualizacja

Moduł nie potrzebuje internetu. Każdy sposób wymaga hasła urządzenia:

- **aplikacja na Androida**: *Aktualizacje → Zaktualizuj moduł* (telefon pobiera plik i wgrywa go do modułu),
- **Home Assistant**: encja „Firmware modułu” (tryb „odczyt i zapis” i hasło urządzenia w opcjach integracji),
- **portal modułu**: *Moduł → Aktualizacja*, plik `tekla_pellet.bin` z najnowszego wydania.

Opcja, w której moduł sam pobiera aktualizację z GitHub, w obecnych wersjach (do 0.5.54) nie działa. Użyj jednego z powyższych sposobów.

Jeśli nowa wersja nie uruchomi się poprawnie, moduł wraca do poprzedniej.

## Uwaga

Kocioł jest prawdziwym urządzeniem. Moduł domyślnie tylko odczytuje dane; zapis nastaw wymaga osobnego uprawnienia nadawanego przy parowaniu. Firmware nie wykonuje żadnych zapisów do kotła bez Twojej akcji.

## Powiązane

- Aplikacja na Androida: [TeklaPelletDROIDv2](https://github.com/GieOeRZet/TeklaPelletDROIDv2).
- Integracja i karty Home Assistant: [TeklaPelletHA_v2](https://github.com/GieOeRZet/TeklaPelletHA_v2).
- Pełna instrukcja: [01_INSTALACJA_MODULU.md](https://github.com/GieOeRZet/TeklaPelletCANv2/blob/main/docs/dokumentacja/01_INSTALACJA_MODULU.md).

Historia zmian: [CHANGELOG.md](CHANGELOG.md).
