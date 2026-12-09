# Actividad 9: Autenticación con mod_authn_dbd y MySQL

Guía paso a paso para proteger un directorio de Apache con usuarios y contraseñas guardados en una **base de datos MySQL**, usando los módulos `mod_dbd` y `mod_authn_dbd`.

> Sistema de referencia: **Ubuntu 26.04 LTS** con **Apache 2.4** y **MySQL 8.4** ya instalados.

---

## Índice

- [0. Cómo funciona](#0-cómo-funciona)
- [1. Instalar el controlador de MySQL para Apache](#1-instalar-el-controlador-de-mysql-para-apache)
- [2. Activar los módulos dbd y authn_dbd](#2-activar-los-módulos-dbd-y-authn_dbd)
- [3. Preparar la base de datos](#3-preparar-la-base-de-datos)
   - [3.1 Crear la base de datos y la tabla](#31-crear-la-base-de-datos-y-la-tabla)
   - [3.2 Crear el usuario de MySQL para Apache](#32-crear-el-usuario-de-mysql-para-apache)
   - [3.3 Añadir usuarios a la tabla](#33-añadir-usuarios-a-la-tabla)
- [4. Crear el directorio protegido](#4-crear-el-directorio-protegido)
- [5. Configurar Apache](#5-configurar-apache)
- [6. Comprobaciones](#6-comprobaciones)
- [7. Solución de problemas](#7-solución-de-problemas)

---

## 0. Cómo funciona

En las actividades anteriores los usuarios estaban en un fichero (`htpasswd` o `htdigest`). Aquí están en una **tabla de MySQL**:

```
Navegador ──usuario y contraseña──▶ Apache (mod_authn_dbd) ──consulta SQL──▶ MySQL
                                                              ◀── hash de la contraseña ──
```

| Módulo | Para qué sirve |
|---|---|
| `mod_dbd` | Gestiona las conexiones de Apache con la base de datos (las abre y las reutiliza) |
| `mod_authn_dbd` | Comprueba el usuario y la contraseña con una consulta SQL |
| `libaprutil1-dbd-mysql` | Controlador que permite a Apache hablar con MySQL |

La autenticación sigue siendo de tipo **Basic** (el navegador muestra la misma ventana de usuario y contraseña); lo que cambia es **dónde** se guardan los usuarios.

**Ventaja:** se pueden añadir, cambiar o borrar usuarios con SQL (o desde phpMyAdmin) sin tocar ficheros ni reiniciar Apache.

### Esquema final

| Elemento | Valor |
|---|---|
| Directorio protegido | `/var/www/html/privado` → `http://localhost/privado/` |
| Base de datos | `apache_auth` |
| Tabla | `usuarios` (columnas `usuario` y `clave`) |
| Usuario de MySQL que usa Apache | `apache_auth`, solo con permiso de lectura (`SELECT`) |
| Usuarios web | `alumno1`, `alumno2` |

[⬆ Volver al índice](#índice)

---

## 1. Instalar el controlador de MySQL para Apache

```bash
sudo apt update
sudo apt install -y libaprutil1-dbd-mysql
```

Comprobación:

```bash
dpkg -l | grep libaprutil1-dbd
```

Debe aparecer `libaprutil1-dbd-mysql` con `ii` al principio (instalado).

![Foto1](/img/Tema1/Act9/prac_aute(3)1.png)

[⬆ Volver al índice](#índice)

---

## 2. Activar los módulos dbd y authn_dbd

```bash
sudo a2enmod dbd authn_dbd
sudo systemctl restart apache2
```

Comprobación:

```bash
apache2ctl -M | grep dbd
```

Deben aparecer:

```
 dbd_module (shared)
 authn_dbd_module (shared)
```

![Foto2](/img/Tema1/Act9/prac_aute(3)2.png)

[⬆ Volver al índice](#índice)

---

## 3. Preparar la base de datos

Entra en MySQL como administrador:

```bash
sudo mysql
```

### 3.1 Crear la base de datos y la tabla

```sql
CREATE DATABASE apache_auth;
USE apache_auth;

CREATE TABLE usuarios (
    usuario VARCHAR(50)  NOT NULL PRIMARY KEY,
    clave   VARCHAR(255) NOT NULL
);
```

- `usuario`: nombre con el que se entra. Es clave primaria, así que no se puede repetir.
- `clave`: **hash** de la contraseña (nunca la contraseña en texto plano).

![Foto3](/img/Tema1/Act9/prac_aute(3)3.png)

### 3.2 Crear el usuario de MySQL para Apache

Apache necesita un usuario de MySQL para hacer la consulta. Le damos **solo permiso de lectura** (`SELECT`) y **solo sobre esta base de datos**: así, aunque alguien consiguiera su contraseña, no podría modificar nada ni ver otras bases de datos.

```sql
CREATE USER 'apache_auth'@'localhost' IDENTIFIED BY 'ApacheAuth_2026!';
GRANT SELECT ON apache_auth.* TO 'apache_auth'@'localhost';
FLUSH PRIVILEGES;
```

![Foto4](/img/Tema1/Act9/prac_aute(3)4.png)

| Parte | Significado |
|---|---|
| `'apache_auth'@'localhost'` | Usuario que solo puede conectarse desde el propio servidor |
| `IDENTIFIED BY '...'` | Su contraseña. Debe cumplir la política de contraseñas de MySQL (8+ caracteres, mayúsculas, minúsculas, números y símbolos) |
| `GRANT SELECT` | Solo puede leer |
| `ON apache_auth.*` | Solo en las tablas de la base de datos `apache_auth` |
| `FLUSH PRIVILEGES` | Recarga los permisos |

> **Importante:** la contraseña de este usuario **no puede llevar comas, espacios, `;` ni `|`**, porque en la configuración de Apache (`DBDParams`) esos caracteres separan los parámetros.

Comprueba los permisos y sal de MySQL:

```sql
SHOW GRANTS FOR 'apache_auth'@'localhost';
EXIT;
```

![Foto5](/img/Tema1/Act9/prac_aute(3)5.png)

### 3.3 Añadir usuarios a la tabla

Las contraseñas se guardan cifradas. Generamos el hash con `htpasswd` (del paquete `apache2-utils`) usando **bcrypt** (`-B`):

```bash
htpasswd -nbB alumno1 Alumno1_clave
htpasswd -nbB alumno2 Alumno2_clave
```

![Foto6](/img/Tema1/Act9/prac_aute(3)6.png)

| Opción | Significado |
|---|---|
| `-n` | Muestra el resultado por pantalla en lugar de guardarlo en un fichero |
| `-b` | La contraseña se pasa en el propio comando |
| `-B` | Cifra con bcrypt (el más seguro que admite Apache) |

Cada comando muestra una línea `usuario:hash`, por ejemplo:

```
alumno1:$2y$05$Xk3m9QpL...
```

Copia **solo la parte de después de los dos puntos** (empieza por `$2y$`) e insértala en la tabla. Cada vez que ejecutes `htpasswd` el hash sale distinto, así que usa el que te haya salido a ti:

```bash
sudo mysql apache_auth
``

```sql
INSERT INTO usuarios (usuario, clave) VALUES ('alumno1', '$2y$05$...hash_de_alumno1...');
INSERT INTO usuarios (usuario, clave) VALUES ('alumno2', '$2y$05$...hash_de_alumno2...');
SELECT * FROM usuarios;
EXIT;
```

![Foto7](/img/Tema1/Act9/prac_aute(3)7.png)

> Usa **comillas simples** alrededor del hash: así MySQL no interpreta los `$`.

[⬆ Volver al índice](#índice)

---

## 4. Crear el directorio protegido

Usamos el host virtual por defecto (`/var/www/html`). Si no está activo, actívalo con `sudo a2ensite 000-default.conf`.

```bash
sudo mkdir -p /var/www/html/privado
echo '<h1>Zona privada: autenticado con MySQL (mod_authn_dbd)</h1>' | sudo tee /var/www/html/privado/index.html
sudo chown -R www-data:www-data /var/www/html/privado
```

![Foto8](/img/Tema1/Act9/prac_aute(3)8.png)

Antes de protegerlo, comprueba que se ve sin contraseña en `http://localhost/privado/`.

[⬆ Volver al índice](#índice)

---

## 5. Configurar Apache

Creamos un archivo de configuración propio:

```bash
sudo nano /etc/apache2/conf-available/auth-mysql.conf
```

```apache
# --- Conexión con MySQL (mod_dbd) ---
DBDriver mysql
DBDParams "host=localhost dbname=apache_auth user=apache_auth pass=ApacheAuth_2026!"
DBDMin  1
DBDKeep 2
DBDMax  10
DBDExptime 300

# --- Directorio protegido (mod_authn_dbd) ---
<Directory /var/www/html/privado>
    AuthType Basic
    AuthName "Zona privada (usuarios en MySQL)"
    AuthBasicProvider dbd
    AuthDBDUserPWQuery "SELECT clave FROM usuarios WHERE usuario = %s"
    Require valid-user
</Directory>
```

![Foto9](/img/Tema1/Act9/prac_aute(3)9.png)

| Directiva | Para qué sirve |
|---|---|
| `DBDriver mysql` | Controlador de base de datos que se usa |
| `DBDParams` | Datos de conexión: servidor, base de datos, usuario y contraseña de MySQL |
| `DBDMin` / `DBDKeep` / `DBDMax` | Conexiones mínimas, que se mantienen abiertas y máximas |
| `DBDExptime` | Segundos que una conexión sin usar sigue abierta |
| `AuthType Basic` | Tipo de autenticación (ventana de usuario y contraseña) |
| `AuthName` | Texto que aparece en la ventana |
| `AuthBasicProvider dbd` | Los usuarios se comprueban en la base de datos, no en un fichero |
| `AuthDBDUserPWQuery` | Consulta que devuelve el hash de la contraseña. `%s` se sustituye por el usuario que escribe el visitante |
| `Require valid-user` | Deja pasar a cualquier usuario de la tabla |

> Las directivas `DBD...` no pueden ir dentro de `<Directory>`: van a nivel de servidor (o de `<VirtualHost>`).

Protegemos el archivo, porque contiene la contraseña de MySQL:

```bash
sudo chmod 640 /etc/apache2/conf-available/auth-mysql.conf
```

Activamos la configuración, comprobamos la sintaxis y recargamos Apache:

```bash
sudo a2enconf auth-mysql
sudo apache2ctl configtest
sudo systemctl reload apache2
```

![Foto10](/img/Tema1/Act9/prac_aute(3)10.png)

Debe aparecer `Syntax OK`.

> **Alternativa:** también se puede poner todo este bloque al final de `/etc/apache2/apache2.conf`, como en la actividad 8. Con un archivo aparte es más fácil activarlo y desactivarlo (`a2enconf` / `a2disconf`).

[⬆ Volver al índice](#índice)

---

## 6. Comprobaciones

### 6.1 Desde el navegador

> Usa una **ventana privada nueva** en cada prueba, porque el navegador recuerda las credenciales.

| Prueba | Resultado esperado |
|---|---|
| `http://localhost/privado/` con `alumno1` / `Alumno1_clave` | ✅ Entra |
| `http://localhost/privado/` con `alumno1` y una contraseña incorrecta | ❌ Vuelve a pedir la contraseña |
| `http://localhost/privado/` con un usuario que no está en la tabla | ❌ Vuelve a pedir la contraseña |

![Foto11](/img/Tema1/Act9/prac_aute(3)11.png)

### 6.2 Desde la terminal con curl

```bash
# Sin usuario → 401 Unauthorized
curl -I http://localhost/privado/

# Usuario correcto → 200 OK
curl -I -u alumno1:Alumno1_clave http://localhost/privado/

# Contraseña incorrecta → 401 Unauthorized
curl -I -u alumno1:mal http://localhost/privado/
```

![Foto12](/img/Tema1/Act9/prac_aute(3)12.png)

### 6.3 Añadir un usuario sin tocar Apache

Esta es la ventaja de tener los usuarios en MySQL. Genera el hash e insértalo:

```bash
htpasswd -nbB alumno3 Alumno3_clave
```

```bash
sudo mysql apache_auth
```

```sql
INSERT INTO usuarios (usuario, clave) VALUES ('alumno3', '$2y$05$...hash_de_alumno3...');
EXIT;
```

Sin reiniciar Apache, `alumno3` ya puede entrar:

```bash
curl -I -u alumno3:Alumno3_clave http://localhost/privado/
```

![Foto13](/img/Tema1/Act9/prac_aute(3)13.png)

Y si lo borras de la tabla, deja de poder entrar al momento:

```bash
sudo mysql apache_auth -e "DELETE FROM usuarios WHERE usuario = 'alumno3';"
```

### 6.4 En el log de errores

```bash
sudo tail /var/log/apache2/error.log
```

![Foto14](/img/Tema1/Act9/prac_aute(3)14.png)

Con un usuario que no existe aparece un mensaje parecido a:

```
AH01807: user `pepe' not found: /privado/
```

[⬆ Volver al índice](#índice)

---

## 7. Solución de problemas

Ante cualquier fallo, lo primero es mirar el log:

```bash
sudo tail -n 20 /var/log/apache2/error.log
```

| Problema | Causa probable / solución |
|---|---|
| `Invalid command 'DBDriver'` al hacer `configtest` | Falta el módulo: `sudo a2enmod dbd authn_dbd && sudo systemctl restart apache2`. |
| `Can't load driver file apr_dbd_mysql.so` | Falta el controlador: `sudo apt install -y libaprutil1-dbd-mysql` y reinicia Apache. |
| Error 500 y en el log `Failed to acquire database connection` o `Access denied for user 'apache_auth'` | Los datos de `DBDParams` no coinciden con el usuario de MySQL. Prueba a entrar con ellos: `mysql -u apache_auth -p apache_auth`. |
| Error 500 y la contraseña de `DBDParams` tiene comas, espacios, `;` o `\|` | Esos caracteres rompen `DBDParams`. Cambia la contraseña del usuario de MySQL (`ALTER USER`) por una sin ellos. |
| `ERROR 1819 ... does not satisfy the current policy requirements` al crear el usuario | La contraseña no cumple la política de MySQL. Usa una más fuerte. |
| No deja entrar con un usuario que sí está en la tabla | El hash está mal copiado (falta un trozo o se copió también `usuario:`). Revísalo con `SELECT * FROM usuarios;` y vuelve a generarlo. |
| No pide contraseña | La configuración no está activa: `sudo a2enconf auth-mysql && sudo systemctl reload apache2`. Comprueba también que la ruta de `<Directory>` es exactamente `/var/www/html/privado`. |
| `http://localhost` muestra otra web | `000-default.conf` no está activo: `sudo a2ensite 000-default.conf`. |

Cambiar la contraseña de un usuario web:

```bash
htpasswd -nbB alumno1 NuevaClave
```

```bash
sudo mysql apache_auth -e "UPDATE usuarios SET clave = '\$2y\$05\$...nuevo_hash...' WHERE usuario = 'alumno1';"
```

> En la terminal, dentro de comillas dobles, cada `$` del hash se escribe como `\$`. Si te resulta más cómodo, entra con `sudo mysql apache_auth` y escribe el `UPDATE` dentro, con el hash entre comillas simples y sin `\`.

[⬆ Volver al índice](#índice)
