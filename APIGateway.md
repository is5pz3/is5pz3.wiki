# Wprowadzenie

_W  systemie  może  działać  wiele  Monitorów,  a  cała  komunikacja  klient-Monitor(y)   ma odbywać  się  za pośrednictwem  API  Gateway  (brama  API).  Brama  agreguje  zapytania,  np.  wyszukiwanie  zasobów  będzie obejmować wszystkie podłączone Monitory._

Czyli APIGateway pozwala agregować wszystkie monitory co umożliwia zapytania które są wyszukiwane na wszystkich monitorach/hostach.

# Realizacja

## Opis

Technologia Java Spring.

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