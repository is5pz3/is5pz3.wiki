# Wprowadzenie
Witamy na stronie głównej wiki projektu is5pz3.

Zawarta będzie tutaj dokumentacja oraz opis projektu z programowania zespołowego.

# Opis Projektu
## Temat projektu
System monitorowania rozporoszonych zasobów komputerowych (np. obciązenia CPU, zużycia pamięci)

## Architektura System
Finalna architektura systemu ma poniższy wygląd

![Architektura Systemu](https://github.com/is5pz3/is5pz3/blob/documentation/doc_img/system_architecture.png)

## Uproszczone Działanie
Idąc od dołu _Rysunku 1_ obrazującego architekturę aplikacji występuje komponent Sensor.
Komponent ten odpowiedzialny jest za zbieranie z danego hosta informacji pomiarowych dotyczących zużycia procesora lub zużycia pamięci ram. Cyklicznie zbiera te informacje oraz wysyła je do komponentu Monitor.

Monitor jest odpowiedzialny za odebranie pomiarów od danych sensorów, ich gromadzenie oraz udostępnianie do komponentu Klienta webowego.

Klient webowy prezentuje interfejs w którym użytkownik końcowy może wyświetlać informacje uzyskane z sensorów.

# Zespół
Zespół biorący udział w projekcie:

Szymon Słonina - Team Leader

Maciej Marzęta - Tech Leader

Anna Machała - Developer

Krystian Franus - Developer

Aleksander Giera - Developer

Alicja Frankowicz - Developer

Ernest Jęczmionek - Developer

Maciej Oruba - Developer

Piotr Gołąb - Developer

Weronika Węglińska - Developer

# Komponenty
Strony poszczególnych komponentów wraz z ich opisem oraz dokumentacją:

**Klient webowy** :arrow_right: [Monitor Manager](https://github.com/is5pz3/is5pz3/wiki/Monitor-Manager)

**Monitor** :arrow_right: [Monitor](https://github.com/is5pz3/is5pz3/wiki/Monitor)

**Sensor** :arrow_right: [Sensor](https://github.com/is5pz3/is5pz3/wiki/Sensor)

**Mikroserwis Uwierzytelniający** :arrow_right: [Mikroserwis Uwierzytelniający](https://github.com/is5pz3/is5pz3/wiki/Mikroserwis-Uwierzytelniaj%C4%85cy)

**Klient Automatyczny** :arrow_right: [Klient Automatyczny](https://github.com/is5pz3/is5pz3/wiki/Klient-Automatyczny)




