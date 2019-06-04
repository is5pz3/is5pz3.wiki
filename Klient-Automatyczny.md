# Wprowadzenie
Komponent Klienta Automatycznego to program automatycznie przeszukujący monitorowane zasoby i pomiary w jakimś celu (np. podobnie do polecenia ‘top’ wyświetlający top 10 najbardziej obciążonych komputerów).

# Realizacja
## Opis
Komponent został wykonany w języku Python. Kod usługi dostępny jest [tutaj](https://github.com/is5pz3/automatic-client).

## Uruchomienie
Docelowo komponent dostępny jest na platformie Heroku pod adresem https://automatic-client-prod.herokuapp.com.
Program uruchamiany jest jako skrypt app.py. Jako parametry linii poleceń należy podać:
1. częstotliwość uruchamiania skryptu
2. czas od ostatniego pomiaru, w którym uznajemy, że sensor jest wciąż aktywny
3. kolejne adresy monitorów

Przykładowa komenda:

`python app.py 300 120 https://monitor-prodd.herokuapp.com https://monitor2-prodd.herokuapp.com`

Uruchomiona w ten sposób aplikacja będzie co 5 minut listować ranking dla każdej metryki na dwóch podanych monitorach. Za aktywne sensory uzna te, które posiadają pomiary w czasie ostatnich 2 minut.

## Działanie
Komponent w okresach zdefiniowanych jako zmienna projektowa wysyła zapytania do monitorów, których listę również można podać jako zmienne projektowe. Do programu przekazywane są one jako argumenty linii poleceń.

W zapytaniach pobiera aktualne hosty które ma monitor, oraz przylegające do nich sensory. Następnie na podstawie sensorów pobiera dane o ich obciążeniach.

Na podstawie tego, czy dla danego sensora istnieją pomiary z ostatniego okresu (domyślnie 120 sekund) określane jest, czy dany sensor jest w dalszym ciągu aktywny. Na podstawie otrzymanej w ten sposób listy aktywnych hostów i analogicznej listy z poprzedniej iteracji programu tworzone jest porównanie aktywności i określenie które hosty zaczęły być mierzone, a które przestały.
Jeżeli sensor posiada pomiar z ostatniego okresu, to do rankingu zostanie dodany rekord z nazwą hosta, sensora i platformy oraz wartością pomiaru i jego jednostką.

Ostatecznie w każdej iteracji działania programu zostanie wypisane 10 rekordow rankingu hostów o najwyzszej wartosci pomiaru dla kazdego monitora oraz metryki dla sensorów na tym monitorze.