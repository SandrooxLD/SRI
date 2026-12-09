# Act #2_4 Directivas básicas 2
 
Busca información sobre las siguientes directivas y el valor que toman por defecto y el lugar donde se encuentra definida.


### <IfModule>

Es un bloque contenedor condicional. Ejecuta las directivas que contiene en su interior solo si el módulo especificado está cargado y disponible en el servidor. Si el módulo no está presente, las líneas de su interior se ignoran, lo que evita que Apache falle al arrancar.

Ejemplo:

<IfModule mod_rewrite.c>
	RewriteEngine On
	RewriteRule ^index\.html$ bienvenida.html [L]
</IfModule>


### LoadModule

Carga en memoria un módulo dinámico compartido (DSO) de Apache al iniciar el servidor. Permite añadir funcionalidades adicionales como reescritura de URLs, seguridad, compresión, etc.

Ejemplo:

LoadModule rewrite_module modules/mod_rewrite.so

### Include

Permite incluir otros ficheros de configuración dentro del archivo de configuración principal (httpd.conf o apache2.conf). Esto ayuda a mantener el código organizado y modular (por ejemplo, separando la configuración de los Virtual Hosts).

Ejemplo:

Include conf/extra/httpd-vhosts.conf

### <Directory>

Es un contenedor que agrupa directivas que se aplicarán únicamente a un directorio específico del sistema de archivos de la máquina, a sus subcarpetas y a los archivos que contengan.

Ejemplo:

<Directory "/var/www/html/privado">
	AuthType Basic
	AuthName "Acceso restringido"
	AuthUserFile /etc/apache2/.htpasswd
	Require valid-user
</Directory>

### <Files>

Contiene directivas que se aplican a ficheros específicos (coincidiendo con el nombre del archivo), independientemente de la carpeta en la que se encuentren dentro del sitio web.

Ejemplo:

<Files "config.json">
	Require all denied
</Files>

### <Location>

Es parecido a <Directory>, pero en vez de basarse en rutas del sistema de archivos del servidor, se basa en URLs. Es muy útil para aplicar configuraciones a páginas generadas dinámicamente.

Ejemplo:

<Location "/estado-servidor">
	SetHandler server-status
	Require ip 192.168.1.50
</Location>


### <VirtualHost>

Permite alojar múltiples sitios web diferentes (dominios) en un único servidor físico. Cada bloque <VirtualHost> define la configuración independiente para un dominio específico, como por ejemplo su propia IP, puerto, directorio raíz, etc.

Ejemplo:

<VirtualHost *:80>
	ServerName www.ejemplo1.com
	DocumentRoot /var/www/ejemplo1
	ErrorLog logs/ejemplo1-error.log
</VirtualHost>
