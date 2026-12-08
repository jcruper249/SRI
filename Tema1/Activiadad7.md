# Actividad 7 - Autenticación
## Paso 1
Activar los modulos necesarios y crear usuarios, con este comando podemos activar el modulo ```sudo a2enmod authz_groupfile access_compat```
Y con esto creamos los usuarios:
```
sudo htpasswd -c /etc/apache2/.htpasswd usuario1
sudo htpasswd /etc/apache2/.htpasswd usuario2
sudo htpasswd /etc/apache2/.htpasswd usuario3
sudo htpasswd /etc/apache2/.htpasswd usuario4
sudo htpasswd /etc/apache2/.htpasswd usuario5
```

![Pract_aute1](/img/Tema1/Act7/prac_aute1.png)

## Paso 2
Ahora tenemos que crear los grupos para ello primero tenemos que crear el archivo ``` sudo nano /etc/apache2/grupos ``` que es donde estaran los grupos que creemos.
Una vez creado accederemos al fichero con ``` nano ```y añadiremos las siguientes lineas:
```
grupo1: usuario1 usuario2
grupo2: usuario3 usuario4 usuario5
```

![Pract_aute2](/img/Tema1/Act7/prac_aute2.png)

## Paso 3
Creacion de directorio privado1 y privado2 para hacerlo utilizaremos el comando ```mkdir``` y despues le crearemos un fichero index.html:

![Pract_aute3](/img/Tema1/Act7/prac_aute3.png)

```
echo "<h1>Bienvenido a Privado 1</h1>" | sudo tee /var/www/html/privado1/index.html
echo "<h1>Bienvenido a Privado 2</h1>" | sudo tee /var/www/html/privado2/index.html
```

![Pract_aute4](/img/Tema1/Act7/prac_aute4.png)

## Paso 4
Ahora accedemos al fichero de configuración de apache para poner las reglas de autentificacion ``` sudo nano /etc/apache2/apache2.conf ```
Y ahora ponemos las siguientes lineas al final del todo:
```
<Directory "/var/www/html/privado1">
    AuthType Basic
    AuthName "Acceso Privado 1 - Todos los usuarios"
    AuthUserFile "/etc/apache2/.htpasswd"
    Require valid-user
</Directory>

<Directory "/var/www/html/privado2">
    AuthType Basic
    AuthName "Acceso Privado 2 - Solo Grupo 1 y Localhost"
    AuthUserFile "/etc/apache2/.htpasswd"
    AuthGroupFile "/etc/apache2/grupos"
    Require group grupo1

    Order deny,allow
    Deny from all
    Allow from 127.0.0.1 ::1 localhost
    Satisfy all
</Directory>
```

![Pract_aute5](/img/Tema1/Act7/prac_aute5.png)

## Paso 5 - Estudio de Satisfy all vs Satisfy any
| Directiva | Lógica aplicada | Resultado al intentar entrar |
| :--- | :--- | :--- |
| **`Satisfy all`** | **Y lógico (AND):** exige cumplir **ambas** condiciones a la vez. | Desde `localhost`, pide usuario y contraseña y **solo** deja entrar a `usuario1` o `usuario2`. Desde cualquier otra IP externa, bloquea el acceso (`403 Forbidden`) sin pedir contraseña. |
| **`Satisfy any`** | **O lógico (OR):** basta con cumplir **una** de las dos condiciones. | Desde `localhost`, **entra directamente sin pedir contraseña** (cumple la regla de IP). Desde otra IP externa, sí pide usuario y contraseña del `grupo1`. |
