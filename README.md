# PelletCAN: firmware modułu (ESP32-C6)

Gotowe pliki firmware modułu **PelletCAN**: ESP32-C6 z kontrolerem MCP2515, który łączy kocioł pelletowy **Estyma igneoTouch** (magistrala CAN) z siecią domową, aplikacją na Androida i Home Assistantem. Repozytorium zawiera tylko skompilowane wydania i opis.

## Pliki w wydaniu

| Plik | Do czego |
|---|---|
| `tekla_pellet_flash.bin` | pełny obraz do pierwszego wgrania przez USB (od adresu 0x0) |
| `tekla_pellet.bin` | aktualizacja bezprzewodowa (OTA) modułu, który już działa |
| `tekla_pellet_v1_signed.bin` | aktualizacja ze starego firmware (wersja 1), przez stronę serwisową modułu |
| `latest.json` | informacja o najnowszej wersji (sprawdza ją sam moduł) |

## Pierwsze wgranie (USB)

1. Pobierz `tekla_pellet_flash.bin` z najnowszego wydania.
2. Podłącz moduł do komputera kablem USB.
3. Wgraj obraz, na przykład narzędziem `esptool`:

   ```
   esptool.py --chip esp32c6 write_flash 0x0 tekla_pellet_flash.bin
   ```

4. Moduł uruchomi się i pojawi w sieci. Połącz go z Wi-Fi według instrukcji na jego stronie serwisowej, potem dodaj go w aplikacji lub w Home Assistant.

## Aktualizacja

Aktualizacje bezprzewodowe sprawdza sam moduł. Instalujesz je z:
- aplikacji PelletCAN na Androida,
- encji aktualizacji „Firmware modułu” w Home Assistant (wymaga trybu „odczyt i zapis”),
- strony serwisowej modułu.

Moduł pobiera nowy obraz z najnowszego wydania tego repozytorium i wraca do poprzedniej wersji, jeśli nowa nie uruchomi się poprawnie.

## Uwaga

Kocioł jest prawdziwym urządzeniem. Moduł domyślnie tylko odczytuje dane; zapis nastaw wymaga osobnego uprawnienia nadawanego przy parowaniu. Firmware nie wykonuje żadnych zapisów do kotła bez Twojej akcji.

## Powiązane

- Aplikacja na Androida: [TeklaPelletDROIDv2](https://github.com/GieOeRZet/TeklaPelletDROIDv2).
- Integracja i karty Home Assistant: [TeklaPelletHA_v2](https://github.com/GieOeRZet/TeklaPelletHA_v2).

Historia zmian: [CHANGELOG.md](CHANGELOG.md).
