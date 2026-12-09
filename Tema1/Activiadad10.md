# Actividad 10: HTTPS en Apache con certificado autofirmado y con Let's Encrypt

Guía paso a paso para configurar **HTTPS** en un servidor Apache que se ejecuta en una **instancia EC2 de AWS** con IP pública:

1. Con un **certificado autofirmado** creado con `openssl`.
2. Con un **certificado válido de Let's Encrypt** obtenido con `certbot`, usando un dominio gratuito de **No-IP**.

> Sistema de referencia: instancia EC2 con **Ubuntu Server 24.04 LTS** (o superior).

---

## Índice

- [0. Conceptos previos](#0-conceptos-previos)
   - [0.1 Cifrado asimétrico](#01-cifrado-asimétrico)
   - [0.2 Certificados y HTTPS](#02-certificados-y-https)
- [1. Preparar la instancia EC2](#1-preparar-la-instancia-ec2)
   - [1.1 Crear la instancia](#11-crear-la-instancia)
   - [1.2 Asignar una IP elástica](#12-asignar-una-ip-elástica)
   - [1.3 Conectarse por SSH](#13-conectarse-por-ssh)
   - [1.4 Instalar Apache](#14-instalar-apache)
- [Parte 1: Certificado autofirmado](#parte-1-certificado-autofirmado)
- [2. Crear el certificado con openssl](#2-crear-el-certificado-con-openssl)
- [3. Activar el módulo ssl](#3-activar-el-módulo-ssl)
- [4. Configurar el virtual host SSL](#4-configurar-el-virtual-host-ssl)
- [5. Redirigir HTTP a HTTPS](#5-redirigir-http-a-https)
- [6. Comprobar el certificado autofirmado](#6-comprobar-el-certificado-autofirmado)
- [Parte 2: Let's Encrypt y certbot](#parte-2-lets-encrypt-y-certbot)
- [7. Registrar un dominio en No-IP](#7-registrar-un-dominio-en-no-ip)
- [8. Preparar Apache para el dominio](#8-preparar-apache-para-el-dominio)
- [9. Instalar certbot](#9-instalar-certbot)
- [10. Obtener el certificado](#10-obtener-el-certificado)
- [11. Comprobar el certificado de Let's Encrypt](#11-comprobar-el-certificado-de-lets-encrypt)
- [12. Renovación automática](#12-renovación-automática)
- [13. Solución de problemas](#13-solución-de-problemas)

---

## 0. Conceptos previos

### 0.1 Cifrado asimétrico

En el cifrado asimétrico cada parte tiene **dos claves** relacionadas matemáticamente:

| Clave | Quién la tiene | Para qué sirve |
|---|---|---|
| **Pública** | Cualquiera | Cifrar mensajes para el dueño y verificar sus firmas |
| **Privada** | Solo el dueño | Descifrar lo cifrado con su clave pública y firmar |

Lo que se cifra con una clave solo se puede descifrar con la otra. Así, el servidor puede publicar su clave pública sin riesgo: solo él, con su clave privada, puede descifrar lo que le envían. Algoritmos típicos: **RSA** y **curvas elípticas (ECC)**.

### 0.2 Certificados y HTTPS

Un **certificado** es un fichero que une una clave pública con una identidad (un dominio), y está **firmado** por alguien:

| Tipo | Quién lo firma | Qué ve el navegador |
|---|---|---|
| Autofirmado | El propio servidor | ⚠️ Aviso de "conexión no segura", porque nadie de confianza lo avala. El tráfico sí va cifrado |
| De una autoridad (CA), como Let's Encrypt | Una autoridad de certificación de confianza | 🔒 Candado sin avisos |

En HTTPS, el navegador usa la clave pública del certificado para acordar con el servidor una clave de sesión, y a partir de ahí todo el tráfico va cifrado. En Apache, HTTPS lo proporciona el módulo **`mod_ssl`** y usa el **puerto 443**.

[⬆ Volver al índice](#índice)

---

## 1. Preparar la instancia EC2

### 1.1 Crear la instancia

En la consola de AWS, **EC2 → Lanzar instancia**:

| Opción | Valor |
|---|---|
| Nombre | `practica-https` |
| AMI | Ubuntu Server 24.04 LTS |
| Tipo | `t2.micro` (o el disponible en tu laboratorio) |
| Par de claves | Crea uno nuevo (p. ej. `vockey` o `practica-https`) y descarga el `.pem` |
| Grupo de seguridad | Permitir **SSH (22)**, **HTTP (80)** y **HTTPS (443)** desde cualquier lugar (`0.0.0.0/0`) |

> Sin el puerto **443** abierto en el grupo de seguridad, HTTPS no funcionará aunque Apache esté bien configurado. Sin el **80**, Let's Encrypt no podrá validar el dominio.

### 1.2 Asignar una IP elástica

La IP pública de una instancia cambia cada vez que se para y se arranca. Como el dominio de No-IP apuntará a ella, conviene que sea fija:

1. **EC2 → Direcciones IP elásticas → Asignar dirección IP elástica**.
2. Selecciónala → **Acciones → Asociar dirección IP elástica** → elige tu instancia.

Apunta esta IP: es la que usaremos en toda la práctica (en esta guía, `IP_PUBLICA`).

### 1.3 Conectarse por SSH

Desde tu equipo, en la carpeta donde está el `.pem`:

```bash
chmod 400 practica-https.pem
ssh -i practica-https.pem ubuntu@IP_PUBLICA
```

### 1.4 Instalar Apache

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y apache2
sudo systemctl enable --now apache2
```

Comprueba que responde abriendo `http://IP_PUBLICA` en el navegador (debe salir la página por defecto de Apache).

[⬆ Volver al índice](#índice)

---

# Parte 1: Certificado autofirmado

## 2. Crear el certificado con openssl

Con un solo comando se crean la clave privada y el certificado:

```bash
sudo openssl req \
  -x509 \
  -nodes \
  -days 365 \
  -newkey rsa:2048 \
  -keyout /etc/ssl/private/apache-selfsigned.key \
  -out /etc/ssl/certs/apache-selfsigned.crt \
  -subj "/C=ES/ST=Almeria/L=Almeria/O=IES/OU=IAW/CN=IP_PUBLICA/emailAddress=admin@iaw.com"
```

| Opción | Significado |
|---|---|
| `req -x509` | Crea un certificado autofirmado (en lugar de una petición para una CA) |
| `-nodes` | No cifra la clave privada con contraseña, para que Apache arranque sin pedirla |
| `-days 365` | Validez de un año |
| `-newkey rsa:2048` | Genera a la vez una clave RSA nueva de 2048 bits |
| `-keyout` | Dónde se guarda la **clave privada** |
| `-out` | Dónde se guarda el **certificado** (contiene la clave pública) |
| `-subj` | Datos del certificado sin preguntarlos uno a uno |

Campos de `-subj`:

| Campo | Significado | Ejemplo |
|---|---|---|
| `C` | País (2 letras) | `ES` |
| `ST` | Provincia | `Almeria` |
| `L` | Localidad | `Almeria` |
| `O` | Organización | `IES` |
| `OU` | Departamento | `IAW` |
| `CN` | **Nombre común**: la IP pública o el dominio del servidor | `IP_PUBLICA` |
| `emailAddress` | Correo de contacto | `admin@iaw.com` |

> Cambia `IP_PUBLICA` por la IP elástica de tu instancia y el resto de datos por los tuyos.

Comprobación:

```bash
sudo ls -l /etc/ssl/private/apache-selfsigned.key /etc/ssl/certs/apache-selfsigned.crt
sudo openssl x509 -in /etc/ssl/certs/apache-selfsigned.crt -noout -subject -dates
```

[⬆ Volver al índice](#índice)

---

## 3. Activar el módulo ssl

```bash
sudo a2enmod ssl
sudo systemctl restart apache2
```

Comprobación:

```bash
apache2ctl -M | grep ssl
```

Debe aparecer `ssl_module (shared)`.

[⬆ Volver al índice](#índice)

---

## 4. Configurar el virtual host SSL

Apache trae un virtual host de ejemplo para HTTPS: `default-ssl.conf`. Lo editamos:

```bash
sudo nano /etc/apache2/sites-available/default-ssl.conf
```

Deja el bloque `<VirtualHost _default_:443>` así (cambia las dos líneas `SSLCertificate...` que ya trae por las de nuestro certificado):

```apache
<VirtualHost *:443>
    ServerAdmin admin@iaw.com
    DocumentRoot /var/www/html

    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined

    SSLEngine on
    SSLCertificateFile    /etc/ssl/certs/apache-selfsigned.crt
    SSLCertificateKeyFile /etc/ssl/private/apache-selfsigned.key
</VirtualHost>
```

| Directiva | Para qué sirve |
|---|---|
| `<VirtualHost *:443>` | El sitio escucha en el puerto de HTTPS |
| `SSLEngine on` | Activa SSL/TLS en este virtual host |
| `SSLCertificateFile` | Ruta del certificado |
| `SSLCertificateKeyFile` | Ruta de la clave privada |

Activamos el sitio, comprobamos y recargamos:

```bash
sudo a2ensite default-ssl.conf
sudo apache2ctl configtest
sudo systemctl reload apache2
```

Debe aparecer `Syntax OK`.

[⬆ Volver al índice](#índice)

---

## 5. Redirigir HTTP a HTTPS

Para que quien entre por `http://` acabe siempre en `https://`, activamos `mod_rewrite`:

```bash
sudo a2enmod rewrite
```

Y editamos el virtual host del puerto 80:

```bash
sudo nano /etc/apache2/sites-available/000-default.conf
```

```apache
<VirtualHost *:80>
    ServerAdmin admin@iaw.com
    DocumentRoot /var/www/html

    RewriteEngine On
    RewriteCond %{HTTPS} off
    RewriteRule ^ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]

    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```

| Línea | Significado |
|---|---|
| `RewriteEngine On` | Activa las reglas de reescritura |
| `RewriteCond %{HTTPS} off` | Solo si la petición **no** viene por HTTPS |
| `RewriteRule ^ https://%{HTTP_HOST}%{REQUEST_URI}` | Redirige a la misma dirección, pero con `https://` |
| `[L,R=301]` | Última regla y redirección permanente (301) |

```bash
sudo apache2ctl configtest
sudo systemctl restart apache2
```

[⬆ Volver al índice](#índice)

---

## 6. Comprobar el certificado autofirmado

### 6.1 En el navegador

1. Abre `https://IP_PUBLICA`.
2. Sale un aviso del tipo *"La conexión no es privada"* / *"Advertencia: riesgo potencial de seguridad"*. **Es lo esperado**: el certificado es autofirmado y el navegador no lo reconoce.
3. Pulsa **Avanzado → Continuar / Aceptar el riesgo**. Se verá la página de Apache por HTTPS.
4. Pulsa en el icono a la izquierda de la dirección → **Certificado** y comprueba que el emisor y el sujeto son tus datos (`O=IES`, `CN=IP_PUBLICA`...).

Comprueba también la redirección: al abrir `http://IP_PUBLICA` debe cambiar sola a `https://IP_PUBLICA`.

### 6.2 Desde la terminal

```bash
# Redirección: debe devolver 301 y Location: https://...
curl -I http://IP_PUBLICA

# HTTPS (-k acepta el certificado autofirmado): debe devolver 200
curl -Ik https://IP_PUBLICA

# Ver el certificado que presenta el servidor
echo | openssl s_client -connect IP_PUBLICA:443 2>/dev/null | openssl x509 -noout -subject -issuer -dates
```

En un certificado autofirmado, **`subject` e `issuer` son iguales**: el servidor se firma a sí mismo.

[⬆ Volver al índice](#índice)

---

# Parte 2: Let's Encrypt y certbot

**Let's Encrypt** es una autoridad de certificación gratuita. Sus certificados son reconocidos por todos los navegadores, pero solo se emiten para **nombres de dominio** (no para IPs), y antes de emitirlos comprueba que el dominio apunta a tu servidor. Por eso necesitamos un dominio: usaremos uno gratuito de **No-IP**.

## 7. Registrar un dominio en No-IP

1. Entra en [https://www.noip.com](https://www.noip.com) y crea una cuenta gratuita (confirma el correo).
2. Ve a **Dynamic DNS → No-IP Hostnames → Create Hostname**.
3. Rellena:

| Campo | Valor |
|---|---|
| Hostname | El nombre que quieras, p. ej. `practicahttps-tunombre` |
| Domain | Uno de los gratuitos, p. ej. `ddns.net` |
| Record Type | **DNS Host (A)** |
| IPv4 Address | La **IP elástica** de tu instancia |

4. Pulsa **Create Hostname**. Tu dominio será, por ejemplo, `practicahttps-tunombre.ddns.net` (en esta guía, `TU_DOMINIO`).

> En la cuenta gratuita de No-IP hay que **confirmar el hostname cada 30 días** (llega un correo de aviso). Si no, se desactiva.

Comprueba que el dominio ya apunta a tu instancia (puede tardar unos minutos):

```bash
ping -c 2 TU_DOMINIO
```

```bash
nslookup TU_DOMINIO
```

Debe salir tu IP elástica. Abre también `http://TU_DOMINIO` en el navegador.

[⬆ Volver al índice](#índice)

---

## 8. Preparar Apache para el dominio

`certbot` busca en Apache el virtual host cuyo `ServerName` coincide con el dominio. Lo añadimos a `000-default.conf`:

```bash
sudo nano /etc/apache2/sites-available/000-default.conf
```

Añade la línea `ServerName` debajo de `ServerAdmin`:

```apache
<VirtualHost *:80>
    ServerAdmin admin@iaw.com
    ServerName TU_DOMINIO
    DocumentRoot /var/www/html
    ...
```

```bash
sudo apache2ctl configtest
sudo systemctl reload apache2
```

[⬆ Volver al índice](#índice)

---

## 9. Instalar certbot

Se recomienda instalar `certbot` con **snap**, que lo mantiene actualizado:

```bash
sudo snap install core
sudo snap refresh core
sudo apt remove -y certbot
sudo snap install --classic certbot
sudo ln -fs /snap/bin/certbot /usr/bin/certbot
```

| Comando | Para qué sirve |
|---|---|
| `snap install core` / `snap refresh core` | Instala y actualiza la base de snap |
| `apt remove certbot` | Quita una posible versión antigua instalada con `apt` para que no haya conflictos |
| `snap install --classic certbot` | Instala certbot (`--classic` le da acceso al sistema para modificar Apache) |
| `ln -fs ...` | Crea un acceso directo para poder escribir solo `certbot` |

Comprobación:

```bash
certbot --version
```

[⬆ Volver al índice](#índice)

---

## 10. Obtener el certificado

Cambia `TU_CORREO` y `TU_DOMINIO` por los tuyos:

```bash
sudo certbot --apache -m TU_CORREO --agree-tos --no-eff-email -d TU_DOMINIO
```

| Opción | Significado |
|---|---|
| `--apache` | Usa el plugin de Apache: obtiene el certificado **y configura Apache** automáticamente |
| `-m TU_CORREO` | Correo para avisos de caducidad |
| `--agree-tos` | Acepta los términos del servicio |
| `--no-eff-email` | No compartir el correo con la EFF |
| `-d TU_DOMINIO` | Dominio para el que se pide el certificado |

Si todo va bien, termina con un mensaje parecido a:

```
Successfully received certificate.
Certificate is saved at: /etc/letsencrypt/live/TU_DOMINIO/fullchain.pem
Key is saved at:         /etc/letsencrypt/live/TU_DOMINIO/privkey.pem
...
Successfully deployed certificate for TU_DOMINIO to /etc/apache2/sites-available/000-default-le-ssl.conf
Congratulations! You have successfully enabled HTTPS on https://TU_DOMINIO
```

Qué ha hecho certbot:

| Fichero | Contenido |
|---|---|
| `/etc/letsencrypt/live/TU_DOMINIO/fullchain.pem` | Certificado (con la cadena de la CA) |
| `/etc/letsencrypt/live/TU_DOMINIO/privkey.pem` | Clave privada |
| `/etc/apache2/sites-available/000-default-le-ssl.conf` | Nuevo virtual host en el 443 con `ServerName TU_DOMINIO` y el certificado de Let's Encrypt (ya activado) |

Puedes verlo con:

```bash
sudo cat /etc/apache2/sites-available/000-default-le-ssl.conf
sudo certbot certificates
```

> El virtual host `default-ssl.conf` de la parte 1 puede seguir activo: Apache usa el de Let's Encrypt cuando se entra por el dominio (`ServerName`), y el autofirmado cuando se entra por la IP.

[⬆ Volver al índice](#índice)

---

## 11. Comprobar el certificado de Let's Encrypt

### 11.1 En el navegador

1. Abre `https://TU_DOMINIO`: ahora sale el **candado sin ningún aviso**.
2. Pulsa en el candado → **Certificado**: el emisor es **Let's Encrypt** y el sujeto es tu dominio.
3. Abre `http://TU_DOMINIO`: debe redirigir sola a `https://`.

### 11.2 Desde la terminal

```bash
# Sin -k: si el certificado no fuera válido, curl daría error
curl -I https://TU_DOMINIO

# Emisor y fechas del certificado
echo | openssl s_client -connect TU_DOMINIO:443 -servername TU_DOMINIO 2>/dev/null | openssl x509 -noout -subject -issuer -dates
```

Ahora el `issuer` es Let's Encrypt (distinto del `subject`), y la validez es de **90 días**.

### 11.3 Comparación de las dos partes

| | Autofirmado (parte 1) | Let's Encrypt (parte 2) |
|---|---|---|
| Lo firma | El propio servidor | Let's Encrypt (CA de confianza) |
| Navegador | ⚠️ Aviso de seguridad | 🔒 Candado sin avisos |
| Sirve para | IP o dominio | Solo dominios |
| Validez | La que elijas (365 días) | 90 días, renovación automática |
| Tráfico cifrado | Sí | Sí |

[⬆ Volver al índice](#índice)

---

## 12. Renovación automática

Los certificados de Let's Encrypt caducan a los 90 días. Al instalar certbot con snap se crea un temporizador que los renueva solo. Compruébalo:

```bash
systemctl list-timers | grep certbot
```

Y simula una renovación (no cambia nada, solo prueba que funcionaría):

```bash
sudo certbot renew --dry-run
```

Debe terminar con `Congratulations, all simulated renewals succeeded`.

[⬆ Volver al índice](#índice)

---

## 13. Solución de problemas

| Problema | Causa probable / solución |
|---|---|
| `https://IP_PUBLICA` no carga (se queda cargando) | El puerto **443** no está abierto en el grupo de seguridad de la instancia. |
| `Invalid command 'SSLEngine'` en `configtest` | Falta el módulo: `sudo a2enmod ssl && sudo systemctl restart apache2`. |
| `Invalid command 'RewriteEngine'` | Falta el módulo: `sudo a2enmod rewrite && sudo systemctl restart apache2`. |
| Apache no arranca tras configurar SSL | Rutas del certificado o la clave mal escritas. Revisa `sudo apache2ctl configtest` y `sudo journalctl -xeu apache2`. |
| Aviso de seguridad con el certificado autofirmado | Es lo normal en la parte 1. Pulsa *Avanzado → Continuar*. |
| `ping TU_DOMINIO` no devuelve tu IP | En No-IP la IP del hostname no es la elástica, o aún no se ha propagado (espera unos minutos). |
| certbot: `Could not find a VirtualHost ... ServerName` | Falta `ServerName TU_DOMINIO` en `000-default.conf` ([apartado 8](#8-preparar-apache-para-el-dominio)). |
| certbot: `Timeout during connect` o `Connection refused` | Let's Encrypt no llega al puerto **80**: ábrelo en el grupo de seguridad y comprueba que el dominio apunta a la IP correcta. |
| certbot: `too many certificates already issued` | Has pedido demasiados certificados para ese dominio esta semana. Espera o usa otro hostname de No-IP. |
| La IP de la instancia ha cambiado | No usaste IP elástica. Asígnala ([apartado 1.2](#12-asignar-una-ip-elástica)) y actualiza la IP en No-IP. |
| El dominio de No-IP ha dejado de funcionar | No confirmaste el hostname a los 30 días. Entra en No-IP y reactívalo. |

Logs útiles:

```bash
sudo tail -n 30 /var/log/apache2/error.log
sudo tail -n 50 /var/log/letsencrypt/letsencrypt.log
```

[⬆ Volver al índice](#índice)
