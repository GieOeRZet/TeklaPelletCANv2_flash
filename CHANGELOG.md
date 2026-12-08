# Historia zmian: firmware modułu PelletCAN

## 0.5.47
- Aktualizacje modułu sprawdzane w tym repozytorium (wcześniej w repozytorium głównym projektu).
- Moduł rozpoznaje parametry, których kocioł nie ma (zależnie od wersji oprogramowania kotła), i zgłasza je klientom. Aplikacja i Home Assistant ukrywają je całkowicie.
- Poprawione skalowanie części wartości dziesiętnych (temperatury, sprawność, tlen) wg konwencji nazw producenta.
- Wcześniejsze poprawki: poprawny odczyt liczb ze znakiem, skale obwodów CO3 i CO4, czujnik połączenia z kotłem.
