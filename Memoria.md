#  TMI - GRUPO 03
## Memoria

## Título: CineBot

### Autores:

* Andrés Aguirre Juárez
* Pablo Blanco Peris
* María Castañeda López
* Maurizio Vittorini 

### Introducción
					
CineBot es un bot para la aplicación de Telegram que permite a los usuarios estar al día de las carteleras de los principales cines de Madrid.
Además, permite consultar la información de las películas que se encuentran en cartelera o revisar los pases que hay para ese día.
Puedes conocer cuales son los cines más cercanos con solo enviar tu ubicación.
Incluso buscar en qué cines se encuentra un película que está en cartelera.

### Indicaciones para la instalación

Para poder instalar y ejecutar el código del proyecto, es necesario en primer lugar contar con un sistema operativo capaz de ejecutar ficheros en lenguaje Python 3.
Además se necesitan ciertas librerías procedentes de terceros.
La instalación para sistemas operativos linux/mac de estas librerías se realiza a través de los siguientes comandos:

* 	pip install telepot
* 	pip install mysqldb
*	pip install mysqlserver
* 	pip install mysqlclient
* 	pip install pymysql
* 	pip install requests
* 	pip install re
* 	pip install imdb
* 	pip install googletrans
* 	pip install scrapy
*	pip install urllib
*	pip install bs4

Para ejecutar correctamente el código del proyecto es necesario lanzar mysql a través del terminal y tener la base de datos "cinebot" (incluida en la entrega como cinebot.sql) importada correctamente.

Para poder importar la base de datos en un sistema operativo Linux/Mac es necesario contar con mysqldb, mysqlserver y mysqlclient.

Los pasos a seguir son:
   1. En un terminal ejecutar el comando: mysql.server start
   2. En otro terminal ejecutar los comandos:
         * sudo mysql -u root -p (-u root es el usuario y -p vacío es la contraseña vacía).
           Al ejecutar el comando el sistema pide "Enter password:", pulsamos intro para introducir contraseña 
           vacía.
         * Para ver las bases de datos que hay ejecutamos el comando: show databases;
         * Para crear la base de datos "cinebot" ejecutamos el comando: create database cinebot;

   3. Para importar la base de datos incluida en la entrega: escribimos en un terminal independiente al de los
      pasos anteriores: mysql -u root cinebot <  cinebot.sql.

   4. Una vez importada la base de datos correctamente, podemos ver en el terminal del paso 2 las tablas creadas
      en la base de datos cinebot con los comandos:
         * use cinebot;
         * show tables;

   5. A partir de este momento en el terminal de los pasos 2 y 4 es posible realizar las distintas consultas que 
      se quiera.

Para ejecutar el proyecto bastaría con tener todos los archivos en una misma carpeta (la carpeta "Codigo"8 del repositorio) y la base de datos en mysql funcionando correctamente. Una vez se cumplan los requisitos previos bastaría con ejecutar el archivo cinebot.py.
Es posible ejecutar el proyecto desde un IDE que sea capaz de ejecutar archivos en Python, algún ejemplo puede ser Spyder de Anaconda o PyCharm Community Edition. Lo único que debería hacerse es lanzar el fichero cinebot.py.
También es posible ejecutar el proyecto desde un terminal de Linux/Mac ejecutando el comando: python cinebot.py.

Para parar el proyecto bastaría con pararlo desde el IDE en caso de que se haya ejecutado desde un IDE, o con Ctrl + C si se ha ejecutado desde un terminal.

Una vez está siendo ejecutado el proyecto para probarlo se debe buscar en la plataforma Telegram el bot @Cicinebot

En caso de prueba es posible concretar un día con los integrantes del grupo para que una persona lo deje en su ordenador ejecutándose y poder probarlo correctamente.

### Objetivos Iniciales

El principal objetivo fue crear un bot capaz de facilitar una tarea al usuario. En este caso, la tarea que se pretende facilitar al usuario es la de buscar las películas que se proyectan en el cine. 

Más concretamente,  algunas tareas que quisimos cubrir con la implementación del bot fueron:

* Buscar las películas proyectadas en cada cine.
* Buscar cines cercanos a la posición del usuario.
* Buscar información relativa a cada película que se proyecta como por ejemplo: el reparto, el cartel de la película, el director, las valoraciones o la sinopsis.
* Enviar el tráiler de las películas proyectadas en el cine. 
* Buscar información sobre los actores, es decir, poder ver las películas en las que ha trabajado ese actor.
* Enviar notificaciones.
* Posibilidad de ver los pases en los que se proyecta una película en ese día.

Al desarrollar un bot sobre Telegram, se facilita la interacción del usuario con el bot, ya que la propia plataforma de Telegram sugiere al usuario los comandos que puede realizar. Además de los comandos, desde el propio bot se pueden ofrecer botones al usuario que al pulsarlos, devuelvan información al propio bot, sin necesidad de escribir ningún mensaje. 

El prototipo inicial antes de comenzar con la implementación se puede resumir en las siguientes pantallas.

![](https://github.com/PabloBlanco10/TMI_Grupo03/blob/master/Documentacion/Imagenes/Imagen1.png)
![](https://github.com/PabloBlanco10/TMI_Grupo03/blob/master/Documentacion/Imagenes/Imagen2.png)
![](https://github.com/PabloBlanco10/TMI_Grupo03/blob/master/Documentacion/Imagenes/Imagen3.png)
![](https://github.com/PabloBlanco10/TMI_Grupo03/blob/master/Documentacion/Imagenes/Imagen4.png)
![](https://github.com/PabloBlanco10/TMI_Grupo03/blob/master/Documentacion/Imagenes/Imagen5.png)
![](https://github.com/PabloBlanco10/TMI_Grupo03/blob/master/Documentacion/Imagenes/Imagen6.png)

### ¿Qué hemos hecho?

Hemos realizado un bot capaz de interactuar con múltiples usuarios que les ofrece diferentes servicios:

* Búsqueda de cines cercanos. 
* Búsqueda de películas.
* Información de cada película. 
* Horas de los pases de cada película en cada cine para ese día. 
* Notificaciones de películas nuevas. 
* Carteleras de los cines actualizados.

### Implementación

Para realizar el proyecto, se decidió hacer uso de la aplicación de mensajería Telegram. Telegram dispone de un servicio para desarrollar bots fácilmente, y además provee a los desarrolladores de una serie de librerías que facilitan su desarrollo. 

Por nuestra parte, hicimos uso de la API de Telepot. Con esta API se facilita al desarrollador la interacción con los usuarios, así como diferenciar la interacción con cada uno de ellos. Para diferenciar las conversaciones de cada usuario con el bot, la API de Telepot permite separar los mensajes de cada conversación creando un hilo para cada usuario. 

La información sobre los cines, las películas proyectadas en cada cine, y los pases de cada película en cada cine la obtuvimos mediante web scraping. La librería Beautiful Soap, disponible también para Python, permite analizar el código html de un sitio web. En nuestro caso, obtuvimos toda la información de los cines situados en Madrid analizando la página web de ecartelera. Por razones de usabilidad, más tarde, redujimos el número de cines sobre los que el bot muestra información. 

La información relativa a cada película, la obtenemos mediante una consulta con la API de IMDB. Con esta consulta, obtenemos información como la sinopsis de la película, los actores que aparecen en ella, el director, la valoración que hacen los usuarios de IMDB o el cartel de la película. 

Para la localización de los cines, obtuvimos las coordenadas geográficas de los cines y las almacenamos en la base de datos. Después, a partir de la ubicación que envía el usuario cuando quiere encontrar un cine, se calcula la distancia del usuario con cada cine y se envían los tres cines mas cercanos.

El envío de notificaciones a los usuarios se realiza a través de un hilo que verifica las actualizaciones que ocurren dentro de la base de datos. El bot en el momento en que comienza su ejecución almacena a los usuarios que interactúan con él y controla las películas que ya están disponibles. Cada cierto tiempo el hilo busca cualquier cambio en la base de datos y, en caso de que los encuentre, envía a todos los usuarios 'registrados' una notificación de nuevas películas disponibles. Ahora la actualización se simula añadiendo una película a la base de datos.

El usuario puede buscar una película que se encuentre en cartelera, mediante el comando correspondiente y el nombre de la película seguido. El bot le enviará una lista con los cines en los que se encuentra disponible esa película. Además el usuario no hace falta que ponga el nombre de la película entero, con qué contenga alguna parte del título de la película, el bot le enviará los cines en los que se encuentra.

### Casos de uso

Cuando el usuario inicia una conversación con el bot por primera vez tiene dos opciones, una de ellas pulsando el botón start y otra escribir el comando /start. Además siempre puede escribir cualquiera de los comandos que hay disponibles.

![](https://github.com/PabloBlanco10/TMI_Grupo03/blob/master/Documentacion/Imagenes/Imagen7.png)
![](https://github.com/PabloBlanco10/TMI_Grupo03/blob/master/Documentacion/Imagenes/Imagen8.png)

Cuando se inicie la conversación el bot le envía un mensaje preguntando si le apetece ir al cine. Si el usuario dice que no, el bot le contesta y le envía una imagen. 

Por otro lado si el usuario dice que sí, se le muestra una lista con los comandos que tiene disponible para utilizar. Todos ellos se pueden o seleccionar pinchando a los comandos, como aparece en la imagen superior o escribiendo el comando por teclado.

![](https://github.com/PabloBlanco10/TMI_Grupo03/blob/master/Documentacion/Imagenes/Imagen9.png)
![](https://github.com/PabloBlanco10/TMI_Grupo03/blob/master/Documentacion/Imagenes/Imagen10.png)

**/buscarCine**

Cuando el usuario selecciona la opción de /buscarCine, le aparecerá una lista con todos los cines que hay disponible. Hemos elegido para mostrar una lista de diez cines, los que tienen más películas y están más actualizados. En primer lugar por usabilidad ya que mostrar una lista de cincuenta cines, por ejemplo, consideramos que no era la mejor idea tener que hacer scroll por la pantalla. Y en segundo lugar, porque nos encontramos con cines que estaban cerrados o que tenían un par de películas nada más.

Cuando el usuario elija el cine que prefiere, el bot le enviará las películas que hay en cartelera en ese momento y en ese cine.

![](https://github.com/PabloBlanco10/TMI_Grupo03/blob/master/Documentacion/Imagenes/Imagen11.png)
![](https://github.com/PabloBlanco10/TMI_Grupo03/blob/master/Documentacion/Imagenes/Imagen12.png)

A continuación, el usuario podrá elegir una de las películas que se han mostrado. Cuando éste selecciona la película, se muestra un mensaje informativo indicando que se está buscando la información de esa película.

Al seleccionar una película se envían automáticamente su cartel, los pases que hay para ese día, en el cine elegido, para esa película y seis botones, para poder ver distintos datos de la película como son: el director, el reparto, las valoraciones que pueden ir de cero a diez estrellas, la sinopsis, la duración de la película y los géneros

![](https://github.com/PabloBlanco10/TMI_Grupo03/blob/master/Documentacion/Imagenes/Imagen13.png)
![](https://github.com/PabloBlanco10/TMI_Grupo03/blob/master/Documentacion/Imagenes/Imagen14.png)

![](https://github.com/PabloBlanco10/TMI_Grupo03/blob/master/Documentacion/Imagenes/Imagen15.png)
![](https://github.com/PabloBlanco10/TMI_Grupo03/blob/master/Documentacion/Imagenes/Imagen16.png)

**/buscarPelicula**

Otro caso de uso, es el /buscarPelicula. Este comando se utiliza cuando el usuario quiere buscar directamente el nombre de los cines en los que se encuentra esa película.

Si el usuario no introduce después del comando el nombre de la película, el bot le envía un mensaje indicando como tiene que enviar la película.

Si el usuario escribe el comando seguido del nombre de la película, se muestra los nombres de los cines en los que se proyecta esa película.
Además el nombre que escribe no tiene que ser exactamente el de la película. Si el usuario escribe una palabra que contiene algunas de las películas, se mostrará esas películas y los cines en las que se proyectan.

![](https://github.com/PabloBlanco10/TMI_Grupo03/blob/master/Documentacion/Imagenes/Imagen17.png)
![](https://github.com/PabloBlanco10/TMI_Grupo03/blob/master/Documentacion/Imagenes/Imagen18.png)

**/cineCercano**

Si el usuario decide utilizar la opción de /cineCercano el bot le pide al usuario que envíe su localización.
Cuando el usuario envía su ubicación, el bot comienza a calcular las distancias entre los cines que existen en la base de datos.

![](https://github.com/PabloBlanco10/TMI_Grupo03/blob/master/Documentacion/Imagenes/Imagen19.png)
![](https://github.com/PabloBlanco10/TMI_Grupo03/blob/master/Documentacion/Imagenes/Imagen20.png)

En cuanto el bot recibe la localización del usuario, envía las ubicaciones y los nombres de los tres cines mas cercanos a su ubicación. Por último le muestra de nuevo el menú con los comandos.

![](https://github.com/PabloBlanco10/TMI_Grupo03/blob/master/Documentacion/Imagenes/Imagen21.png)
![](https://github.com/PabloBlanco10/TMI_Grupo03/blob/master/Documentacion/Imagenes/Imagen22.png)

### Notificación Película Nueva

El usuario recibirá una notificación cuando se inserte una nueva película a la base de datos, indicando cual es la nueva película.

![](https://github.com/PabloBlanco10/TMI_Grupo03/blob/master/Documentacion/Imagenes/Imagen23.png)
![](https://github.com/PabloBlanco10/TMI_Grupo03/blob/master/Documentacion/Imagenes/Imagen24.png)

**/help**

El usuario puede en cualquier momento utilizar el comando /help y ver los comandos que tiene disponibles.

![](https://github.com/PabloBlanco10/TMI_Grupo03/blob/master/Documentacion/Imagenes/Imagen25.png)

### Problemas

* Informacíon acerca de actores ❌

La información de la API era un poco escasa ya que, sólo devolvía las películas en las que había participado el actor y por tanto se descartó.

* Trailer: ❌

Enviar un tráiler de una película fue una de las ideas que más nos gustó. La capacidad de ver el avance de una película próxima es a menudo lo que principalmente lleva a un usuario a elegir si ir a ver una película o no.
Sin embargo, las principales API que encontramos no nos permitieron alcanzar nuestro objetivo de modo que para agregar esta funcionalidad se necesitaba una búsqueda más profunda de las posibles soluciones.

* Chat de grupo: ❌

La introducción a la posibilidad de agregar al bot la capacidad de ofrecer servicios incluso dentro de un chat grupal no parece tan remota. Con un estudio más profundo de la gestión de 'query' dentro del grupo, también podríamos agregar esta funcionalidad que entre las pendientes seguía siendo la más alcanzable.

* Base de datos remota:❌

Para una posible liberación (release) del bot también sería necesario hacerlo comunicar con una base de datos remota que dada la natura de este proyecto, principalmente enfocado en multimedia, hemos omitido para concentrarnos en lograr las principales funciones multimedia.

* Sugerir película:❌

Las búsquedas de los usuarios podrían ser guardadas y se podría implementar simples algoritmos de recomendación. Por ejemplo, después que un usuario usa el comando /buscarPeli, el bot podría asociar el usuario con los géneros de las películas que ha buscado para que pueda enviarlo, si lo solicita con /sugerirPeli, una lista de las principales películas disponibles del mismo género. Por falta de tiempo no se ha implementado porque debería crearse una tabla en la base de datos de usuarios y sus gustos.

### Organización

La organización principal del grupo ha sido la división de tareas.
En primer lugar se han analizado entre los cuatro componentes las tareas a abordar y tras una división de tareas se han repartido equitativamente para avanzar en paralelo y así evitar solapamientos. De hecho se han creado cuatro tokens para poder ejecutar código de manera independiente por lo que los escenarios de prueba eran cuatro bots, a pesar de que finalmente se quede el final @Cicinebot.

Las tareas en un principio se añadieron en la plataforma GitHub con los issues correspondientes describiendo las tareas que se iban completando, sin embargo, finalmente se usó Trello, una aplicación que muestra un tablero para una buena organización de tareas.

El enlace al tablero de Trello es:
[Tablero de Trello](https://trello.com/b/skrq9OEz/tmi)

### Conclusión


Como conclusión sobre el proyecto, creemos que el trabajo realizado ha sido muy positivo. 
Nos hemos encontrado con algunos problemas, que hemos sido capaz de resolver con dedicación y esfuerzo. Otros no hemos podido lograrlos aunque, seguramente, con más tiempo hubiéramos conseguido todos los objetivos que nos propusimos en un principio.

Creemos que ha sido un proyecto que nos ha aportado nuevos conocimientos que no conocíamos y que en este momento son muy punteros, ya que el tema de los chatBots está actualmente muy de moda.

Como equipo nos hemos organizado muy bien las tareas, dividiendo el trabajo y así poder trabajar en paralelo. Aunque esta forma de trabajar nos ha causado algunos problemas y nos ha quitado bastante tiempo a la hora de unir nuestras partes, teniendo que resolver conflictos y revisar el código para no pisar el trabajo del resto del grupo.
A pesar de que nos dividimos el trabajo nos hemos comunicado muy bien entre nosotros y nos hemos ayudado cuando alguno ha tenido algún problema que no sabía cómo resolver.

Actualmente, el bot ofrece funcionalidades que facilitan tareas al  usuario, por lo que pensamos que el objetivo principal está cubierto. Por otra parte, pensamos que el bot tiene muchas más posibilidades, pero no las contemplamos dentro del alcance y como hemos comentado anteriormente, con más tiempo se podrían haber contemplado y mejorado las que ya existen actualmente.

Por lo tanto, en general nuestra experiencia ha sido buena tanto con el proyecto como con el equipo. Aunque si volvieramos a repetirlo intentaríamos no cometer  los mismo errores de nuevo, como por ejemplo, a la hora de juntar nuestro trabajo individual. Y sin duda con más tiempo y ahora con un poco más de experiencia podríamos realizar un trabajo mejor.

### Referencias	

[Python](https://www.python.org)

[Telegram bots](https://core.telegram.org/bots)

[Telepot](http://telepot.readthedocs.io/en/latest/)

[IMDb](https://www.imdb.com)

[Googletrans 2.2.0](https://pypi.org/project/googletrans/)

[Scrapy](https://scrapy.org)

[Requests](http://docs.python-requests.org/en/master/)

[BeautifulSoup](https://www.crummy.com/software/BeautifulSoup/bs4/doc/)

