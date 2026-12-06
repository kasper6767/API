# Rejestr Nobla

Samodzielna strona prezentująca nagrody i laureatów na podstawie publicznego
[Nobel Prize API](https://www.nobelprize.org/about/developer-zone-2/). Dane są
pobierane bezpośrednio w przeglądarce; strona nie wymaga klucza API ani
dodatkowych zależności.

## Uruchomienie

W katalogu repozytorium uruchom lokalny serwer HTTP:

```powershell
py -m http.server 8000
```

Otwórz `http://localhost:8000` w przeglądarce. Serwer HTTP jest wymagany, aby
przeglądarka mogła pobrać dane z API.
