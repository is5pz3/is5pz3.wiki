# Wprowadzenie
Komponent Klienta webowego jest graficznym interfejsem sterowanym przez użytkownika który umożliwia wyszukanie dostępnych zasobów oraz pomiarów, a także wizualne przeglądanie wartości pomiarów.

# Realizacja
## Opis
Komponent stworzono przy pomocy technologi VueJs. Kod komponentu dostępny jest [tutaj](https://github.com/is5pz3/monitor-manager).

## Uruchomienie
Aplikacja działa na Heroku pod adresem https://is5pz3.github.io/monitor-manager/

## Zasada działania
Przy tworzeniu widoku głównego następuje pobieranie listy wszystkich sensorów, następnie dla każðego sensora z interwałem 5 sekund pobierane są wartości.
Wartości te również w interwale co 5 sekund są odświeżane na wykresie.
Filtrowanie następuje poprzez wybranie hostów pasujących do ciągu znaków które podane zostają w odpowiednim oknie. Istnieje również możliwość zredukowania ilości pomiarów pokazywanych.