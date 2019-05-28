# Wprowadzenie

_W  systemie  może  działać  wiele  Monitorów,  a  cała  komunikacja  klient-Monitor(y)   ma odbywać  się  za pośrednictwem  API  Gateway  (brama  API).  Brama  agreguje  zapytania,  np.  wyszukiwanie  zasobów  będzie obejmować wszystkie podłączone Monitory._

Czyli APIGateway pozwala agregować wszystkie monitory co umożliwia zapytania które są wyszukiwane na wszystkich monitorach/hostach.

# Realizacja

## Opis

Do ustalenia z [mMarzeta](https://github.com/mMarzeta)- prawdopodobnie Java Spring.

## Uruchomienie

Docelowo komponent dostępny jest na platformie Heroku pod adresem https://api-gateway-prod.herokuapp.com/.

# API

Komponent udostępnia następujące endpointy:
* [POST /hosts](https://github.com/is5pz3/is5pz3/wiki/Monitor#post-hosts)
* [POST /hosts/{sensor_id}](https://github.com/is5pz3/is5pz3/wiki/Monitor#post-hostssensor_id)
* [GET /hosts?hostName={host_name_substring}](https://github.com/is5pz3/is5pz3/wiki/Monitor#get-hostshostnamehost_name_substring)
* [GET /measurements](https://github.com/is5pz3/is5pz3/wiki/Monitor#get-measurements)
* [GET /measurements/{sensor_id}?data_count={count}&since={since}&to={to}](https://github.com/is5pz3/is5pz3/wiki/Monitor#get-measurementssensor_iddata_countcountsincesincetoto)
* [POST /measurements](https://github.com/is5pz3/is5pz3/wiki/Monitor#post-measurements)
* [DELETE /measurements/{sensor_id}](https://github.com/is5pz3/is5pz3/wiki/Monitor#delete-measurementssensor_id)

Ważne - wszystkie endpointy powinny wymagać w headerze tokenu uwierzytelniającego który pochodzi od [Mikroserwis Uwierzytelniający](https://github.com/is5pz3/is5pz3/wiki/Mikroserwis-Uwierzytelniający) i sprawdzać czy użytkownik jest autoryzowany do wykonania akcji (np. usunięcie pomiaru złożonego).


## POST /hosts
Używany przez Sensor do rejestrowania swojej obecności, oraz rodzajów pomiarów

### URL
`https://monitor-manager-prod.herokuapp.com/hosts`

### Informacje
* Format odpowiedzi : JSON

### Parametry
* sensor_id - **OBOWIĄZKOWY** parametr, id sensora, np. "sensor1"
* host_name - **OBOWIĄZKOWY** parametr, nazwa hosta, np. "prometeusz"
* platform - **OBOWIĄZKOWY** parametr, platforma z której wysyłany jest request, np. "Windows10"
* metric - **OBOWIĄZKOWY** parametr, mierzona metryka, np. "CpuUsage"
* unit - **OBOWIĄZKOWY** parametr, jednostka w której podawane są pomiary, np. "%"

### Przykładowy request
```
POST /hosts HTTP/1.1
Host: monitor-prodd.herokuapp.com
Content-Type: application/json

{
  "sensor_id": "sensor_00021",
  "host_name": "prometeusz",
  "platform": "Windows_10",
  "metric": "RamUsage",
  "unit": "%"
}
```

### Przykładowy response
```
{
    "id": "2c919cf26a98181b016a98ad25dd0001",
    "platform": "Windows_10",
    "metric": "RamUsage",
    "unit": "%",
    "sensor_id": "sensor_00021",
    "host_name": "prometeusz"
}
```

## POST /hosts/{sensor_id}
Używany przez sensor do publikowania pomiarów.

### URL
`https://monitor-manager-prod.herokuapp.com/hosts/asdf`

### Informacje
* Format odpowiedzi : JSON

### Parametry
* timestamp - **OBOWIĄZKOWY** parametr, znacznik czasowy pomiaru, np. "1556888808"
* value - **OBOWIĄZKOWY** parametr, wartość pomiaru, np. "10.0"

### Przykładowy request
```
POST /hosts/sensor_00021 HTTP/1.1
Host: monitor-prodd.herokuapp.com
Content-Type: application/json

{
    "timestamp": 1556888808,
    "value": 10.00
}
```

### Przykładowy response
```
{
    "timestamp": 1556888808,
    "value": 10.00
}
```

## GET /hosts?hostName={host_name_substring}
Używany przez klienta webowego do pobrania hostów które w nazwie mają podany _host_name_substring_

### URL
`https://monitor-prodd.herokuapp.com/hosts?hostName=p`

### Informacje
* Format odpowiedzi : JSON

### Parametry
* hostName - **OBOWIĄZKOWY** parametr, substring nazwy hosta, np. "par"

### Przykładowy request
```
GET /hosts?hostName=p HTTP/1.1
Host: monitor-prodd.herokuapp.com
Content-Type: application/json
```

### Przykładowy response
```
[
    {
        "id": "2c919cf26a98181b016a984a8c8f0000",
        "platform": "Windows_10",
        "metric": "CpuUsage",
        "unit": "%",
        "sensor_id": "sensor_0001",
        "host_name": "prometeusz"
    },
    {
        "id": "2c919cf26a98181b016a98ad25dd0001",
        "platform": "Windows_10",
        "metric": "RamUsage",
        "unit": "%",
        "sensor_id": "sensor_00021",
        "host_name": "prometeusz"
    }
]
```

## GET /measurements
Używany przez klienta webowego do pobrania listy wszystkich strumieni pomiarowych (wszystkie sensory oraz metadane o tym co mierzą)

### URL
`https://monitor-prodd.herokuapp.com/measurements`

### Informacje
* Format odpowiedzi : JSON

### Przykładowy request
```
GET /measurements HTTP/1.1
Host: monitor-prodd.herokuapp.com
Content-Type: application/json
```

### Przykładowy response
```
[
    {
        "id": "2c919cf26a98181b016a984a8c8f0000",
        "platform": "Windows_10",
        "metric": "CpuUsage",
        "unit": "%",
        "sensor_id": "sensor_0001",
        "host_name": "prometeusz"
    },
    {
        "id": "2c919cf26a98181b016a98ad25dd0001",
        "platform": "Windows_10",
        "metric": "RamUsage",
        "unit": "%",
        "sensor_id": "sensor_00021",
        "host_name": "prometeusz"
    }
]
```

## GET /measurements/{sensor_id}?data_count={count}&since={since}&to={to}
Używany przez klienta webowego do pobrania listy pomiarów dla danego sensora (strumienia pomiarowego).

Pomiary zwracane mogą być postaci zwykłej, lub pomiarów złożonych. Jeżeli mamy do czynienia z pomiarem złożonym do zwrotki dodawany jest element pomiaru złożonego.

Zwracana jest liczba {count} pomiarów zwykłych oraz złożonych (jeżeli są).
Gdy atrybut count nie jest uzupełniony - domyślna wartość to 10.

Oprócz tego jest możliwość wybrania zakresu dat. {since} to timestamp od kiedy chcemy pokazywać pomiary, natomiast {to} jest atrybutem do kiedy chcemy pokazywać pomiary.
Jeżeli atrybuty since lub to są uzupełnione nie liczy się atrybut data_count. Zwracana jest ilość odpowiadająca przedziałowi.

### URL
`https://monitor-prodd.herokuapp.com/measurements/sensor_00021`

### Informacje
* Format odpowiedzi : JSON

### Parametry
* sensor_id - **OBOWIĄZKOWY** parametr, id sensora dla którego zwracamy pomiary, np. "sensor_00021"
* data_count - **NIEOBOWIĄZKOWY** parametr, liczba pokazywanych danych (kiedy nie mamy do czynienia z atrybutami since oraz to. Domyślnie jest to 10 (gdy wartość nie wypełniona).
* since - **NIEOBOWIĄZKOWY** parametr - timestamp daty od której mają być wyświetlane dane.
* to - **NIEOBOWIĄZKOWY** parametr - timestamp daty do której mają być wyświetlane dane.

### Przykładowy request
```
GET /measurements/sensor_00021 HTTP/1.1
Host: monitor-prodd.herokuapp.com
Content-Type: application/json
```

### Przykładowy response
```
{
    "measurements": [
        {
            "timestamp": 1556888808,
            "value": 10
        }
    ],
    "complex_measurements":{
        "complex_measurement_id": 123,
        "measurements":[
            {
                "timestamp": 1323123,
                "value": 10
            }
         ]
    }   
}
```

## POST /measurements
Używany przez klienta webowego do stworzenia nowego pomiaru złożonego. Pomiar ten będzie agregacją przez obliczanie średniej ruchomej dla obciążenia CPU lub RAM.

Przykład: "średnie obciążenie CPU z ostatnich 5 minut obliczane co minute (ruchome okno czasowe - 5 minut, częstotliwość odświeżania - 1 minuta).

Tylko osoba zalogowana może tworzyć pomiary złożone.

### URL
`https://monitor-prodd.herokuapp.com/measurements`

### Informacje
* Format odpowiedzi : JSON

### Parametry
* sensor_id - **OBOWIĄZKOWY** parametr, który przypisuje parametr do danego sensora, np. "sensor_1"
* time_window - **OBOWIĄZKOWY** parametr, okno czasowe w minutach na przestrzeni którego obliczana jest średnia pomiarów, np. 5
* calculation_frequency - **OBOWIĄZKOWY** parametr, częstotliwość obliczania średniej w minutach dla pomiaru złożonego, np. 1
* token - **OBOWIĄZKOWY** parametr, token uwierzytelniający użytkownika

### Statusy HTTP
* 201 - status używany, gdy operacja tworzenia pomiaru złożonego przebiegła pomyślnie
* 400 - status używany, gdy operacja tworzenia pomiaru złożonego się nie udała
* 401 - status używany, gdy osoba nieautoryzowana próbuje użyć endpointu

### Przykładowy request
```
POST /measurements HTTP/1.1
Host: monitor-prodd.herokuapp.com
Content-Type: application/json

{
    "sensor_id": "sensor_1",
    "time_window": 5,
    "calculation_frequency": 1,
    "token": "dfdfsdf333"
}
```

### Przykładowy response
```
{
    "complex_measurement_id": 123
}
```

## DELETE /measurements/{sensor_id}
Używany przez klienta webowego do usunięcia pomiaru złożonego zapoczątkowanego na danym {sensor_id}.

Tylko osoba która stworzyła dany pomiar złożony może go usunąć.

### URL
`https://monitor-prodd.herokuapp.com/measurements/sensor_1`

### Informacje
* Format odpowiedzi : JSON

### Parametry
* sensor_id - **OBOWIĄZKOWY** parametr, id sensora z którego zamierzamy usunąć pomiar złożony.

### Statusy HTTP
* 201 - status używany, gdy operacja usunięcia pomiaru złożonego się udała
* 404 - status używany, gdy operacja usunięcia pomiaru złożonego się nie udała (nieautoryzowane usunięcie lub błąd)
* 401 - status używany, gdy użytkonik nieautoryzowany próbuje usunąć pomiar lub pomiar nie jest jego.

### Przykładowy request
```
DELETE /measurements/sensor_1 HTTP/1.1
Host: monitor-prodd.herokuapp.com
Content-Type: application/json

{
  "token": "asdfsdfse3"
}
```

### Przykładowy response
```
{
    "complex_measurement_id": 123
}
```