# Práctica Servidores Web — 1.º Trimestre

Documentación paso a paso del despliegue de la infraestructura web interna para el **IES La Marisma** sobre una máquina virtual **Debian 13 (Trixie)** en Proxmox VE.

## Entorno de despliegue

| Parámetro | Valor |
| :--- | :--- |
| **Sistema operativo** | Debian GNU/Linux 13 (Trixie) |
| **IP del servidor** | `10.4.1.120` |
| **Servidor principal (puerto 80)** | Apache2 + PHP 8.4 + MariaDB 11.8.9 + `mod_wsgi` + AWStats |
| **Servidor secundario (puerto 8080)** | Nginx 1.26.3 + PHP-FPM 8.4 + phpMyAdmin 5.2.2 |
| **Dominios locales** | `centro.intranet`, `departamentos.centro.intranet`, `servidor2.centro.intranet` |

---

## 1. Configuración de dominios locales (`/etc/hosts`)

Para resolver los dominios internos sin servidor DNS, se añaden los tres registros apuntando a la IP del servidor (`10.4.1.120`) en el archivo `/etc/hosts` (tanto en el servidor como en el equipo cliente desde el que se accede con el navegador):

```bash
sudo nano /etc/hosts
```

```text
10.4.1.120   centro.intranet departamentos.centro.intranet servidor2.centro.intranet
```

![Configuración de /etc/hosts](img/01_hosts.png)

---

## 2. Instalación de Apache, MariaDB y módulos de PHP/MySQL

Se instalan el servidor web Apache, el gestor de bases de datos MariaDB y los módulos de PHP necesarios para ejecutar WordPress y conectar con MySQL/MariaDB:

```bash
sudo apt update
sudo apt install -y apache2 mariadb-server php libapache2-mod-php php-mysql php-curl php-gd php-mbstring php-xml php-zip wget
```

Se habilita el módulo `rewrite` y se reinicia el servicio:

```bash
sudo a2enmod rewrite
sudo systemctl restart apache2
```

Verificación del estado de los servicios y módulos cargados:

```bash
systemctl status apache2 mariadb --no-pager | grep -E "\.service|Active:"
sudo apache2ctl -M | grep -E "php|rewrite"
php -m | grep -i mysql
```

![Servicios Apache y MariaDB activos y módulos cargados](img/02_apache_php_mysql.png)

---

## 3. Instalación y configuración de WordPress (`centro.intranet`)

### 3.1. Creación de la base de datos y usuarios en MariaDB

Se accede a MariaDB con `sudo mysql` y se crean la base de datos `wordpress`, su usuario `wpuser` y un usuario `admin` para la administración posterior desde phpMyAdmin:

```sql
CREATE DATABASE wordpress;
CREATE USER 'wpuser'@'localhost' IDENTIFIED BY 'PasswordWP123!';
GRANT ALL PRIVILEGES ON wordpress.* TO 'wpuser'@'localhost';

CREATE USER 'admin'@'localhost' IDENTIFIED BY 'AdminPass123!';
GRANT ALL PRIVILEGES ON *.* TO 'admin'@'localhost' WITH GRANT OPTION;

FLUSH PRIVILEGES;
EXIT;
```

![Creación de base de datos y usuarios en MariaDB](img/03_mariadb_wordpress.png)

### 3.2. Descarga y despliegue de WordPress

Se descarga la última versión de WordPress en español, se mueve a `/var/www/centro.intranet` y se asigna la propiedad al usuario `www-data`:

```bash
cd /tmp
wget [https://es.wordpress.org/latest-es_ES.tar.gz](https://es.wordpress.org/latest-es_ES.tar.gz)
tar -xzf latest-es_ES.tar.gz
sudo mv wordpress /var/www/centro.intranet
sudo chown -R www-data:www-data /var/www/centro.intranet
```

![Descarga de WordPress](img/04_descarga_wordpress.png)

### 3.3. Configuración del VirtualHost en Apache

Se crea el archivo `/etc/apache2/sites-available/centro.intranet.conf` definiendo logs independientes (`centro_access.log` en formato `combined` para su posterior análisis con AWStats):

```apache
<VirtualHost *:80>
    ServerName centro.intranet
    DocumentRoot /var/www/centro.intranet

    <Directory /var/www/centro.intranet>
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/centro_error.log
    CustomLog ${APACHE_LOG_DIR}/centro_access.log combined
</VirtualHost>
```

![VirtualHost centro.intranet.conf](img/05_vhost_centro.png)

Se activa el sitio, se deshabilita el sitio por defecto y se recarga Apache:

```bash
sudo a2ensite centro.intranet.conf
sudo a2dissite 000-default.conf
sudo systemctl reload apache2
```

### 3.4. Comprobación en navegador

Tras completar el asistente web de instalación en `http://centro.intranet`, el portal WordPress queda operativo:

![WordPress funcionando en centro.intranet](img/06_wordpress_web.png)

---

## 4. Aplicación Python con `mod_wsgi` y autenticación (`departamentos.centro.intranet`)

### 4.1. Instalación de `mod_wsgi` y creación de la aplicación

Se instalan el módulo WSGI para Python 3 y `apache2-utils` (para gestionar credenciales HTTP):

```bash
sudo apt install -y libapache2-mod-wsgi-py3 apache2-utils
sudo a2enmod wsgi
```

Se crea el directorio `/var/www/departamentos` y el script `/var/www/departamentos/app.wsgi`:

```python
def application(environ, start_response):
    status = '200 OK'
    html = b"""<!DOCTYPE html>
    <html lang="es">
    <head><meta charset="utf-8"><title>Departamentos</title></head>
    <body>
        <h1>Portal de Departamentos</h1>
        <p>Aplicacion Python ejecutandose correctamente mediante mod_wsgi en Apache.</p>
    </body>
    </html>"""
    headers = [('Content-Type', 'text/html; charset=utf-8'),
               ('Content-Length', str(len(html)))]
    start_response(status, headers)
    return [html]
```

![Código de la aplicación Python WSGI](img/07_app_wsgi.png)

### 4.2. Creación de credenciales de autenticación

Se genera el archivo `/etc/apache2/.htpasswd` con el usuario `profesor`:

```bash
sudo htpasswd -c /etc/apache2/.htpasswd profesor
```

![Creación de usuario en .htpasswd](img/08_htpasswd_profesor.png)

### 4.3. VirtualHost con `WSGIScriptAlias` y autenticación básica

Se configura `/etc/apache2/sites-available/departamentos.centro.intranet.conf`:

```apache
<VirtualHost *:80>
    ServerName departamentos.centro.intranet
    WSGIScriptAlias / /var/www/departamentos/app.wsgi

    <Directory /var/www/departamentos>
        AuthType Basic
        AuthName "Acceso restringido - Departamentos"
        AuthUserFile /etc/apache2/.htpasswd
        Require valid-user
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/departamentos_error.log
    CustomLog ${APACHE_LOG_DIR}/departamentos_access.log combined
</VirtualHost>
```

![VirtualHost departamentos.centro.intranet.conf](img/09_vhost_departamentos.png)

Se habilita el VirtualHost y se reinicia Apache:

```bash
sudo a2ensite departamentos.centro.intranet.conf
sudo systemctl restart apache2
```

### 4.4. Comprobación en navegador

Al entrar en `http://departamentos.centro.intranet`, Apache exige iniciar sesión mediante autenticación básica HTTP:

![Ventana de autenticación en departamentos.centro.intranet](img/10_python_login.png)

Una vez introducidas las credenciales correctas del usuario `profesor`, se muestra la respuesta generada por la aplicación Python:

![Aplicación Python funcionando tras autenticarse](img/11_python_ok.png)

---

## 5. Instalación y configuración de AWStats

Se instala AWStats y se habilita el módulo `cgi` de Apache:

```bash
sudo apt install -y awstats
sudo a2enmod cgi
```

Se copia la plantilla de configuración para el dominio `centro.intranet` y se ajustan los parámetros de log y dominio:

```bash
sudo cp /etc/awstats/awstats.conf /etc/awstats/awstats.centro.intranet.conf
```

Parámetros modificados en `/etc/awstats/awstats.centro.intranet.conf`:

```ini
LogFile="/var/log/apache2/centro_access.log"
LogFormat=1
SiteDomain="centro.intranet"
HostAliases="localhost 127.0.0.1 centro.intranet"
```

![Verificación de parámetros en awstats.centro.intranet.conf](img/12_awstats_config.png)

Se crea el archivo `/etc/apache2/conf-available/awstats.conf` para exponer el panel de estadísticas mediante CGI:

```apache
Alias /awstatsclasses "/usr/share/awstats/lib/"
Alias /awstats-icon/ "/usr/share/awstats/icon/"
Alias /awstatscss "/usr/share/doc/awstats/examples/css"
ScriptAlias /awstats/ /usr/lib/cgi-bin/

<Directory "/usr/lib/cgi-bin/">
    Options +ExecCGI -MultiViews +SymLinksIfOwnerMatch
    Require all granted
</Directory>
```

![Configuración de AWStats en Apache](img/13_awstats_apache.png)

Se habilita la configuración, se reinicia Apache y se generan las estadísticas a partir del log de acceso:

```bash
sudo a2enconf awstats
sudo systemctl restart apache2
sudo /usr/lib/cgi-bin/awstats.pl -config=centro.intranet -update
```

Acceso al panel de estadísticas desde `http://centro.intranet/awstats/awstats.pl?config=centro.intranet`:

![Panel de estadísticas de AWStats](img/14_awstats_web.png)

---

## 6. Segundo servidor web: Nginx en puerto 8080 + PHP-FPM + phpMyAdmin (`servidor2.centro.intranet`)

### 6.1. Instalación y preparación de directorios

Se instalan Nginx, PHP-FPM y phpMyAdmin (sin vincular phpMyAdmin automáticamente a Apache durante el asistente) y se elimina el sitio por defecto de Nginx para evitar conflictos con el puerto 80:

```bash
sudo apt install -y nginx php-fpm phpmyadmin
sudo rm -f /etc/nginx/sites-enabled/default
```

Se crea el directorio raíz `/var/www/servidor2`, una página de prueba `index.php` y el enlace simbólico a `/usr/share/phpmyadmin`:

```bash
sudo mkdir -p /var/www/servidor2
echo "<?php phpinfo(); ?>" | sudo tee /var/www/servidor2/index.php
sudo ln -s /usr/share/phpmyadmin /var/www/servidor2/phpmyadmin
```

![Creación de directorio raíz y enlace simbólico de phpMyAdmin](img/15_nginx_directorio.png)

### 6.2. Configuración del bloque de servidor en Nginx

Se crea `/etc/nginx/sites-available/servidor2.centro.intranet` escuchando en el puerto `8080` y procesando PHP mediante el socket de PHP 8.4 FPM:

```nginx
server {
    listen 8080;
    server_name servidor2.centro.intranet;

    root /var/www/servidor2;
    index index.php index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/run/php/php8.4-fpm.sock;
    }

    location ~ /\.ht {
        deny all;
    }
}
```

![Bloque de servidor Nginx en puerto 8080](img/16_nginx_vhost.png)

Se activa el sitio, se valida la sintaxis y se reinicia Nginx:

```bash
sudo ln -s /etc/nginx/sites-available/servidor2.centro.intranet /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

![Validación de sintaxis y reinicio de Nginx](img/17_nginx_test.png)

### 6.3. Comprobación de PHP y phpMyAdmin en el puerto 8080

Acceso a `http://servidor2.centro.intranet:8080` confirmando la ejecución de PHP 8.4.28 a través de FPM/FastCGI:

![phpinfo en Nginx puerto 8080](img/18_nginx_phpinfo.png)

Acceso a `http://servidor2.centro.intranet:8080/phpmyadmin` autenticándose con el usuario `admin` y verificando la visibilidad de la base de datos `wordpress` sobre Nginx 1.26.3 y MariaDB 11.8.9:

![phpMyAdmin funcionando bajo Nginx](img/19_nginx_phpmyadmin.jpg)
