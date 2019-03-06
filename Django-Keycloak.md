# Configuration Django-Keycloak
## 1. Go to Django-admin (http://127.0.0.1:8000/admin)
 - Models create with Django-Keycloak Lib 
![Models](https://raw.githubusercontent.com/wiki/thiagonf/djangosso/images/picture14.png)

<br>

## 2. Create Server
 - Click server and add new server
![NewServer](https://raw.githubusercontent.com/wiki/thiagonf/djangosso/images/picture15.png)

<br>


## 3. Create Realms
 - Go to Keycloak models, click Reamls models and add new Realms
![CreateReamls](https://raw.githubusercontent.com/wiki/thiagonf/djangosso/images/picture16.png)

<br>


## 4. Refresh OpenID Connect .well-know
- Select the Realm that was created and select action Refresh OpenID Connect .well-know
![ReresRealm](https://raw.githubusercontent.com/wiki/thiagonf/djangosso/images/picture17.png)
    * **OBS:** If configuration was ok, when you click in the realm, the field well known oidc was differente.

- .well-know field is update
![ReresRealm](https://raw.githubusercontent.com/wiki/thiagonf/djangosso/images/picture18.png)

<br>