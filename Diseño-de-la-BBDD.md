# Diseño de la BBDD
_______________________________________________________________________________________________________________________

En el siguiente apartado, se van a describir los objetos que formarán parte de la base de datos.

### 1. Descripción de los objetos/entidades.
-------------------------------------------

* **Usuario**: Los usuarios serán todos y cada una de las personas que podrán disfrutar de una u otra forma de la aplicación. Habrá varios tipos de usuarios (roles) bien diferenciados, que serán **Usuarios profesores** y **Usuarios alumnos**. Los primeros tendrán todo tipo de privilegios sobre la aplicación, los segundos serán usuarios restringidos. De todos ellos será necesario almacenar datos como: nombre, apellidos, rol (alumno/profesor), curso (en el caso de los alumnos), usuario, contraseña, etc.

* **Categoría**: Las preguntas que se van a realizar en el juego, pertenecerán a una categoría determinada. En principio vamos a tener 6 categorías posibles, pero dejaremos la posibilidad de que este número varíe en el tiempo. De las categorías nos interesa saber: el nombre de la categoría y una breve descripción (esto es opcional).

* **Pregunta**: Almacenaremos cada una de las preguntas que tanto los alumnos como los profesores podrán insertar en el sistema. De dichas preguntas será necesario saber: el texto de la pregunta, el usuario que aportó la pregunta, saber si la pregunta está o no activa (si la pregunta no está activa, no se podrá mostrar en el juego), puntuación dada por el profesor a la pregunta.

* **Respuesta**: Las preguntas podrán tener cuatro posibles respuestas, de las cuales sólo una es la verdadera. De las respuestas necesitamos saber lo siguiente: el texto de la respuesta, si es verdadera o falsa.

* **Partida**: Vamos a dotar al sistema de la capacidad de recuperar una partida ya iniciada y que no ha dado tiempo de finalizar en el transcurso de una sesión docente. Necesitaremos guardar: fecha de inicio de partida, saber si está acabada o no, grupos que participan (2,3,4 ...), turno (grupo que tiene el turno en ese momento), si está acabada o no, etc.

* **CursoPartida**: Guardaremos las preguntas que se han ido realizando en las partidas. De esta manera, utilizaremos este histórico para que las preguntas no se repitan en una misma sesión de juego. En una primera iteración, podemos obviar esta comprobación con la idea de tener el juego operativo lo antes posible; en una primera iteración, se dejaría que la pregunta apareciera por pantalla y que el profesor la pase si ya ha salido con anterioridad. No obstante, es necesario ir guardando el histórico para que en la iteración posterior se perfeccione el sistema, y sea este el que discrimine la pregunta. Para el histórico necesitaremos saber: pregunta que se realizó, partida a la que pertenece, contestación del alumno, fecha, etc.

* **Titulación**: El sistema debería ser "ampliable" a más de una titulación, es decir, debe tener la capacidad para adaptarse no sólo al ámbito de una asignatura y de una determinada titulación, sino de varias asignaturas y pudiendo pertenecer ésta a otra titulación diferente a aquella para la que se originó el proyecto. Sólo necesitaremos almacenar el nombre de la titulación.

* **Asignatura**: Dado que tenemos varias titulaciones, es de esperar que podamos tener más de una asignatura, así que necesitaremos almacenarlas. Sólo necesitaremos el nombre de la asignatura.

* **Curso**: Necesitamos guardar en el sistema el Curso Académico de los alumnos que participan en el juego. El curso académico, además, estará relacionado con la titulación que cursa el alumno y con la asignatura en cuestión. Un alumno, podrá estar relacionado con más de un curso académico, imaginemos un alumno que esté cursando dos asignaturas de una misma titulación y que en ambas asignaturas se esté usando "VirUCA" como complemento docente. También hay que tener en cuenta que pueden existir alumnos repetidores, ya que, a priori, no es necesario que los alumnos sean eliminados del sistema cuando acaba un año académico.

* **AlumnosCursos**: Es necesario saber, que un alumno podrá aparecer en más de una asignatura y/o curso académico, y que en un mismo curso académico (obviamente) podrán coexistir varios alumnos. Subyace la necesidad de crear una tercera tabla en la BBDD que relacione los "Alumnos" y los "Cursos".

* **Acceso**: Se necesitará guardar los accesos que se hacen al sistema por parte de los usuarios, con la idea de tener un registro de seguridad de toda persona que accede al sistema. Por cada acceso será necesario almacenar: fecha, hora, usuario, IP desde la que se accede, etc.

______________________________________________________________________________________________________________________

# 2. Diagrama E/R provisional.
---------------------------

Hemos usado la herramienta "lucidchart" que proporciona GoogleDrive para poder realizar diferentes tipos de esquemas.

(En el esquema sólo aparecen las relaciones pero no las cardinalidades de las mismas).

[Link DIAGRAMA PROVISIONAL E/R](https://www.lucidchart.com/invitations/accept/1a1935ab-00ab-4dc1-beaf-5166c90e112a)

_____________________________________________________________________________________________________________________

# 3. Conexión con la BBDD.
-------------------------

Debemos configurar CODEIGNITER para que realice una conexión automática con la BBDD de la aplicación. Hay que editar el archivo de la BBDD /application/config/database.php de la siguiente manera:

`$db['default'] = array(
	'dsn'	=> '',
	'hostname' => 'localhost',
	'username' => 'root@localhost',
	'password' => '',
	'database' => 'viruca',
	'dbdriver' => 'mysqli',
	'dbprefix' => '',
	'pconnect' => FALSE,
	'db_debug' => (ENVIRONMENT !== 'production'),
	'cache_on' => FALSE,
	'cachedir' => '',
	'char_set' => 'utf8',
	'dbcollat' => 'utf8_general_ci',
	'swap_pre' => '',
	'encrypt' => FALSE,
	'compress' => FALSE,
	'stricton' => FALSE,
	'failover' => array(),
	'save_queries' => TRUE
);`

Después, debemos de decirle a CODEIGNITER que conecte a la base de datos de forma automática, para esto, vamos a editar el fichero de configuración autoload.php.