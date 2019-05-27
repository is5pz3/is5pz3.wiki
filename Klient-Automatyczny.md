# Wprowadzenie
Komponent Klienta Automatycznego to program automatycznie przeszukujący monitorowane zasoby i pomiary w jakimś celu (np. podobnie do polecenia ‘top’ wyświetlający top 10 najbardziej obciążonych komputerów).

# Realizacja
## Opis
Komponent został wykonany w języku Python. Kod usługi dostępny jest [tutaj](https://github.com/is5pz3/automatic-client).

## Uruchomienie
Docelowo komponent dostępny jest na platformie Heroku pod adresem 

## Działanie
Komponent w okresach zdefiniowanych jako zmienna projektowa wysyła zapytania do monitorów, których listę również można podać jako zmienne projektowe.
W zapytaniach pobiera aktualne hosty które ma monitor, oraz przylegające do nich sensory.
Następnie na podstawie sensorów pobiera dane o ich obciążeniach.
Na końcu hierarchizuje je i wyświetla w formie logów do konsoli.