# barDockerizado

# Resumen
Tenemos 4 proyectos:
- Front (React). El frontal de la app. La idea es tener que tocar solo este
- Back (Resource-server, Java SpringBoot). El back de la app y tambien hace de servidor de recursos
- Auth (Auth-server, Java SpringBoot). Sirve para autenticar
- Print (Printer-server, Java SpringBoot). Sirve para imprimir, es un proyecto aparte para no mezclarlo con el back y que sea mas facil de mantener. Se comunica con el back mediante una API REST.
 
** TODO: Imprimir

# PRE-Requisitos
1. el PC debe poder conectarse a internet mediante wifi (Comprar adaptador si se trata de un sobremesa) -DONE
2. en windows poner la conexion para que siempre te devuelva la misma IP Privada 192.168.1.42  255.255.255.0  192.168.1.1  8.8.8.8   1.1.1.1 (segun puerta de enlace)
3. instalar docker desktop (ademas de Docker y docker compose) --done
4. a poder ser, coexistr con virtual box (ver posibilidad) por si hay que volver atrás
5. actualizar carta mediante liquibase (En el proyecto back resource-server resources->liquibase-scripts)
6. muy seguramente necesite Java para correr los .jar.... (o tal vez no esto debo investigar, SI hay que instalarlo)
7. (DESEADO) IDE InteliJ (Para back) y visual studio code (Para front) NO HACE FALTA
8. POSTMAN
9. dbeaver

# Primer Arranque
1. tendremos que ejecutar el .bat
  - Acordarse de meter los 3 proyectos junto con su docker file en la misma ubicacion que este 
  - mirar tambein las variables de entorno (.env)
  - ideal tener dbeaver o algun conector con la bbdd dockerizada (No habrá ninguna tabla creada en este punto)
     Host: localhost Port: 5432 Database: auth userDB
  - tarda un poquito a ser la 1º vez, muy rapido las siguientes (reintentar el resource-server en caso de error la 1º vez)
2. como está vacio tenemos que ejecutar scripts de liquibase en el siguiente orden:
	2.1º Auth:
		 - ubicacion: {{raiz_donde_este}}\auth\src\main\resources\docker
	     - ojo con el archivo de properties (Debe coincidir con la bbdd)
		 - docker compose -f docker-compose.liquibase.yml --env-file ./.env.local up
	2.2º Resource:
		 - ubicacion: {{raiz_donde_este}}\resource-server\src\main\resources\docker
	     - ojo con el archivo de properties (Debe coincidir con la bbdd)
		 - docker compose -f docker-compose.liquibase.yml --env-file ./.env.local up

-- Hasta aqui ya tendria todo lo necesario, tan solo falta crear los usuarios. Para eso no tenemos interaz grafica, sino postman:
3. Crear cliente (Bar) POST:
 POST http://localhost:9000/clients/create
{
    "clientId":"pruebaCliente2",
    "clientSecret":"secretCliente",
    "authenticationMethods": ["CLIENT_SECRET_BASIC"],
    "authorizationGrantTypes": ["AUTHORIZATION_CODE","REFRESH_TOKEN","CLIENT_CREDENTIALS"],
    "redirectUris": ["http://127.0.0.1:5173/authorized","http://192.168.1.42:5173/authorized"],
    "scopes": ["openid,profile"],
    "requireProofKey": true
}

4. crear usuario login (camareros):
 POST http://localhost:9000/auth/create 
 {
    "username":"pacoAdmin",
    "password":"admin",
    "roles": ["ROLE_ADMIN","ROLE_USER"],
    "mail": "pako.rc10.4@gmail.com"
}

Cada vez que quiera crear un camarero tengo que ejecutar esto y darle el rol que requiera


# y ahora..... ACCEDEMOS A NUESTRA APP:
1. arrancamos .bat 
2. abrimos google chrome en http://192.168.1.42:5173/
3. Arriba le clickamos en el boton de login
4. ponemos usuario y password. Si es correcto: Nos llegará un correo a gmail con un codigo
5. introducimos el codigo