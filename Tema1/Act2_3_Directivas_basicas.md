# Act #2_3 Directivas básicas

Busca información sobre las siguientes directivas y el valor que toman por defecto y el lugar donde se encuentra definida.


### Act 1: Directivas de identificación


• ServerName: 
    ◦ Descripción: ServerName establece el nombre de dominio y el puerto que utiliza el servidor para identificarse ante los clientes.
    ◦ Valor por defecto: No viene definido por defecto, pero en las plantillas suele aparecer comentado como “[www.example.com:80]” o “(https://www.example.com:80))”.
    ◦ Lugar de definición: Archivo de configuración principal (httpd.conf / apache2.conf) o dentro de bloques <VirtualHost>.
    
• ServerAdmin: 
    ◦ Descripción: ServerAdmin especifica la dirección de correo electrónico del administrador del servidor que se muestra en las páginas de error generadas por Apache.
    ◦ Valor por defecto: No definido (en los archivos de ejemplo suele figurar como you@example.com).
    ◦ Lugar de definición: Archivo de configuración principal o bloques <VirtualHost>.
    
• ServerTokens: 
    ◦ Descripción: La directiva de ServerTokens controla qué información se incluye en la cabecera HTTP de respuesta Server enviada al cliente, como por ejemplo, si muestra el sistema operativo o las versiones exactas.
    ◦ Valor por defecto: Full.
    ◦ Lugar de definición: Archivo de configuración principal (httpd.conf) o archivos específicos de seguridad (como security.conf en Debian/Ubuntu).


### Act 2: Directivas de localización de ficheros

• DocumentRoot: 
    ◦ Descripción: La directiva DocumentRoot define el directorio raíz en el sistema de ficheros desde el cual Apache sirve las páginas web públicas.
    ◦ Valor por defecto: /usr/local/apache2/htdocs o /var/www/html en algunas distribuciones como Ubuntu
    ◦ Lugar de definición: Archivo de configuración principal o dentro de secciones <VirtualHost>.
    
• ErrorLog: 
    ◦ Descripción: La directiva ErrorLog especifica la ruta del archivo donde se registran todos los errores que encuentra el servidor.
    ◦ Valor por defecto: logs/error_log o /var/log/apache2/error.log en Ubuntu/Debian
    ◦ Lugar de definición: Archivo de configuración principal o bloques de Virtual Hosts.
    
• CustomLog: 
    ◦ Descripción: CustomLog define el archivo donde se guardarán los registros de acceso de los clientes y el formato que se empleará.
    ◦ Valor por defecto: logs/access_log common
    ◦ Lugar de definición: Archivo de configuración principal o dentro de bloques <VirtualHost>.
    
• ServerRoot: 
    ◦ Descripción: ServerRoot indica el directorio principal del árbol de instalación del servidor, que es donde residen los subdirectorios de configuración, registros, módulos, etc..
    ◦ Valor por defecto: /usr/local/apache2 o /etc/apache2 en Debian/Ubuntu
    ◦ Lugar de definición: Se establece al inicio del archivo de configuración principal, suele ser httpd.conf / apache2.conf

### Act 3: Directivas de control de la conexión

• Timeout: 
    ◦ Descripción: La directiva Timeout controla el tiempo máximo (en segundos) que el servidor espera a que se completen determinadas operaciones de lectura/escritura antes de abortar la conexión.
    ◦ Valor por defecto: 60 segundos.
    ◦ Lugar de definición: Archivo de configuración principal, httpd.conf / apache2.conf.
    
• KeepAlive: 
    ◦ Descripción: La directiva KeepAlive Habilita o desgrana las conexiones persistentes, por lo que permite realizar múltiples peticiones HTTP a través de la misma conexión TCP.
    ◦ Valor por defecto: On (Activado).
    ◦ Lugar de definición: Archivo de configuración principal, httpd.conf / apache2.conf.
    
• MaxKeepAliveRequests: 
    ◦ Descripción: La directiva MaxKeepAliveRequests controla el número máximo de peticiones permitidas por cada conexión persistente antes de cerrarla. Un valor de 0 significa ilimitado.
    ◦ Valor por defecto: 100.
    ◦ Lugar de definición: Archivo de configuración principal, httpd.conf / apache2.conf.
    
• KeepAliveTimeout: 
    ◦ Descripción: La directiva KeepAliveTimeout controla el tiempo (en segundos) que el servidor espera para recibir una nueva petición en una conexión persistente antes de cerrarla.
    ◦ Valor por defecto: 5 segundos.
    ◦ Lugar de definición: Archivo de configuración principal, httpd.conf / apache2.conf.

### Act 4: Otras


• LogLevel: 
    ◦ Descripción: La directiva LogLevel controla la verbosidad de los mensajes registrados en el archivo ErrorLog (algunos niveles habituales son: debug, info, notice, warn, error, crit, alert, emerg).
    ◦ Valor por defecto: warn (o notice en versiones recientes de Apache).
    ◦ Lugar de definición: Archivo de configuración principal (httpd.conf / apache2.conf) o de forma específica en un VirtualHost.
    
• LogFormat: 
    ◦ Descripción: La directiva LogFormat define un formato de registro personalizado asignándole un apodo (alias) para que luego pueda ser utilizado por la directiva CustomLog.
    ◦ Valor por defecto: Apache incluye formatos predefinidos como common (Common Log Format) y combined. El formato estándar por defecto para el apodo common es:
"%h %l %u %t \"%r\" %>s %b"
    ◦ Lugar de definición: Archivo de configuración principal (httpd.conf) o en archivos de configuración globales de logs (como httpd-vhosts.conf).
