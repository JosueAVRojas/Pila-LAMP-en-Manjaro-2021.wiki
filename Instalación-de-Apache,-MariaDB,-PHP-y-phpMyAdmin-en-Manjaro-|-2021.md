**Hola en este pequeño tutorial te vengo a enseñar a instalar una pila LAMP en nuestro manjaro.**

LAMP es el acrónimo de _Linux, Apache, MariaDB y PHP._

Versiones que se instalarán:
   - Apache/2.4.46 
   - MariaDB 10.5.9
   - PHP 8.0.2  
   - phpMyAdmin 5.1.0


**1.- Actualizar el sistema**

> _sudo pacman -Syyu_

**2.- Instalación y configuración de Apache**

Comando para instalar apache:
> _sudo pacman -S apache_

Editamos el siguiente archivo: _/etc/httpd/conf/httpd.conf_
> _sudo nano /etc/httpd/conf/httpd.conf_

Buscamos y comentamos la siguiente línea si no está:
> _# LoadModule unique_id_module modules/mod_unique_id.so_

Habilitamos el servicio de Apache para que se inicie en el arranque:
> _sudo systemctl enable httpd_

Reiniciamos el servicio:
> _sudo systemctl restart httpd_

Podemos ver si Apache se está ejecutando correctamente: 
> _sudo systemctl status httpd_

Creamos una página web de prueba: 
> _sudo nano /srv/http/index.html_

Agrega la siguiente líneas:
`<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <meta http-equiv="X-UA-Compatible" content="ie=edge" />
  <title>Welcome</title>
 </head>
<body>
  <h2>Welcome to my Web Server test page</h2>
</body>
</html>`

Para probar si esta funcionando correctamente podemos escribir en el navegador:
> _http://localhost_

**3.- Instalación y configuración de MariaDB**

Comando para instalar MariaDB:
> _sudo pacman -S mysql_

Debemos inicializar el directorio de datos MariaDB antes de iniciar el servicio. Para hacerlo, ejecutamos:

> _sudo mysql_install_db --user=mysql --basedir=/usr --datadir=/var/lib/mysql_

Ahora habilitamos el servicio:
> _sudo systemctl enable mysqld_

Ahora inicializamos el servicio:
> _sudo systemctl start mysqld_

Podemos verificar que MariaDB se está ejecutando: 

> _sudo systemctl status mysqld_

Configurar la contraseña de usuario raíz de MySQL / MariaDB

> _sudo mysql_secure_installation_

**4.- Instalación y configuración de PHP**

Ejecutamos el siguiente comando para instalar PHP:

> _sudo pacman -S php php-apache_

Ahora vamos a editar el archivo: /etc/httpd/conf/httpd.conf .

> _sudo nano /etc/httpd/conf/httpd.conf_

Buscamos la siguiente línea y la comentamos: 

> _#LoadModule mpm_event_module modules/mod_mpm_event.so_

Descomentamos o agregamos esta linea: 

> _LoadModule mpm_prefork_module modules/mod_mpm_prefork.so_

Agregamos las siguientes líneas en la parte inferior: 

> _LoadModule php_module modules/libphp.so
AddHandler php-script php
Include conf/extra/php_module.conf_

Guardamos y cerramos el archivo.

Probamos que PHP este funcionando creando el siguiente archivo:

> _sudo nano /srv/http/test.php_

Reiniciamos el servicio de apache:

> _sudo systemctl restart httpd_

**5.- Instalación y configuración de phpMyAdmin**

Para instalar phpMyAdmin usamos el siguiente comando:

> _sudo pacman -S phpmyadmin_

Despues editamos el archivo: _php.ini_

> _sudo nano /etc/php/php.ini_

Nos aseguramos que las siguientes líneas no estén comentadas. 

> _extension=bz2
extension=mysqli_

Guardamos y cerramos el archivo.

Creamos un archivo de configuración para phpMyAdmin:

> _sudo nano /etc/httpd/conf/extra/phpmyadmin.conf_

Agregamos las siguientes líneas:

> _Alias /phpmyadmin "/usr/share/webapps/phpMyAdmin"
<Directory "/usr/share/webapps/phpMyAdmin">
DirectoryIndex index.php
AllowOverride All
Options FollowSymlinks
Require all granted
</Directory>_

Guardamos y cerramos el archivo.

Luego, abrimos el archivo de configuración de Apache:

> _sudo nano /etc/httpd/conf/httpd.conf_

Agregamos la siguiente línea:

> _Include conf/extra/phpmyadmin.conf_

Guardamos y cerramos el archivo.

Reiniciamos Apache nuevamente:

> _sudo systemctl restart httpd_

Probamos phpMyAdmin:

> _http://localhost/phpmyadmin._


### **Encuentra el video tutorial en nuestro canal:**

> _https://youtu.be/C-wIgVKmMBQ_