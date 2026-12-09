# Actividad 5

Reescritura
Lee la documentación sobre  mapeo de contenidos en Apache:
http://httpd.apache.org/docs/current/urlmapping.html
http://httpd.apache.org/docs/current/mod/mod_rewrite.html

Algunos ejemplos de redirecciones útiles
https://www.elarraydejota.com/ejemplos-de-redirecciones-utiles-y-comunes-con-mod_rewrite-para-apache/

## Lleva a cabo los ejercicios propuestos en el siguiente enlace
http://www.josedomingo.org/pledin/2011/10/ejemplos-del-modulo-rewrite-en-apache-2-2/

### Ejemplo 1: Reescribir URL

Primeramente para hacer esto debemos habilitar el módulo Rewrite deberemos poner el siguiente comando:

```
sudo a2enmod rewrite
```

<img width="721" height="78" alt="image" src="https://github.com/user-attachments/assets/91b59133-f97c-4e40-8205-7970d924de4c" />

Hacemos un systemctl restart apache 2 y a continuación entraremos en el fichero de configuración 

<img width="753" height="53" alt="image" src="https://github.com/user-attachments/assets/ab1f2a03-6998-4f94-812a-0d0c6e42a197" />

Y escribiremos las siguientes lineas:

<Directory /var/www/html>
  Options FollowSymLinks
  RewriteEngine ON
  RewriteRule ^operacion.html$ operacion.php
</Directory>

<img width="436" height="115" alt="image" src="https://github.com/user-attachments/assets/018389f4-2037-42b0-95cf-abebfa0b444a" />

Ahora nos vamos al navegador y ponemos: http://localhost/operacion.html?op=suma&op1=6&op2=8

<img width="738" height="141" alt="image" src="https://github.com/user-attachments/assets/4b506a42-12e5-4dca-a187-5626b48694ce" />

Y veremos que si nos envía correctamente

### Ejemplo 2: Cambiar la extensión de los ficheros

Para poder hacer esto tenemos que entrar en el fichero de configuración y escribir las siguientes lineas:

<Directory /var/www/html>
  Options FollowSymLinks
  RewriteEngine ON
  RewriteRule ^(.+)\.do$ /$1.html [nc]
</Directory>

Pero esto puede ser penalizado por los motores de búsqueda ya que podemos acceder a la misma página con dos URL distintas, así que para solucionar esto podemos hacer una redirección, añadimos lo siguiente:

<Directory /var/www/html>
  Options FollowSymLinks
  RewriteEngine ON
  RewriteRule ^(.+)\.do$ /$1.html [r, nc]
</Directory>

<img width="402" height="119" alt="image" src="https://github.com/user-attachments/assets/17d4a681-d237-469b-807d-c4fd8bd85f17" />

Luego de editar esto reiniciamos el servicio de apache para aplicar los cambios y ya estaría, ahora si escribimos en el navegador http://localhost/operacion.do nos redirigirá a http://localhost/operacion.html, pero si como en mi caso hemos quitado la regla anterior para poner esta, operacion.htnl no existe

### Ejemplo 3: Crear URL amigables

Para crear URL amigables tenemos que añadir las siguientes líneas en el fichero de configuración y escribir las siguientes líneas:

<Directory /var/www/html>
  Options FollowSymLinks
  RewriteEngine On
  RewriteBase /
  RewriteRule ^([a-z]+)/([0-9]+)/([0-9]+)$ /operacion.php?op=$1&op1=$2&op2=$3
</Directory>

<img width="724" height="129" alt="image" src="https://github.com/user-attachments/assets/4d53d7cd-718a-495f-94a5-64b86f885d4b" />

Ahora para probarlo reiniciamos apache y ponemos http://localhost/resta/15/10

<img width="784" height="184" alt="image" src="https://github.com/user-attachments/assets/7d79c063-a4ec-4aaa-969b-e17b117c5e5e" />


### Ejemplo 4: Acortar URL

Aclaro que no tengo acceso al archivo de buscar, así que documento como se haría

Para acortar la URL deberemos volver a editar el archivo de configuración de apache y añadir una última línea:

<img width="774" height="155" alt="image" src="https://github.com/user-attachments/assets/7d1f75ce-ffc6-432d-83b1-c9987f85b46a" />

Ahora añadimos el google.com para que encuentre ya que no tenemos el archivo de buscar:

<img width="781" height="176" alt="image" src="https://github.com/user-attachments/assets/cb160e0b-29cf-46d2-b15f-2e5ae291fc1d" />

Luego si buscamos la URL con id:

<img width="603" height="172" alt="image" src="https://github.com/user-attachments/assets/e565164d-ffc1-4608-9aa1-27e195363918" />

Lo que debería de aparecer:

<img width="847" height="194" alt="image" src="https://github.com/user-attachments/assets/a969890c-3f55-46d4-be3f-156ef95a5746" />


### Ejemplo 5: Uso del RewriteCond

La directiva RewriteCond nos permite especificar una condición que si se cumple se ejecuta la directiva RewriteRule posterior. Se pueden poner varias condiciones con RewriteCond, en este caso cuando se cumplen todas se ejecuta la directiva RewriteRule posterior.

Como vemos en la documentación podemos preguntar por varios parámetros , entre los que destacamos los siguientes:

%{HTTP_USER_AGENT}: Información del cliente que accede. Ejemplo:

```
RewriteCond %{HTTP\_USER\_AGENT} ^Mozilla
RewriteRule ^/$ /index.max.html [L]
RewriteCond %{HTTP\_USER\_AGENT} ^Lynx
RewriteRule ^/$ /index.min.html [L]
RewriteRule ^/$ /index.html [L]
```

%{QUERY_STRING}: Guarda la cadena de parámetros de una URL dinámica. Por ejemplo:

```
RewriteCond %{QUERY_STRING} lang=(.*)
RewriteRule ^index\.php$ /%1/$1
```

%{REMOTE_ADDR}: Dirección de destino. Por ejemplo puedo denegar el acceso a una dirección:

```
RewriteCond %{REMOTE_ADDR} 145.164.1.8
RewriteRule ^(.*)$ / [R,NC,L]
```

%{HTTP_REFERER}: Guarda la URL que accede a nuestra página y %{REQUEST_URI} guarda la URI, URL sin nombre de dominio. Podemos evitar el Hot_Linking, o uso de recursos de tu servidor desde otra web.

```
RewriteCond %{HTTP_REFERER} !^$
RewriteCond %{HTTP_REFERER} !^http://(www\.)?dominio\.com/ [NC]
RewriteCond %{REQUEST_URI} !hotlink\.(gif|png) [NC]
RewriteRule .*\.(gif|jpg|png)$ http://www.dominio.com/image/hotlink.png [NC]
```

Nota: Si no utilizas ficheros .htaccess, incluye las directivas de reescritura dentro de la directiva “directory” correspondiente, tal como se muestra a continuación:
<Directory /var/www/html>
    	Options FollowSymLinks
    	RewriteEngine On
    	RewriteBase /
    	RewriteRule ^([a-z]+)/([0-9]+)/([0-9]+)$ operacion.php?op=$1&op1=$2&op>
</Directory>

El fichero: operacion.php

<?php
if (isset($_GET['op']) && isset($_GET['op1']) && isset($_GET['op2'])) {
   $op = $_GET["op"];
   $op1 = $_GET["op1"];
   $op2 = $_GET["op2"];
   $r = 0;
 
   if ($op == "suma")
   $r = $op1 + $op2;
   else if ($op == "resta")
   $r = $op1 - $op2;
   else if ($op == "multiplica")
   $r = $op1 * $op2;
   else if ($op == "divide")
   $r = $op1 / $op2;
 
   echo "op = " . $op . "<br>";
   echo "op1 = " . $op1 . " ";
   echo "op2 = " . $op2 . " ";
   echo "Resultado  = " . $r;
}
?>

