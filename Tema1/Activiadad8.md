# Actividad 8: Autenticación Digest en Apache

Guía paso a paso para proteger dos directorios del host virtual por defecto de Apache con **autenticación Digest** (`mod_auth_digest`), usando usuarios de dos dominios distintos creados con `htdigest`.

> Sistema de referencia: **Ubuntu 26.04 LTS** con **Apache 2.4** ya instalado.

---

## Índice

- [0. Qué es la autenticación Digest](#0-qué-es-la-autenticación-digest)
- [1. Activar el host virtual por defecto](#1-activar-el-host-virtual-por-defecto)
- [2. Crear los directorios grupo1 y grupo2](#2-crear-los-directorios-grupo1-y-grupo2)
- [3. Activar el módulo auth_digest](#3-activar-el-módulo-auth_digest)
- [4. Crear los usuarios con htdigest](#4-crear-los-usuarios-con-htdigest)
- [5. Configurar el acceso a cada directorio](#5-configurar-el-acceso-a-cada-directorio)
- [6. Comprobaciones](#6-comprobaciones)
- [7. Solución de problemas](#7-solución-de-problemas)

---

## 0. Qué es la autenticación Digest

Apache tiene dos tipos de autenticación HTTP:

| | Basic (`mod_auth_basic`) | Digest (`mod_auth_digest`) |
|---|---|---|
| Cómo viaja la contraseña | Codificada en Base64 (se puede leer) | Nunca viaja: se envía un resumen MD5 |
| Herramienta para crear usuarios | `htpasswd` | `htdigest` |
| Dominio (realm) | Opcional | Obligatorio: forma parte del usuario |

En Digest, cada usuario pertenece a un **dominio** (*realm*). En el fichero se guarda `usuario:dominio:hash`, y el hash se calcula con el usuario, el dominio y la contraseña. Por eso, si un directorio pide el dominio `dominio1`, un usuario de `dominio2` no puede entrar aunque esté en el mismo fichero.

El dominio que pide cada directorio se indica con la directiva `AuthName`, que tiene que coincidir exactamente con el dominio usado en `htdigest`.

[⬆ Volver al índice](#índice)

---

## 1. Activar el host virtual por defecto

El host virtual por defecto de Apache es `000-default.conf` y su raíz es `/var/www/html`. Comprueba si está activo:

```bash
ls /etc/apache2/sites-enabled/
```

Si no aparece `000-default.conf` (por ejemplo, porque se desactivó en una práctica anterior), actívalo:

```bash
sudo a2ensite 000-default.conf
sudo systemctl reload apache2
```

Comprueba que responde abriendo `http://localhost` (debe salir la página por defecto de Apache).

[⬆ Volver al índice](#índice)

---

## 2. Crear los directorios grupo1 y grupo2

```bash
sudo mkdir -p /var/www/html/grupo1 /var/www/html/grupo2
```

![captura1](/img/Tema1/Act8/prac_aute(2)1.png)

Creamos una página en cada uno para saber en cuál estamos:

```bash
echo '<h1>Zona privada de grupo1 (dominio1)</h1>' | sudo tee /var/www/html/grupo1/index.html
echo '<h1>Zona privada de grupo2 (dominio2)</h1>' | sudo tee /var/www/html/grupo2/index.html
sudo chown -R www-data:www-data /var/www/html/grupo1 /var/www/html/grupo2
```

![captura2](/img/Tema1/Act8/prac_aute(2)2.png)

Antes de protegerlos, comprueba que se ven sin contraseña:

- `http://localhost/grupo1/`
- `http://localhost/grupo2/`

[⬆ Volver al índice](#índice)

---

## 3. Activar el módulo auth_digest

```bash
sudo a2enmod auth_digest
sudo systemctl restart apache2
```

Comprobación:

```bash
apache2ctl -M | grep digest
```

Debe aparecer `auth_digest_module (shared)`.

![captura3](/img/Tema1/Act8/prac_aute(2)3.png)

[⬆ Volver al índice](#índice)

---

## 4. Crear los usuarios con htdigest

`htdigest` viene en el paquete `apache2-utils` (normalmente ya instalado con Apache):

```bash
sudo apt install -y apache2-utils
```

La sintaxis es:

```
htdigest [-c] fichero dominio usuario
```

- `-c` **crea** el fichero. Úsalo **solo la primera vez**: si lo vuelves a usar, borra todos los usuarios anteriores.
- `dominio` es el *realm*, y tiene que coincidir con el `AuthName` de la configuración.

### 4.1 Usuarios del dominio1

```bash
# Primera vez: con -c para crear el fichero
sudo htdigest -c /etc/apache2/.htdigest dominio1 usuario1
# A partir de aquí, SIN -c
sudo htdigest /etc/apache2/.htdigest dominio1 usuario2
```

![captura4](/img/Tema1/Act8/prac_aute(2)4.png)

### 4.2 Usuarios del dominio2

```bash
sudo htdigest /etc/apache2/.htdigest dominio2 usuario3
sudo htdigest /etc/apache2/.htdigest dominio2 usuario4
```

![captura5](/img/Tema1/Act8/prac_aute(2)5.png)

Cada comando pide la contraseña dos veces (no se ve al escribirla).

### 4.3 Permisos y comprobación del fichero

```bash
sudo chown root:www-data /etc/apache2/.htdigest
sudo chmod 640 /etc/apache2/.htdigest
sudo cat /etc/apache2/.htdigest
```

- `chown root:www-data`: el dueño es `root` y el grupo `www-data` (el usuario con el que funciona Apache).
- `chmod 640`: `root` puede leer y escribir, Apache solo leer y el resto de usuarios nada.

Debe verse una línea por usuario con el formato `usuario:dominio:hash`:

```
usuario1:dominio1:5f3c...
usuario2:dominio1:a81b...
usuario3:dominio2:c94e...
usuario4:dominio2:07d2...
```

![captura6](/img/Tema1/Act8/prac_aute(2)6.png)

[⬆ Volver al índice](#índice)

---

## 5. Configurar el acceso a cada directorio

La configuración se hace en el archivo principal de Apache, `apache2.conf`:

```bash
sudo nano /etc/apache2/apache2.conf
```

Busca los bloques `<Directory>` que ya trae el archivo (`<Directory />`, `<Directory /usr/share>` y `<Directory /var/www/>`) y añade estos dos bloques **justo debajo** de `<Directory /var/www/>`:

```apache
# grupo1: sólo usuarios del dominio1
<Directory /var/www/html/grupo1>
    AuthType Digest
    AuthName "dominio1"
    AuthDigestDomain /grupo1/
    AuthDigestProvider file
    AuthUserFile /etc/apache2/.htdigest
    Require valid-user
</Directory>

# grupo2: sólo usuarios del dominio2
<Directory /var/www/html/grupo2>
    AuthType Digest
    AuthName "dominio2"
    AuthDigestDomain /grupo2/
    AuthDigestProvider file
    AuthUserFile /etc/apache2/.htdigest
    Require valid-user
</Directory>
```

![captura7](/img/Tema1/Act8/prac_aute(2)7.png)

> Al estar en `apache2.conf`, esta configuración se aplica a todo Apache: a cualquier sitio que sirva esos directorios. En este caso solo el host virtual por defecto usa `/var/www/html`.

| Directiva | Para qué sirve |
|---|---|
| `AuthType Digest` | Usa autenticación Digest en lugar de Basic |
| `AuthName "dominio1"` | Dominio (realm) que se pide. Debe coincidir con el de `htdigest` |
| `AuthDigestDomain /grupo1/` | URL protegida por este dominio (el navegador reutiliza las credenciales dentro de ella) |
| `AuthDigestProvider file` | Los usuarios se leen de un fichero |
| `AuthUserFile` | Ruta del fichero creado con `htdigest` |
| `Require valid-user` | Deja pasar a cualquier usuario válido **de ese dominio** |

Comprueba la sintaxis y recarga Apache:

```bash
sudo apache2ctl configtest
sudo systemctl reload apache2
```

Debe aparecer `Syntax OK`.

[⬆ Volver al índice](#índice)

---

## 6. Comprobaciones

### 6.1 Desde el navegador

> El navegador recuerda las credenciales mientras está abierto. Para cada prueba usa una **ventana privada nueva** (`Ctrl+Shift+P` en Firefox, `Ctrl+Shift+N` en Chrome).

| Prueba | Resultado esperado |
|---|---|
| `http://localhost/grupo1/` con `usuario1` | ✅ Entra |
| `http://localhost/grupo1/` con `usuario3` | ❌ Vuelve a pedir la contraseña (401) |

![captura8](/img/Tema1/Act8/prac_aute(2)8.png)

| `http://localhost/grupo2/` con `usuario3` | ✅ Entra |
| `http://localhost/grupo2/` con `usuario1` | ❌ Vuelve a pedir la contraseña (401) |

![captura9](/img/Tema1/Act8/prac_aute(2)9.png)

### 6.2 Desde la terminal con curl

Cambia `CLAVE1` y `CLAVE3` por las contraseñas que pusiste:

```bash
# Sin usuario → 401 Unauthorized
curl -I http://localhost/grupo1/

# usuario1 (dominio1) en grupo1 → 200 OK
curl -I --digest -u usuario1:CLAVE1 http://localhost/grupo1/

# usuario3 (dominio2) en grupo1 → 401 Unauthorized
curl -I --digest -u usuario3:CLAVE3 http://localhost/grupo1/

# usuario3 (dominio2) en grupo2 → 200 OK
curl -I --digest -u usuario3:CLAVE3 http://localhost/grupo2/

# usuario1 (dominio1) en grupo2 → 401 Unauthorized
curl -I --digest -u usuario1:CLAVE1 http://localhost/grupo2/
```

En la respuesta sin usuario se ve que Apache pide Digest y el dominio:

```
WWW-Authenticate: Digest realm="dominio1", nonce="...", algorithm=MD5, domain="/grupo1/", qop="auth"
```

### 6.3 En el log de errores

Los intentos fallidos quedan registrados:

```bash
sudo tail /var/log/apache2/error.log
```

Al entrar con `usuario3` en `grupo1` aparece un mensaje parecido a:

```
AH01790: user `usuario3' in realm `dominio1' not found: /grupo1/
```

Esto demuestra que el usuario existe, pero no en ese dominio.

[⬆ Volver al índice](#índice)

---

## 7. Solución de problemas

| Problema | Causa probable / solución |
|---|---|
| `Invalid command 'AuthDigestProvider'` al hacer `configtest` | Falta el módulo: `sudo a2enmod auth_digest && sudo systemctl restart apache2`. |
| No pide contraseña | Comprueba que los bloques `<Directory>` están en `apache2.conf` (y no dentro de otro bloque), que la ruta es exactamente `/var/www/html/grupo1` y que has recargado Apache. |
| No deja entrar a nadie | El `AuthName` no coincide con el dominio de `htdigest` (distingue mayúsculas). Revísalo con `sudo cat /etc/apache2/.htdigest`. |
| Error 500 al entrar | Apache no puede leer el fichero: revisa permisos (`root:www-data`, `640`) y `sudo tail /var/log/apache2/error.log`. |
| Han desaparecido usuarios | Usaste `-c` más de una vez y se recreó el fichero. Vuelve a crearlos sin `-c`. |
| Entra sin pedir contraseña tras una prueba anterior | El navegador recuerda las credenciales. Usa una ventana privada nueva. |
| `http://localhost` muestra otra web (p. ej. WordPress) | `000-default.conf` no está activo. Actívalo con `sudo a2ensite 000-default.conf`. |

Cambiar la contraseña de un usuario (sin `-c`):

```bash
sudo htdigest /etc/apache2/.htdigest dominio1 usuario1
```

Borrar un usuario (no hay opción en `htdigest`, se borra su línea):

```bash
sudo sed -i '/^usuario2:dominio1:/d' /etc/apache2/.htdigest
```

[⬆ Volver al índice](#índice)
