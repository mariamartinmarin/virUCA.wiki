# 1. Configuración de CodeIgniter
_____________________________________________________________________________________________________________

1.1 Requisitos Previos.
----------------------
Instalar un servidor que soporte PHP. He decidido instalar localmente en el equipo el servidor  XAMPP y copiar posteriormente los archivos de CodeIgniter al directorio de publicación del servidor, dentro de la carpeta 'viruca'.

1.2 Instalación.
---------------
Descargaremos la última versión. En este caso, el proyecto se realizará con la versión 3.1.3 (http://www.codeigniter.com).
Ubicaremos el contenido del .zip que contiene la versión 3.1.3 de CI en la carpeta 'viruca' dentro del directorio de publicación de publicación del servidor.

Posteriormente cambiaremos el valor de una variable en el fichero application/config/config.php y que detallamos a continuación:

`$config['base_url'] = 'http://localhost/viruca';`

1.3 Configuración de la Base de Datos.
-------------------------------------
Tenemos que indicarle a CI los datos de la base de datos que vamos a utilizar. Para ello, vamos a editar el fichero application/config/database.php, indicando los parámetros de conexión al servidor, nombre de la BBDD, usuario, contraseña, etc.
