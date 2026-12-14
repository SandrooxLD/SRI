# Actividad 6 Virtual host

Se recomienda echar un vistazo a la documentación de Apache sobre hosting virtual

https://httpd.apache.org/docs/2.4/es/vhosts/

Ejercicios de virtual host

Lee la documentación de Apache sobre hosting virtual. 

Lee el artículo siguiente y lleva a cabo la práctica propuesta:

https://www.digitalocean.com/community/tutorials/como-configurar-virtual-host-de-apache-en-ubuntu-14-04-lts-es

Otros enlaces:

Integrar una máquina virtual en una red local

http://geekland.eu/integrar-maquina-virtual-en-una-red-local/

Documentacion sobre hosting virtual en Apache

https://httpd.apache.org/docs/2.0/es/vhosts/

Configuring virtual network interfaces in linux

http://linuxconfig.org/configuring-virtual-network-interfaces-in-linux

Adding a second ip address to an existing network adapter on windows

https://www.oclc.org/support/services/ezproxy/documentation/technote/2w.en.html

## Paso 1:

El primer paso que necesitamos es crear la estructura de directorios que mantendrán la información de nuestro sitio, lo hacemos 2 veces para tener 2 directorios con 1 public_html para cada directorio, este archivo contendrá toda la información del sitio. Para crear los directorios con el fichero tendremos que poner el siguiente comando en la terminal:

<img width="847" height="50" alt="image" src="https://github.com/user-attachments/assets/031b6b81-f981-4e26-b3fc-288f44847369" />


## Paso 2:

Ahora vamos a otorgar permisos, ya tenemos creados los directorios, pero el usuario root es el propietario de ellos. Si queremos que nuestro usuario regular pueda modificar los archivos en nuestro directorio web, necesitamos cambiar el propietario haciendo lo siguiente:

<img width="880" height="79" alt="image" src="https://github.com/user-attachments/assets/5bcca039-e1d3-4a94-8896-8931b4a0631c" />

Y debemos modificar los permisos un poco para asegurarnos que el permiso de lectura pueda ser aplicado a archivos y directorios para que las páginas puedan ser desplegadas correctamente:

<img width="725" height="25" alt="image" src="https://github.com/user-attachments/assets/0992dd11-dac7-4216-a78b-e82109387222" />

## Paso 3:

Ahora vamos a crear una Página de Prueba para cada Virtual Host

Actualmente tenemos la estructura en su lugar. Vamos a crear contenido para mostrar, usamos un nano para hacerlo:

<img width="870" height="31" alt="image" src="https://github.com/user-attachments/assets/c7543534-e124-4053-a9da-c678e7be96c4" />


Ponemos el siguiente contenido:

<img width="656" height="279" alt="image" src="https://github.com/user-attachments/assets/a2601d4f-84de-4988-8fec-739899f2ba9d" />

Y vamos a usar esto como base para el otro archivo usando cp para copiarlo:

<img width="883" height="70" alt="image" src="https://github.com/user-attachments/assets/3396834b-7a63-4a96-9902-76d9bcee3812" />

Ahora cambiamos el contenido y lo vemos:

<img width="863" height="206" alt="image" src="https://github.com/user-attachments/assets/2e288d6a-04f1-433d-9b09-926a45b60365" />


## Paso 4:

Para crear nuevos archivos virtual host vamos empezando por copiar el archivo para el primer dominio:

<img width="881" height="42" alt="image" src="https://github.com/user-attachments/assets/8804d37c-d931-4352-a9fd-168e6b49f926" />

A continuación vamos a abrirlo:

<img width="872" height="40" alt="image" src="https://github.com/user-attachments/assets/2f5a4fed-661b-4a89-88c0-0e38d6a68778" />

