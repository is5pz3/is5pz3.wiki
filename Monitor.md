# Wprowadzenie
Komponent Monitor jest usługą, która agreguje dane od sensorów oraz udostępnia pomiary klientowi webowemu.

# Realizacja
## Opis
Komponent został wykonany w języku Java przy użyciu stosu technologicznego Java Spring. Kod usługi dostępny jest [tutaj](https://github.com/is5pz3/monitor).

## Uruchomienie
Docelowo komponent dostępny jest na platformie Heroku pod adresem https://monitor-manager-prod.herokuapp.com/.

# API
Komponent udostępnia następujące endpointy:
* [POST /hosts](https://github.com/is5pz3/is5pz3/wiki/Monitor#post-hosts)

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