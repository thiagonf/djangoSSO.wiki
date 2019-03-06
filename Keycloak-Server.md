# Configuration Keycloak
## 1. Go to admin console keycloak (http://127.0.0.1:8080)
 - Homepage Keycloak Server 
![Index](https://raw.githubusercontent.com/wiki/thiagonf/djangosso/images/picture1.png)

 - Login page Keycloak Server
![Login](https://raw.githubusercontent.com/wiki/thiagonf/djangosso/images/picture2.png)

<br>

## 2. Create Realm
 - Page to create new Realm
![CreateRealm](https://raw.githubusercontent.com/wiki/thiagonf/djangosso/images/picture3.png)

<br>


## 3. Create Client
 - Page to create new Client(Click on Create, on the top right)
![CreateClient](https://raw.githubusercontent.com/wiki/thiagonf/djangosso/images/picture4.png)

- Add name client and save
![SaveClient](https://raw.githubusercontent.com/wiki/thiagonf/djangosso/images/picture5.png)

- Add valids URLS call client
![ValidURL](https://raw.githubusercontent.com/wiki/thiagonf/djangosso/images/picture6.png)

<br>


## 4. Create Scope
- Create Scope from application (This scope need to name audience)
![ValidURL](https://raw.githubusercontent.com/wiki/thiagonf/djangosso/images/picture7.png)

<br>

## 5. Create Mapper on Audience Scope
- Create Mapper(Select mapper type Audience)
![ValidURL](https://raw.githubusercontent.com/wiki/thiagonf/djangosso/images/picture8.png)

- Save Mapper Scope
![ValidURL](https://raw.githubusercontent.com/wiki/thiagonf/djangosso/images/picture9.png)

<br>

## 6. Add Scope on Client
- Select audience and click Add select
![ValidURL](https://raw.githubusercontent.com/wiki/thiagonf/djangosso/images/picture12.png)

<br>


## 7. Create User
- Create user
![ValidURL](https://raw.githubusercontent.com/wiki/thiagonf/djangosso/images/picture11.png)

- Edit password user
![ValidURL](https://raw.githubusercontent.com/wiki/thiagonf/djangosso/images/picture13.png)

<br>

## 8. Get Secret to configure Django-keycloak 
- Go to Client, select client and select Credentials
![ValidURL](https://raw.githubusercontent.com/wiki/thiagonf/djangosso/images/picture10.png)
