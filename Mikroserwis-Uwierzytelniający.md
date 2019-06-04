# Wprowadzenie
Komponent ten udostępnia usługę logowania, dzięki której użytkownik może bezpiecznie komunikować się z API Gateway, a wszystkie pozostałe komponenty mogą weryfikować uprawnienia użytkownika.

# Realizacja
## Opis
Komponent został wykonany w języku Java przy użyciu stosu technologicznego Java Spring. Kod usługi dostępny jest [tutaj](https://github.com/is5pz3/auth).

## Uruchomienie
Docelowo komponent dostępny jest na platformie Heroku pod adresem https://auth-prodd.herokuapp.com.

# API
Komponent udostępnia następujące endpointy:
* [POST /users/register](https://github.com/is5pz3/is5pz3/wiki/Mikroserwis-Uwierzytelniaj%C4%85cy#post-usersregister)
* [GET /users/login](https://github.com/is5pz3/is5pz3/wiki/Mikroserwis-Uwierzytelniaj%C4%85cy#post-userslogin)
* [GET /users/auth?authToken={auth_token}](https://github.com/is5pz3/is5pz3/wiki/Mikroserwis-Uwierzytelniaj%C4%85cy#get-usersauthauthtokenauthtoken)

## POST /users/register
Używany przez Mikroserwis Uwierzytelniający do utworzenia nowego użytkownika.

Jeżeli utworzenie przebiega pomyślnie, zwracamy od razu token, który użytkownik może używać do autoryzacji siebie.

### URL

### Informacje
* Format odpowiedzi : JSON

### Kody Odpowiedzi HTTP
* 201 - kod zwracany po pomyślnym utworzeniu użytkownika
* 409 - kod błędu zwracany jeśli użytkownik o danym loginie istnieje już w bazie
* 400 - kod błędu zwracany jeżeli hasło jest za słabe
 
### Parametry
* login - **OBOWIĄZKOWY** parametr, login użytkownika
* password - **OBOWIĄZKOWY** parametr, hasło użytkownika

### Przykładowy request
```
POST /hosts HTTP/1.1
Content-Type: application/json

{
  "login": "login",
  "password": "password"
}
```

### Przykładowy response
```
{
    "login": "login",
    "token": "token",
    "valid_through": "data_i_godzina"
}
```

## POST /users/login
Używany przez Mikroserwis Uwierzytelniający do autentykacji użytkownika. W headerze podajemy hasło (headery nie logowane). Zwracany jest JWT.

### URL

### Informacje
* Format odpowiedzi : JSON

### Kody Odpowiedzi HTTP
* 200 - kod zwracany po pomyślnym przetworzeniu żądania
* 404 - kod błędu zwracany jeśli login/hasło nie istnieją w bazie
* 400 - inna sytuacja
 
### Parametry
* login - **OBOWIĄZKOWY** parametr, login użytkownika
* password - **OBOWIĄZKOWY** parametr, hasło użytkownika umieszczone w **headerze** requestu

### Przykładowy request
```
GET /hosts/host_1 HTTP/1.1
password: "password"
Content-Type: application/json
```

### Przykładowy response
```
{
    "login": "login",
    "token": "token",
    "valid_through": "data_i_godzina"
}
```

## GET /users/auth?authToken={authToken}
Używany do pobierania loginu użytkonika na podstawie tokenu autoryzacyjnego.

### URL

### Informacje
* Format odpowiedzi : JSON

### Kody Odpowiedzi HTTP
* 200 - kod zwracany po pomyślnym przetworzeniu żądania
* 404 - kod błędu zwracany jeśli token nie pasuje do żadnego loginu
 
### Parametry
* token - **OBOWIĄZKOWY** parametr, token autoryzacyjny do zwrócenia loginu.

### Przykładowy request
```
GET /hosts?token="asdfsdf" HTTP/1.1
Content-Type: application/json
```

### Przykładowy response
```
{
    "login": "login",
    "token": "token",
    "valid_through": "data_i_godzina"
}
```