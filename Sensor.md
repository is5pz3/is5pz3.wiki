# Wprowadzenie
Komponent Sensor dokonuje pomiarów wybranej metryki dla określonych zasobów i wysyła pomiary cyklicznie do Monitora.

# Realizacja
## Opis
Komponent został wykonany przy pomocy języka Python. Kod komponentu dostępny jest [tutaj](https://github.com/is5pz3/is5pz3/tree/sensor).

Realizacja poprzez 2 pliki:
* _sensor_cpu.py_
* _sensor_ram.py_

w których są realizacje dla przesyłania danych dotyczących odpowiednio wykorzystania procesora oraz pamięczi RAM.

## Uruchomienie
Po pobraniu programu można uruchomić dowolny z 2 plików w konsoli wraz z opcją _-h_ która wypisze sposób uruchomienia:

`python3 sensor_cpu.py -h`

![Sensor help](https://github.com/is5pz3/is5pz3/blob/documentation/doc_img/sensor_help.png)

### Parametry
**_--name_** - jest to nazwa sensora.

**_--address_** - jest to adres komponentu monitora, pod który sensor będzie publikował dane pomiarowe.

**_--interval_** - jest to interwał przesyłania nowych danych mierzony w sekundach.