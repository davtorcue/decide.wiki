## # Decide-Guadalhorce-Cabina

* Grupo 2
* Curso escolar: 2020/2021
* Asignatura: Evolución y gestión de la configuración
* Milestone en el que se entrega la documentación: M3/M4

## Miembros del equipo: escala de 1 al 10 con el esfuerzo hecho en el proyecto
| Miembro del equipo |Esfuerzo |
| ------------- | :-------------: |
| Martínez Cabo, Antonio  | 9 | 
| Peñuela Ruíz, Jose  | 9 | 
| Perea Olías, Marta  | 10 | 
| Recio Real, Manuel | 7 | 
| Rodríguez Llamas, Alonso  | 9 | 
| Toro Cuevas, David | 8  | 

## Enlaces de interés:
[https://travis-ci.com/github/davtorcue/decide](https://travis-ci.com/github/davtorcue/decide)

[https://guadalhorce-heroku.herokuapp.com/admin/](https://guadalhorce-heroku.herokuapp.com/admin/)

# Documento del desarrollo
## Resumen ejecutivo
El equipo de desarrollo guadalhorce-decide acordó basar el desarrollo de su proyecto en la cabina (booth) de la aplicación Decide, realizando principalmente mejoras para la creación de votaciones de diferentes tipos. Entre estas mejoras se encuentran el diseño de una cabina de votación de tipo sí/no, la posibilidad de realizar varias votaciones diferentes desde una misma cabina, e implementación de una cabina que permita realizar preguntas por preferencia. 

Además de estas tres funcionalidades, se planteó una cuarta, implementar un cliente de escritorio de móvil para la cabina, que, como explicaremos más adelante, no pudo llegarse a realizar.

Nos centraremos ahora en analizar las tres funcionalidades principales, y las dificultades encontradas durante su desarrollo:

* **Votación de tipo sí/no**

Esta funcionalidad permite realizar una pregunta con dos opciones diferentes, de manera automática, marcando únicamente una casilla a la hora de crear la question. Además de esta funcionalidad, debíamos imposibilitar la creación de opciones en el caso de  que se señalase como tipo sí/no.
La implementación, si no fue sencilla por el proceso de aprendizaje del lenguaje y el framework, se pudo realizar con relativa rapidez, dando una cabina con un aspecto limpio y claro según las exigencias.

* **Votación “multiquestion”**

Esta funcionalidad planteaba retos, pues el equipo no podía quedarse únicamente en la cabina, debía modificar los modelos para que el sistema pudiera asociar en la base de datos varias preguntas. El proceso fue largo, ya que exigía un estudio del funcionamiento interno de Decide. 
El resultado final se ajustó perfectamente a las exigencias del equipo, pero creó nuevos retos para el desarrollo del resto de funcionalidades, así como algunas limitaciones a la hora de crear cierta combinación de preguntas.

* **Votación de tipo preferencia**

El equipo sabía que la elección de esta funcionalidad plantearía un reto considerable, pues remodelaba el concepto de votación que Decide planteaba. El desarrollo de esta aplicación pasó por varios procesos, hasta que, finalmente, tanto los encargados de esta funcionalidad como el resto, acordó dar un nuevo enfoque al concepto de votación. 
Se desarrollaría un sistema que enviase un array con el número de identificación de cada una de las opciones, y un array incluido dentro de este mismo con el orden de las preferencias marcadas por el votante.
El equipo invirtió una gran parte de su esfuerzo en la implementación de un sistema que gestionase las votaciones, de manera que pudieran visualizarse posteriormente de manera correcta. El proceso incluía procesos de encriptado , postprocesado y visualización, por lo que se decidió únicamente centrarse en la estructura de la cabina, dejando al sistema preparado para un futuro desarrollo de la implementación completa de las funcionalidades dentro de Decide.

* **Implementar un cliente de escritorio de móvil** 

Trás los baches encontrados durante el desarrollo de las tres principales funcionalidades, el equipo acordó centrarse en estas, otorgándoles un nivel de acabado acorde a las exigencias planteadas al comienzo del desarrollo. Se estipuló que la carga de trabajo fue lo suficientemente grande para la cantidad de miembros del equipo y su involucración. 

Además de las funcionalidades, el equipo ha realizado pruebas para todas las funcionalidades de los aspectos que los diferentes miembros han considerado de mayor importancia en sus respectivos trabajos, incluyendo pruebas automáticas, de modelo y unitarias.

El equipo ha desplegado a su vez el sistema en Heroku y a través de contenedores gracias a la herramienta que ofrece docker.

### Indicadores del proyecto
| Miembro del equipo | Horas | Commits | LoC| Test | Issues | Incremento |
| ------------- | :-------------: | :-------------: | :-------------: | :-------------: | :-------------: | :-------------: |
| Martínez Cabo, Antonio  | 70 | 11 | 210 | 9 | 11 | Desarrollo de la funcionalidad  votación de tipo sí/no  |
| Peñuela Ruíz, Jose  | 75 | 21 | 403 | 7 | 10 | Desarrollo de la funcionalidad  votación de tipo sí/no  |
| Perea Olías, Marta  | 90 | 46 | 321 | 11 | 11 | Desarrollo de la funcionalidad votación “multiquestion” |
| Recio Real, Manuel | 50 | 3 | 187 | 3 | 3 | Desarrollo de la funcionalidad votación “multiquestion”  |
| Rodríguez Llamas, Alonso  | 82 | 24 | 275 | 6 | 8 | Desarrollo de la funcionalidad votación de tipo preferencia  |
| Toro Cuevas, David | 60 | 15 | 263 | 5 | 6 | Desarrollo de la funcionalidad votación de tipo preferencia  |
| **TOTAL** | 427 | 113 | 1643 | 41 | 46 |   |

* Horas: Tiempo invertido por los miembros del equipo en el desarrollo del proyecto.
* Commits: hace referencia a las actualizaciones del código que hace un miembro del equipo desde su dispositivo local al repositorio compartido.
* LoC: se refiere a la cantidad de líneas que el equipo de desarrollo ha desarrollado a lo largo del desarrollo. El número es aproximado al número real, pero debemos tener en cuenta que muchas de estas líneas se sobreescriben y se eliminan a lo largo de un proyecto.
* Tests: conjunto de pruebas destinadas a probar diferentes partes del proyecto, con el fin de garantizar un funcionamiento correcto de las distintas partes desarrolladas.
* Issues: incidencias encontradas durante el desarrollo del proyecto, que se analizan y se gestionan por los miembros del equipo  encargados para ello según el tipo de incidencia.

Cabe destacar que los commits y líneas de código no son representativos de la implicación de cada integrante en el proyecto. Esto se debe a que hemos desarrollado mayormente en parejas, implicando al otro en el proceso y por ello las líneas están desequilibradas y a que en el desarrollo han surgido también problemas que requerían ayuda de otros miembros del grupo aunque al final solo acabará commiteando una persona. Por esto recomendamos combinar lo descrito arriba con las issues, para tener una mejor idea del aporte de los integrantes.

Hay un integrante de un grupo que se ha encontrado con un problema, en concreto, David Toro Cuevas compañero de Alonso Rodríguez Llamas. Al estar trabajando en grupos y David tener la máquina virtual sin interfaz y Alonso tener una partición de linux, han seguido una dinámica en la que David le ha pasado su código a Alonso y se ha probado en su máquina ya que es mucho más fácil probar y arreglar archivos desde la partición de linux (y en algunos casos, porque David tenía algunos problemas con su máquina que no le permitían hacer un commit correctamente) y si todo funcionaba se haría un commit desde el portátil de Alonso pero con el usuario de David ya que es su código. El problema es que al parecer, por alguna razón desconocida para nosotros, github ha contado esos commits para el usuario de Alonso y no el de David (a pesar de haberlos hecho con el user de David), dando como resultado que los commits y, por tanto, las líneas de código de ambos estén mezclados y sea difícil determinar exactamente lo que ha hecho cada uno. Se ha intentado que sea lo más fiel posible usando puramente la memoria, pero eso conlleva algunas incongruencias con git, por ejemplo, que salga que David solo tiene 3 commits en github cuando realmente debería tener más.

### Integración con otros equipos
Se trata de un proyecto de un solo equipo, no hay integración con otros grupos.

## Descripción del sistema
Decide es una aplicación de votación desarrollada por wadobo y adaptada por los profesores de la ETSII. Este proyecto implementa una plataforma de voto electrónico seguro. Nuestro grupo pretende ampliar las opciones de creación de votaciones con los cambios que se describen más abajo en este mismo apartado. El proyecto se divide en subsistemas desacoplados entre ellos, lo que ha sido de gran ayuda a la hora de realizar los cambios pertinentes de código para añadir las nuevas funcionalidades, puesto que solo necesitábamos modificar algunas funcionalidades y la división entre subsistemas ha permitido que solo tuviéramos que tocar el código justo y necesario. A continuación, se mostrará una lista de todos los subsistemas que se encuentran en decide con una breve descripción de los mismos, y se marcarán en negrita aquellos que hayamos modificado: 
- Autenticación: subsistema de autenticación de votantes.
- Censo: subsistema que gestiona las personas que pueden votar en una votación.
- **Votaciones**: subsistema que gestiona las propias votaciones. Están compuestas por **preguntas*** entre otros elementos.
- **Cabina de votación**: subsistema encargado de mostrar la interfaz de voto.
- Almacenamiento de votos (cifrados): subsistema que almacena los votos cifrados en una base de datos, con la relación directa entre votante y voto
- Recuento/MixNet: susbsistema que se encarga de la parte criptográfica de una votación.
- Post-procesado: subsistema encargado de traducir la lista de números que queda tras el recuento a un resultado coherente con el tipo de votación.
- Visualización de resultados: subsistema encargado de mostrar los datos resultantes del post-procesado de una manera gráfica.

*A pesar de no ser un subsistema lo consideramos importante puesto que forma parte de los cambios presentados por el equipo y por ello está marcado en negrita.

Estos subsistemas se comunican entre sí mediante una API, cuyas rutas estarán configuradas en un proyecto base. A su vez, el subsistema gateway será un punto de entrada conocido por todos los demás subsistemas y que opacará de qué servidor proviene la respuesta dada a una petición.

Los cambios desarrollados por el equipo tocan principalmente el subsistema de votaciones y cabina y tratan de aumentar las posibilidades de creación de votaciones mediante distintas opciones de personalización de las preguntas o las propias votaciones (explicadas en detalle más abajo). Se han logrado implementar tres de las cuatro que se plantearon al principio del proyecto y esto se debe a que subestimamos la dificultad de entender el framework, de desarrollar algunas funcionalidades, y otras cosas, lo que nos llevó a calcular mal cuánto nos daría tiempo a hacer. También se ha seguido la metodología planteada en este documento para seguir un mismo formato en los commits, realizar integraciones de código entre los subgrupos (los distintos subgrupos son: el primero queda formado por David y Alonso, el segundo lo forman Marta y Manuel, y el último está constituido por Antonio y Jose) a intervalos constantes para de esta manera desarrollar cada funcionalidad extra manteniendo el proyecto en un estado funcional y de la manera menos aislada posible, como se abrirán incidencias y en qué casos, qué indicadores de calidad tendremos en cuenta, etc. En un principio esto costó debido a la manera de trabajar a la que estaba acostumbrada el grupo (acostumbrados normalmente a desarrollar por separado y una vez todo queda acabado integrarlo con las funcionalidades del resto de compañeros y acostumbrados a no ser tan estrictos en cuanto a la metodología), pero con un pequeño esfuerzo extra y a un equipo dispuesto a aprender de los errores se ha logrado una buena coordinación y esto ha ahorrado tiempo y esfuerzo innecesario puesto que ha evitado muchos problemas. 

Los principales cambios que se plantean para el proyecto son:
- Añadir una interfaz de Sí/No
- Añadir una interfaz de varias preguntas en una misma votación
- Añadir una interfaz de votación por preferencia
- Implementar un cliente para móvil

### Añadir una interfaz de Sí/No.
> Para llevar a cabo esta funcionalidad planteamos añadir una opción en las preguntas para hacerlas de este tipo. Lo que implica hacer una pregunta de este tipo es la imposibilidad de añadir ninguna opción a la pregunta (puesto que consideramos que añadir más opciones a una pregunta de sí o no es algo con poco sentido), y que al guardar la pregunta se añadirán automáticamente dos opciones, una de sí y una de no. Una pregunta de este tipo se comportará de igual manera que una pregunta normal para añadirla a una votación y borrarla, pero a la hora de modificarla, solo permitirá que se le hagan cambios en la descripción mientras la casilla de pregunta de si o no siga marcada. Estos cambios se han hecho posibles mediante la adición al modelo de pregunta ( dentro del archivo de modelo de votación) de un atributo de tipo booleano que representa si esta es de tipo si o no o no lo es. También se ha tenido que añadir un método clean al modelo de las opciones, para que así comprobar que las opciones se meten cuando deben y que no hay opciones extras que sobren. La manera en la que se añaden las opciones de sí y no automáticamente es mediante un método que escucha si se guarda una pregunta y cuando detecta que se guarda alguna, si es del tipo de si o no, genera dos opciones asociadas a ella: una con el número 1 y la opción sí y otra con el número 2 y la opción no.
> Subsistemas afectados: Votaciones. 

### Añadir una interfaz de varias preguntas en una misma votación
> Para llevar a cabo esta funcionalidad, se plantea cambiar el modelo de votación, de tal manera que ahora estas puedan albergar más de una pregunta por cada votación y estas preguntas puedan contestarse por la misma persona de una vez. Esto supondrá realizar cambios en el modelo de voting (cambiar la relacion de la pregunta de one to many a many to many) para que la votación admita un conjunto de preguntas en vez de solo una, cambiando también en el voting serializer en question el campo many a true, y también en la interfaz de la cabina (booth) puesto que este cambio no se puede mostrar con la cabina que trae de base decide, además se han hecho cambios en la manera de enviar los datos desde la cabina debido a problemas con el sistema de encriptación para recibir un array como parámetro. Por ello se han tenido que almacenar los datos de la votación con varias preguntas en un único número o string numérico que sí que puede aceptar el algoritmo base de encriptación. Sin embargo, el procesado de datos no se ha modificado y por ello as votaciones multipregunta son funcionales puesto que deja votar, pero no deja ver el recuento de votos.
> Subsistemas afectados: Votaciones, cabina de votaciones, visualización de resultados. 

### Añadir una interfaz de votación por preferencia
> Esta funcionalidad se ha implementado de la siguiente manera: Se seleccionará al crear una pregunta si es del tipo preferencia y al añadir esta pregunta a una votación y el votante votar, se le pondrá una interfaz distinta a la habitual en la que tendrá que ordenar por preferencia las opciones de la pregunta mediante varios campos de selección con todas ellas. Esto se ha implementado modificando la cabina, las votaciones y las preguntas puesto que las preguntas debían contener el atributo de preferencia y las votaciones deben admitir varias respuestas simultáneas. También se ha tenido que modificar la cabina para poder presentar de manera correcta la votación y poder pasar los datos al resto de partes del proyecto de manera correcta. Ha habido problemas similares a los de las votaciones con varias preguntas, debido todo a la encriptación, pero se ha podido solventar de manera similar a como se solucionó el anterior problema.
> Subsistemas afectados: Votaciones, cabina de votaciones, visualización de resultados. 

### Implementar un cliente para móvil
> Tras varios contratiempos y dificultades inesperadas, el grupo decidió no llevar a cabo la implementación de esta funcionalidad para así poder gestionar mejor el resto de partes del proyecto que no tienen que ver con el código.

Debido a los cambios realizados, hay ciertas funcionalidades de la aplicación que han quedado desfasadas. Esto se debe a que se cambia el formato de las respuestas y, por tanto, el programa de decide no sabe ni puede interpretar estos resultados. El equipo decidió que esas funcionalidades no eran parte de lo pactado puesto que dan funcionalidad para otros subsistemas. 

 

Además, se han desarrollado pruebas para todas las funcionalidades añadidas tanto unitarias como de modelo y de interfaz. De esta manera hemos mantenido alta la cobertura de código de las pruebas y, además, al realizarlas hemos podido revisar partes del código que hubieran quedado defectuosas como la actualización de las preguntas de sí o no, que, de no ser por el desarrollo de pruebas, no nos habríamos dado cuenta de que no funcionaba bien. Las pruebas de vistas las hemos desarrollado con Selenium, y todas ellas (unitarias, modelo y vistas) se corren automáticamente con cada commit en el repositorio de GitHub gracias a Travis. 

 

El despliegue de la aplicación se ha hecho tanto en Heroku como en Docker, estando el despliegue en Heroku automatizado gracias también a Travis. El despliegue en Docker está explicado en este mismo documento en la sección **Gestión de liberaciones, despliegues y entregas**. 

## Visión global del proceso de desarrollo
En esta sección vamos a explicar cómo se ejecutaría un proceso de desarrollo en nuestro equipo, para ello hablaremos de dos partes, una sobre la organización del equipo y otra sobre la propia implementación del código. En nuestro caso no vamos a colaborar con otros grupos para nuestro subsistema y, por tanto, solo vamos a desarrollar la parte de decide-cabina. 

Empezaremos primero con la parte sobre la organización, hemos designado un jefe de proyecto que será quien va a revisar las pull request de las distintas ramas siempre que pueda y aparte hará de mediador en el caso de que exista algún conflicto entre los distintos integrantes del equipo. Respecto al reparto de tarea, se ha repartido las seis personas que conforman el equipo en grupos de 2, los grupos designados fueron: Manuel-Marta, Antonio-Jose y Alonso-David. Nos hemos repartido las tareas poniéndonos de acuerdo entre los distintos integrantes del equipo para hacerlo de la manera más equitativa posible, de tal forma que hemos repartido un cambio del sistema para cada grupo y ha quedado libre un último cambio,que se realizará o no dependiendo de si el equipo se ve capaz de realizarlo según las fechas de entrega que existen, el cambio es estimado mayor respecto el resto y se hará en coordinación entre los tres grupos en caso de realizarse. Además, hemos creado un tablero kanban usando Trello donde hemos puesto las tareas del proyecto con sus asignaciones.

Vamos a definir también los métodos de comunicación entre el equipo de desarrollo. El primero es Whatsapp que usamos para comunicarnos de forma más informal, de tal forma que su uso es para aclaraciones o dudas rápidas o para organizar una reunión. Después usamos un servidor en Discord, donde realizamos las reuniones que hemos organizado a través de Whatsapp y, donde también aprovechamos para subir cualquier clase de documentos, tutoriales o apuntes (tanto nuestros como de los profesores). Por último, también usamos correo electrónico, pero normalmente solo para contactar con nuestro tutor.

Como equipo hemos decidido que usaremos un repositorio de github para la implementación del código de los cambios, donde hemos hecho un fork del repositorio de decide que se nos ha otorgado por parte de la asignatura y hemos creado una rama llamada “develop-guadalhorce” de donde ha surgido otra rama por cada cambio que queremos desarrollar, de tal forma que cuando haya un incremento significativo o se termine un cambio se haga un merge con el código de esa rama y la rama develop-guadalhorce, especificar que hay que hacerlo siempre y cuando se haya hecho un cambio lo suficientemente significativo como para considerarse un avance (por ejemplo, la realización de un nuevo método o de un encriptado), una vez que estos cambios estén en la rama develop se probará que estos funcionen correctamente, en caso de encontrar bugs estos se arreglarán en la misma rama develop (avisando al resto del grupo para que no hagan ningún merge), esto ha sido posible gracias a ser un grupo de solo 6 personas. Al terminar todas las funcionalidades se comprobará una última vez que todo funcione, si aparece algún bug final se arreglará en una rama específica para arreglarlo y en caso de no encontrarlos se hará un merge con el master de nuestro repositorio de esa forma conseguiremos la nueva versión de nuestro decide. Como se ha dicho anteriormente será el jefe de proyecto, en nuestro caso, David Toro Cuevas el encargado de aceptar las distintas pull request que se hagan y de hablar con el equipo en el caso de que hubiese algún problema. 

También hemos usado otras herramientas durante el desarrollo de estos cambios, estas son: 
- Travis para realizar los tests definidos sobre la aplicación de forma automática, en nuestro caso, se probarán los test cada vez que se haga un merge de una rama con otra, Travis estará conectado a nuestro repositorio de github. 

- Codacy también está conectado a nuestro repositorio y nos servirá como herramienta de análisis de código, de control de calidad y de supervisor de la deuda tecnológica de nuestro proyecto. La idea de usar Codacy es saber dónde están la mayoría de malas prácticas y/o errores en nuestro código que causan un mayor impacto en nuestra aplicación, de esta forma podremos arreglarlas para tener un código lo más depurado posible. 

- Heroku será donde desplegaremos nuestra aplicación, solo se desplegará la rama master donde estará todo el desarrollo de los cambios hechos hasta esa versión (dependiendo del milestone en el que nos encontremos), de esta forma tendremos algunos de los 4 cambios para el M2 y el resto de los cambios para el M3. 

Por último, vamos a poner un ejemplo de un cambio propuesto al sistema y vamos a definir el conjunto de tareas o acciones que deben ser realizadas para dar por terminado el cambio en concreto, en nuestro caso hablaremos de “Realización de una votación por preferencia” que tendría los siguientes pasos:
 
1. Este paso no será el primero realmente, lo voy a usar para aclarar que entre los pasos que voy a definir siempre va a existir un paso intermedio que se podrá realizar entre los distintos pasos, este paso en concreto se trata de la búsqueda de información, tanto de python como de django y de lo que se considere necesario. Hemos considerado vital definir este paso porque nuestro grupo no tiene experiencia o desconoce muchas de las cosas necesarias para este trabajo y es un problema recurrente durante el desarrollo. Mencionar que prácticamente no sabemos nada de python ya que no es algo que se nos haya enseñado durante la carrera y tampoco de django ya que nuestro único conocimiento son las pocas cosas que hemos visto en la asignatura de egc. 

2. En nuestro caso lo primero que hicimos fue crear la tarea en Trello donde tenemos nuestro tablero kanban, asignándole la etiqueta “Desarrollo” y asignando las dos personas encargadas de esta tarea. En el caso de ser una incidencia se hará desde el tablón de github y no Trello, ya que es el que usamos para incidencias.

3. Creamos una rama en nuestro repositorio de GitHub a partir de la rama develop, que creamos al principio en el repositorio, a la que llamaremos guadalhorce-preferences. 

4. Clonamos el repositorio en nuestra máquina o sistema ubuntu y accedemos a la rama que habíamos creado. 

5. Una vez hecho eso, empezaremos a trabajar con el código y haremos los cambios y/o añadidos necesarios para completar el cambio que estamos desarrollando. Una vez que lo hayamos terminado (o mientras desarrollamos código para ir probándolo) desplegaremos nuestra aplicación en local y veremos si funciona lo que hemos hecho o no. En caso negativo, habrá que arreglarlo. Se realizará un commit en el caso de que se deje el trabajo a medias para tener el progreso en el repositorio y se hará un merge con develop-guadalhorce en el caso de que se haya realizado un aumento significativo.

6. Una vez comprobado que funciona se hará un commit para guardar el cambio en la rama y se procederá a hacer un push a la rama develop donde estarán todos los cambios realizados por los grupos. En este push es cuando se usará Travis para correr las pruebas hechas por el equipo automáticamente. 

7. Una vez que se han implementado los cambios y, por tanto, todos están en develop-guadalhorce se probará la aplicación para encontrar bugs o errores y en caso de encontrarlos se arreglarán para tener la aplicación en un estado estable. Una vez arreglados se hará un push de la rama de corrección a develop.

8. Una vez estén todos los errores (al menos los encontrados) arreglados se hará un push a la rama master desde develop, pasaremos las tareas en el tablero kanban a “Hecho” y se creará una nueva versión del proyecto. 

9. Por último, se desplegará la aplicación usando Heroku y en Docker. 

## Entorno de desarrollo

En esta sección, se realizará una descripción del entorno de desarrollo que los diferentes miembros del equipo hemos escogido con el fin de facilitar el desempeño y la comunicación entre nosotros. Este entorno no dependerá del uso de una máquina virtual desde Windows o del propio sistema operativo de Ubuntu. Una vez aclarado este aspecto, se explicará en qué se basa nuestro entorno, y en cuales son los pasos necesarios a realizar para que cualquier persona que lo necesite pueda preparar su equipo para empezar a desarrollar en este proyecto.

El entorno de desarrollo elegido se centrará en Django y cada miembro desarrollará las diferentes funcionalidades de forma local, actualizando con sus implementaciones el repositorio alojado en la herramienta de gestión de código fuente GitHub.

Ahora sí podemos comenzar con la preparación del entorno de desarrollo. Para ello, el primer paso será clonar el repositorio de trabajo desde un terminal, en nuestro caso:

    git clone https://github.com/davtorcue/decide.git

(Cabe mencionar que antes de comenzar a trabajar, el usuario deberá navegar entre las diferentes ramas según su desempeño, pero esto se tratará en otro apartado)

A continuación, dentro de la carpeta clonada decide, crearemos un entorno virtual de python, a través del comando: 

    python3 -m venv guadalhorce 

Destacar que guadalhorce es el nombre elegido para nuestro entorno virtual. El siguiente paso es indicar a python que se usará ese entorno para instalar todas las dependencias, esto se encuentra en un script situado dentro de guadalhorce, y se indicará a través de la siguiente línea de comando:

    source guadalhorce/bin/activate

Instalaremos los requisitos a través del archivo requirements.txt (el equipo ha preparado este documento con la versión adecuada de python para evitar errores en la instalación). La instalación se realizará ejecutando:

    pip install -r requirements.txt

Ya podemos configurar la base de datos, en este caso estamos empleando postgres (en el caso de no tener instalado postgres, se deberá ejecutar el comando "sudo apt install postgres”). En el caso de utilizar el subsistema de Ubuntu para Windows, debemos ejecutar un comando adicional que arranque el servicio, este es     sudo service postgresql start. Para crear la base de datos, entramos como usuario postgres en la terminal: 

    sudo su - postgres

Ya tenemos permisos para crear usuarios.

Siendo usuario de postgres, lanzaremos una sentencia sql, que nos permita crear un usuario:
 
    psql -c “create user guadalhorce with password ‘guadalhorce’”
 
El usuario y la contraseña elegidas dependerán de la elección de cada miembro del equipo.

La creación de la base de datos en sí es muy parecida al paso anterior, cambiando la sentencia sql por:
 
    psql -c “create database guadalhorcedb with owner guadalhorce”
 
De nuevo, el valor del nombre de la base de datos es común para todos. Ya podemos salir del usuario postgres “exit”.

Navegamos a la carpeta decide (decide/decide) y copiamos el archivo local_settings.example.py a otro archivo llamado local_settings.py (el archivo viene preparado para poder y desplegar la aplicación de forma local), si algún usuario quisiera lanzar la aplicación desde una dirección diferente, únicamente tendría que modificar el archivo local_settings.py (destacar que este archivo nunca subirá a ninguna de las ramas de GitHub, pues se tratan de configuraciones individuales que dependen de las preferencias de los miembros del equipo). Para copiar el archivo, ejecutamos:

    cp local_settings.example.py local_settings.py 

La edición del archivo, en caso de necesitarse, puede hacerse con cualquiera de las herramientas de edición de texto de las que disponga. Se modificarán las URLs en la sección de APIS y la URL de la sección BASEURL.

Continuaremos con la migración, que creará las tablas de la base de datos para almacenar los datos de la aplicación de decide. Para ello, ejecutaremos:
 
    ./manage.py migrate 

Esto crea una serie de tablas para cada una de las secciones de decide.

Por último, debemos tener un usuario que nos permita acceder a la interfaz de administración que nos proporciona Django. Esto se realizará a través de la línea de código:
 
    ./manage.py createsuperuser
 
Se nos pedirán una serie de datos, que se completarán con los siguiente campos:

Username: guadalhorce.

Email address: guadaldecide@gmail<i></i>.com.

Password: guadalhorce.

Una vez creado el super usuario correctamente, únicamente tenemos que ejecutar:

     ./mange.py runserver
 
Así la aplicación de decide se estará ejecutando en la dirección local señalada para ello en local_settings.py. Se accederá con el usuario previamente creado y ya podrán realizarse las pruebas y modificaciones que sean necesarias.

Únicamente señalar que para un mejor desempeño de las tareas, todos los miembros del equipo hemos acordado utilizar Visual Studio Code, siempre y cuando las condiciones de los equipos lo permitan. Esta herramienta facilita una interfaz de trabajo más cómoda e intuitiva que la terminal convencional, haciendo más eficiente el desempeño del trabajo.

## Gestión de incidencias

En esta sección describiremos en detalle el proceso de gestión de incidencias que se ha seguido en el proyecto conforme este se iba desarrollando. Este proceso ha ido evolucionando a lo largo del tiempo ya que se empezó usando Trello para nuestras incidencias y estas no estaban muy detalladas ni se seguía un proceso definido, por lo que tomamos la decisión de empezar a usar GitHub para la gestión de incidencias usando un tablero de proyecto e “issues”, todo proporcionado por GitHub. Desde aquí establecemos un método más definido para reportar y tratar incidencias en el que, con las nuevas herramientas, podemos dar todos los detalles necesarios para nuestras incidencias y además incluimos el uso de una plantilla común para reportarlas para llevar una mejor organización.

Es importante destacar que nuestro proyecto, al tratarse de un trabajo que se ha realizado en solitario, sin integración con otros equipos, no recibiremos ni emitiremos incidencias a otros grupos y las incidencias que tendremos serán únicamente internas, es decir, provenientes de nosotros mismos, para nosotros mismos.


Un resumen de cómo funcionaría el proceso comenzaría con la detección de un fallo, bug o algún funcionamiento anómalo , incluso de un comportamiento de nuestro sistema que alguno de los miembros del grupo de trabajo no considere correcto o prefiere que sea tratado de otra manera. Esta detección daría lugar a una ‘CR’ (change request) o petición de cambio que llegará a los desarrolladores. Tras revisar y estudiar dicha petición tendremos tres maneras distintas de tratarla. La primera de las opciones sería rechazarla, en cuyo caso se notificará este rechazo al emisor de la petición de cambio.
La segunda opción sería aplazarla y se requerirá al propietario de la petición que nos proporcione información extra para poder tratar mejor su propuesta de cambio.
La tercera, por último, sería aceptarla, que daría paso a la preparación de la incidencia y su paquete de trabajo, así como su planificación y asignación a uno o más miembros del grupo. Una vez hecho esto habrá que priorizar este cambio y añadir todas las etiquetas necesarias para definir la incidencia y podremos entonces finalmente pasar a implementar el cambio. Conforme se trabaja en este cambio y una vez se haya finalizado es importante ir actualizando la información relacionada con la incidencia (como el estado de la misma). También, si procede, se podrá vincular dicha incidencia a un pull request
Por último, una vez la incidencia haya sido completada, se añadirá un comentario que resuma cómo se ha resuelto (o no resuelto) la incidencia de forma breve y esta quedará verificada y se podrá cerrar.
Si al trabajar en el cambio o al estudiarlo con el equipo se decide que no se implementará dicho cambio se justificará dicha decisión con un comentario en la incidencia.

### Creación de incidencias

El equipo de trabajo tendrá a su disposición una plantilla que se usará para la creación de nuevas incidencias. El proceso a seguir para crear incidencias en nuestro grupo será ir a nuestro tablero del proyecto en GitHub [https://github.com/davtorcue/decide/projects/1](https://github.com/davtorcue/decide/projects/1) y crear una nueva nota en la columna “To Do”, hecho esto la convertiremos en “Issue” y desde ahí le proporcionaremos la información descrita en las correspondientes plantillas y las etiquetas correspondientes. Una nueva incidencia es importante que, además de un título y una descripción que reflejen de manera precisa y concreta el problema, dispongan de más información que nos ayude a llevar un mejor control. Para ello utilizaremos una serie de etiquetas que darán información adicional de la incidencia en cuestión y que son muy simples de usar e identificar en nuestro tablero de incidencias.

Tendremos una gran cantidad de etiquetas de las cuales algunas vienen ya predefinidas en Github, que separaremos en distintos tipos:

1. Etiqueta según tipo de cambio:

* **Bug**: Define a la incidencia como un error en el código que hay que arreglar para que la aplicación funcione correctamente.

* **Enhancement**: Define el cambio especificado en la incidencia como un cambio de código funcional que mejorará o modificará el funcionamiento de una parte de la aplicación o una funcionalidad completa.

* **Documentation**: Define que hay información que es necesario mejorar o aportar en la documentación del proyecto.

* **Help Wanted**: Especifica que para el cambio solicitado en esta incidencia el encargado o encargados de la misma necesitan ayuda para sacarla adelante.

* **Question**: Proporciona una pregunta al equipo de desarrollo los cuales recibirán y contestarán con la mayor brevedad posible.

2. Etiqueta según la incidencia:

* **Invalid**: Define el cambio que se solicita en la incidencia como innecesario o que es incorrecto lo que se pide.

* **Duplicated**: Define que una incidencia igual a esta ya existe y por lo tanto está duplicada y no se consideraría válida.

* **WontFix**: Definirá una incidencia la cual, a pesar de poder representar un posible fallo o riesgo en el sistema, el equipo, por los motivos que tengan consideren que no se llevará a cabo este cambio.

3. Etiqueta del estado de la incidencia:

* **New**: Indica que la incidencia se acaba de crear y todavía no se ha estudiado.

* **Started**: Indica que se ha empezado a trabajar en dicha incidencia.

* **Fixed**: Indica que se han implementado los cambios necesarios para arreglar lo que se nos propone en la incidencia.

* **Verified**: Indica que se ha verificado que la resolución de lo que especifica en la incidencia se ha llevado a cabo correctamente.

4. Etiqueta de la prioridad de la incidencia:

* Definen la prioridad de cada incidencia y son de menor a mayor prioridad **LOW, MEDIUM, HIGH** y **CRITICAL**.

5. Etiqueta de rol:

* Definen el rol encargado de tratar dicha incidencia y es importante hacerlo, para tener claro quién es el responsable. En nuestro caso, todos los integrantes del proyecto somos desarrolladores y un jefe de proyecto, por lo que las etiquetas de este tipo que tendremos disponibles son **PM** (Project Manager) y **ALL**, haciendo referencia a que todos los miembros, como desarrolladores, somos responsables de dicha incidencia.

6. Estado de aceptación:

* **Accepted**: Indica que la incidencia, tras estudiarse, ha sido aceptada.
	
* **Deferred**: Indica que la incidencia, tras estudiarse, ha sido aplazada.

* **Rejected**: Indica que la incidencia, tras estudiarse, ha sido rechazada.

### Proceso de depuración

Lo primero que habría que hacer sería informar de la incidencia, y dar toda la información posible y tratar que esta sea lo más breve y precisa posible, aunque si es una incidencia ya existente lo que tendríamos que hacer es fusionar ambas, por lo que añadiremos la información de la nueva en la existente.
Para llevar un mejor control de los fallos encontrados utilizaremos una plantilla para reportarlos de forma más sistemática. Las plantillas estarán disponibles al final de la sección.


Reportada la incidencia, seguiremos una serie de pasos:

1. Reproducción:

Las técnicas a usar para la reproducción del fallo dependerán de la persona que se encargue de ello y de la información disponible. En cualquier caso, el objetivo de este paso es entender la naturaleza del fallo y prepararnos para el siguiente paso.

2. Diagnosticar

Tras reproducir y estudiar el fallo procederemos a realizar hipótesis y experimentos que nos ayuden a saber dónde, cómo y por qué se está produciendo el error.
En este paso utilizaremos mucho la prueba y el error para intentar localizar el fallo.
Si tras hacer varias hipótesis y experimentos no damos con la tecla podremos solicitar ayuda a otro compañero.

3. Arreglar

Partiendo de un estado inicial en que nuestras pruebas pasan correctamente podremos crear una nueva pequeña prueba que testee la parte del código diagnosticada y con esto podremos confirmar que hay un problema en esa parte y podremos empezar a arreglar dicho código. Destacar que es posible que según cómo sean el cambio o los cambios planteados no se realicen pruebas para testear, las cuales se aplicarán especialmente con bugs o cambios que modifiquen el funcionamiento del sistema.
Después de esto comprobaremos que el error se ha subsanado bien pasando las pruebas y entonces subiremos nuestro progreso.

4. Analizar


Finalmente, después de haber arreglado los errores trataremos de aprender de los mismos, para ello es importante que mientras arreglamos el código defectuoso pensemos bien qué está pasando y por qué está pasando para entender mejor el funcionamiento del sistema y de nuestro código, de esta forma seguramente podamos evitar futuros fallos o si estos suceden minimizamos su impacto en el proyecto, pues tendremos más conocimiento para tratarlos.

### Plantillas

* PLANTILLA PARA INFORMAR DE UNA INCIDENCIA:

    **Título:** *Incidencia con xxxx - Funcionalidad: xxxx*
    
    **Descripción:**
    -Pasos a seguir para reproducir el bug (puede añadir más pasos):
    1.
    2.
    3.
    
    -Salida esperada y qué salida ha obtenido.
    
    -Información adicional.

* PLANTILLA PARA INFORMAR DE UNA INCIDENCIA DE DOCUMENTACIÓN:

    **Título:** *Incidencia de documentación - Sección de la documentación*
    
    **Descripción:** Especificar en qué parte tenemos que mejorar la documentación y cuales son las mejoras a aplicar.
    

## Gestión del código fuente
En este apartado trataremos la gestión del código fuente que ha tenido el equipo de desarrollo. Trataremos las distintas herramientas que utilizaremos para trabajar, cómo empleamos dichas herramientas de forma específica en nuestro proyecto y como hemos gestionado la organización en base a las funcionalidades que tenemos que implementar. Empezaremos hablando de las principales herramientas relacionadas con la gestión del código, además incluiremos una guía que seguirán todos los miembros del equipo para ir subiendo los distintos cambios al repositorio principal. Por último marcaremos los pasos para tratar un commit particular desde que se desarrolla la parte funcional hasta que está subida a la rama de trabajo (Usage Model).

### Herramientas y Software.
El proyecto Decide se desarrolla en base al lenguaje Python y gestionamos todo su código en la conocida herramienta GitHub. Este repositorio nos facilitará el desarrollo en base a su proyección en ramas, que nos servirá para tratar el código de forma clara y limpia, impidiendo conflictos de gestión entre miembros del equipo.

### Guía para el uso de git commit
Diseñaremos un formato estándar y de carácter propio para nuestro proyecto. Mantener una estructura formal y continua en el uso de commits es imprescindible para la implementación de cualquier producto software que requiera la intervención de un equipo de dasarrollo. Para ello hemos creado una plantilla con el fin de seguir una serie de pautas a la hora de realizar un commit por parte de cualquier miembro del equipo, atendiendo a las distintas posibilidades que nos ofrece dicho proceso.
Para comenzar, el comando utilizado es el que aporta la herramienta GitHub, git commit –m “{mensaje}”. Nos centraremos en el diseño del elemento “mensaje” para poder implantar la estructura anteriormente comentada. El patrón a seguir es el siguiente:

1. Type: Es el primer componente del mensaje. Indicará el tipo de cambio se realizará tras completar el commit. Este elemento lo componen una serie de etiquetas que se marcarán en mayúsculas, a ser así:

*  ADD: Indica que el commit aportará una nueva funcionalidad o parte de la misma, completando de forma continua el proyecto software.
*  REFACTOR: Indica que el commit servirá para refactorizar el código o bien para incluir alguna mejora que complete la funcionalidad.
*  DELETE: Indica que el commit eliminará contenido en el repositorio, ya sea por innecesaridad del mismo o por la variación en el plan de cambios durante el proceso de desarrollo.
*  TEST: Indica que el commit aportará pruebas para testear las distintas funciones que se han ido añadiendo a nuestro sistema Decide.

2. Subject: Es el segundo componente del mensaje. Se considera una descripción en lo que respecta al commit, indicando en pocas palabras el cambio realizado. Se permitirá un máximo de 100 caracteres (aproximadamente). Las mediciones en caracteres son orientativas, para seguir el esquema de forma más general, esto es, no se tomará por incorrecto un commit que supere dicho límite, intentando cumplir siempre con las medidas propuestas para el uso correcto de esta guía.

3. Content: Es el ultimo componente del mensaje y sólo se utilizará en caso necesario, puesto que los cambios sean significativos y se considere oportuno detallar de forma más completa que lo explicado en el “Subject”. Evidentemente se dejará a elección del propio miembro del equipo, con el fin de no generalizar la necesidad de completar el commit con este elemento. Se permitirá un máximo de 500 caracteres (aproximadamente).

A través de esta guía podremos seguir un esquema estructural que permitirá describir de forma concisa los cambios realizados por cada miembro del grupo, aportando una clase (Type), una descripción (Subject) y si es necesario un cuerpo (Content). Vamos a comprobar cómo quedaría con un ejemplo sencillo:

> git commit –m “Type: ADD; Subject: Se añade función de votación múltiple”

En este caso no ha sido necesario añadir el apartado “Content” puesto que directamente se han podido indicar los cambios con claridad en “Subject”.

### Usage Model
Nuestro equipo desarrollará tres funciones adicionales, o cambios, que harán del proyecto Decide una herramienta más cómoda, aportando distintas soluciones a la propuesta original. Para su desarrollo nos organizaremos de la siguiente manera. Los seis miembros del equipo formarán tres parejas de forma aleatoria (por sorteo), una para cada función a añadir. Gracias a GitHub, podemos crear tres nuevas ramas, una para cada subgrupo que utilizara cada una de las parejas en sus respectivos sistemas, optimizando la herramienta de repositorios.  Procederemos a clonar el repositorio original (git clone) y crear tres nuevas ramas con prefijo “guadalhorce” (nuestro nombre de equipo) seguido de un guion y un sufijo que definirá el cambio propuesto, a su vez, “guadalhorce-multiquestion”, “guadalhorce-preferences”, “guadalhorce-yesno”. Para ello utilizaremos el comando “git checkout –b <nombre>”. Ejemplo:
git checkout –b guadalhorce-multiquestion
Con las tres ramas creadas, y tras realizar un “git pull” para actualizar los distintos repositorios, comenzaría el proceso de desarrollo en el que cada subgrupo va implementando sus cambios. En el siguiente apartado “Gestión de la construcción e integración continua” detallaremos mejor como vamos implantando los cambios poco a poco y seguimos las reglas necesarias para una práctica correcta de la integración continua.
En el momento de hacer el commit, siguiendo la estructura explicada anteriormente, vamos a  ir construyendo el nuevo proyecto, pero antes de realizar “git push” se notificará al resto de compañeros que se realizarán cambios en el repositorio remoto. De esta forma conseguimos reducir el número de conflictos o incidencias internas de manera considerable. Optimizando el tiempo de trabajo y centrar el mayor tiempo posible a la implementación de las nuevas funcionalidades. 


## Gestión de la construcción e integración continua

En esta sección vamos a explicar los procesos, técnicas y herramientas para la gestión de la construcción e integración continua del proyecto. Para ellos hablaremos de tres partes, una sobre el proceso de integración continua que se usará, otra sobre las herramientas que se está usando para dar soporte al proceso, y por último se comentarán cuáles son los indicadores de calidad de los builds que se utilizarán para guiar el proceso.

Para explicar el proceso que seguiremos para garantizar la integración continua, es necesario describir primero la forma en la que el equipo se ha dividido el trabajo. El grupo, de seis integrantes, se ha dividido por parejas, las cuáles trabajarán cada una en una funcionalidad. Para poder trabajar paralelamente, se ha creado una rama _develop-guadalhorce_ a partir de la cuál se creará otra para cada funcionalidad: 
* _guadalhorce-multiquestion_
* _guadalhorce-yesno_
* _guadalhorce-preferences_

El proceso de integración continua que se usará será el siguiente:
1. Para comenzar con la integración, una de las ramas, en la que haya algún incremento funcional, será mergeada con la rama _develop-guadalhorce_ mediante un pull-request.
2. Las otras ramas actualizarán su código haciendo un merge de la rama _develop-guadalhorce_ a la suya propia, y corregirán posibles fallos o errores que se puedan dar.
3. Cuando se considere, que en alguna de las ramas hay un incremento funcional significativo, se realizará de nuevo un merge a la rama _develop-guadalhorce_, y el resto del equipo volverá a realizar lo anteriormente descrito en el paso 2.
4. Se seguirá este proceso de esquema paso 3-paso 2, para garantizar que el código quede completamente integrado.

De esta forma, se estará integrando el código continuamente. Además se estarán solucionando los problemas o incongruencias que puedan surgir, de forma que evitamos combinar distintos subsistemas de golpe y encontrarnos todos los problemas de integrarlos así. 

Cabe destacar que cada día, al menos una rama, debe ser mergeada con _develop-guadalhorce_, aunque existe la posibilidad de que esto no se dé algún dia, por razones como que el equipo considere que en ninguna de las ramas hay incrementos funcionales significativos.También se puede dar el escenario en el que en un mismo día se realicen más de un merge, según el equipo considere conveniente. Además será necesario que, aunque el código a mergear no pase las pruebas, y por lo tanto no se recomiende aceptar la pull-request, ésta se acepte, ya que de otra forma, sería imposible ir realizando esta integración continua.

_Herramientas:_
* _Trello_
* _Codacy_
* _Travis_
* _Github_
* _Heroku_

Estas herramientas serán usadas de la siguiente forma:

**Trello** será usado como la herramienta para la gestión del proyecto, lo que nos permitirá definir todas las tareas a realizar, asignarlas y llevar un control sobre su estado. Existen tres listas en las que se puede seguir el estado de cada tarea. Estas listas son: la lista de tareas, la lista de tareas en proceso y la lista de tareas hechas. Además, Se han definido dos tipos de tareas: las tareas de documentación y las tareas de desarrollo. En cuanto a las tareas de documentación cada miembro del equipo llevará a cabo una, aunque siempre estas serán supervisadas por el resto del equipo. En cuanto a las tareas de desarrollo, como se ha dicho anteriormente, cada una será llevada a cabo por una pareja de miembros del equipo.

**GitHub** será usado como repositorio, de forma que, como se ha mencionado anteriormente, mediante ramas, el equipo pueda tener todo el código en un mismo sitio y también pueda ir controlando los cambios que se han ido produciendo. También realizaremos el proceso de integración mediante esta herramienta y los pull-requests. Además, gracias a el uso de GitHub vamos a poder usar otras herramientas de gran ayuda, como son Travis o Codacy. Por último también haremos uso de esta herramienta para la gestión de incidencias, de forma que, a partir del tablero proporcionado por git, podamos crear issues e ir moviéndolas segun su estado. 

**Travis** controlará los builds, y que el código de las ramas pase todas las pruebas, de forma que no se creen dependencias, incongruencias, o haya segmentos de código repetido entre la rama específica y la rama principal (master). Cada vez que se haga un push de cualquiera de las ramas al repositorio, travis lanzará un build. Además, una vez hechos los cambios pertinentes a la rama y que se quieran mergear con el código, se dispondrá a solicitar la pull request a la rama con la que se quiera mergear, lo que también disparará un build en travis, el cuál estará disponible para que el jefe de proyecto lo vea y decida si aceptar o no la pull request en la rama _develop-guadalhorce_. Cabe destacar que no siempre será el jefe de proyecto el encargado de aceptar las pull requests, ya que cuando se considere necesario para seguir con el trabajo y el jefe de equipo no esté presente, podrá hacerlo cualquier otro miembro del equipo.

Para la integración de Travis con GitHub, necesitamos que nuestro proyecto contenga un archivo .yaml. En este archivo, se deben especificar las fases para el build. Estas fases son las que se muestran a continuación: 

    dist: xenial
    
    services:
      - postgresql
    addons:
      postgresql: "9.4"
    before_script:
      - echo $PATH
      - psql -U postgres -c "create user decide password 'decide'"
      - psql -U postgres -c "create database test_decide owner decide"
      - psql -U postgres -c "ALTER USER decide CREATEDB"
      - sudo apt-get update
      - wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
      - sudo dpkg -i google-chrome*.deb
      - sudo wget http://chromedriver.storage.googleapis.com/87.0.4280.87/chromedriver_linux64.zip
      - sudo unzip chromedriver_linux64.zip -d /home/travis/virtualenv/python3.6.7/bin/
      - bash -c "export CHROME_BIN=/home/travis/virtualenv/python3.6.7/bin/chromedriver"
    language: python
    python:
      - "3.6"
    install:
      - pip install -r requirements.txt
      - pip install codacy-coverage
      - pip install selenium
      - pip install webdriver-manager
    script:
      - cd decide
      - coverage run --branch --source=. ./manage.py test --keepdb --with-xunit
      - coverage xml
      - python-codacy-coverage -r coverage.xml

Para generar este fichero, nos hemos basado en el fichero de la asginatura, al que le hemos tenido que añadir algunos parámetros para la integración de travis con Selenium. Estos parámetros son:

    before_script:
      - echo $PATH
      - sudo apt-get update
      - wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
      - sudo dpkg -i google-chrome*.deb
      - sudo wget http://chromedriver.storage.googleapis.com/87.0.4280.87/chromedriver_linux64.zip
      - sudo unzip chromedriver_linux64.zip -d /home/travis/virtualenv/python3.6.7/bin/
      - bash -c "export CHROME_BIN=/home/travis/virtualenv/python3.6.7/bin/chromedriver"

    install:
      - pip install selenium
      - pip install webdriver-manager

Con esto, lo que hacemos es montar chromium y el driver para chromium en el entorno virtual que se levanta para los buils, además de instalar selenium.

Estas pruebas de selenium se lanzarán automáticamente una vez pasadas las pruebas unitarias.

Por otro lado, mientras que Travis corre las pruebas, **Codacy** controlará que nuestro nuevo código esté limpio y nos notificará posibles incidencias que se pueden dar.
Para integrar esta herramienta con travis, es necesario obtener en Codacy una Project API del repositorio, y en travis, editar las propiedades del build y añadir la variable de entorno como “CODACY_PROJECT_TOKEN”

**Heroku** es uno de los entornos de despliegue que vamos a usar para nuestra aplicación. Para integrarlo con travis de forma que se realize un despliegue automático al pasar las pruebas, es necesario realizar algunos cambios en el .yaml y añadir algunos ficheros.

El equipo se ha encontrado con un varios problemas la realizar estas configuraciones y considera que tienen importancia como para comentarlas en esta documentación.

Incialmente se supuso que valdría con añadir al fichero yml de travis las siguientes líneas:

    deploy:
      provider: heroku
      app: guadalhorce-heroku
      strategy: git
      apikey: $HEROKU_AUTH_TOKEN

    script:
      - cp travis_local_settings.py local_settings.p

Además de añadir algun archivo como el `Procfile`, y modificar otros como `requirements.txt` y `settings.py`.

Esto resultó en errores a la hora de correr los tests en travis. Tras estudiar por qué saltaban estos errores, se llegó a la siguiente solución:

_"Se guardan los archivos modificados para el correcto funcionamiento de Heroku como: settings.py y requirements.txt, y a parte, se guardan los archivos sin modificar con otro nombre: base_settings.py y base_requirements.txt de manera que antes de correr las pruebas en el build de travis, estos archivos con el nombre modificados, tomen el lugar de los archivos por defecto permitiendo así que las pruebas funcionen. Heroku tomará los archivos requirements.txt y settings.py de la rama. Esto se hace así porque en Heroku no tenemos control sobre qué archivos toma._
_Consideramos esta solución aceptable puesto que la rama master no deberá ser usada en local para desarrollo, y debe tener siempre una versión estable y funcional de la aplicación._
_Dejamos la rama develop-guadalhorce sin estos cambios, para que puedan correr los tests en local, para el futuro desarrollo de la aplicación."_

Esto está recogido en una de nuestras incidencias. Para tener más información sobre cómo hemos llegado a esta solución, puede consultarse en el siguiente [link](https://github.com/davtorcue/decide/issues/54) .

### Indicadores de calidad
En cuanto a los **indicadores de calidad de los builds**, comprobaremos que:

* No haya duplicaciones de código
* No haya variables ni métodos que no se usan
* La cobertura de los tests sea igual o mayor al 80%
* Que el código esté limpio
* sLoC

Para realizar todas estas comprobaciones usaremos la herramienta Codacy. Esta herrmienta nos indica:

* Los bloques de código duplicado, de forma que eliminaremos el número de líneas, lo que evitará que crezca la entropía en nuestro sistema y por consecuente, se haga más complejo innecesariamente. 
* Tanto las variables como los métodos que no se usan, lo que aprovecharemos para eliminarlos y así conseguir eliminar más líneas de código innecesarias y seguir disminuyendo la entropía en nuestro sistema.
* La cobertura de nuestros tests. Es importante que nuestros tests cubran la mayor parte del código posible, sobre todo en cuanto nuestros cambios de incrementos funcionales para así poder asegurar que se cumplen los requisitos funcionales, así como la estabilidad del código.
* La limpieza del código que vendrá dada por la cantidad de espacios en blanco que podemos encontrarnos, además de comentarios y cómo están hechos dichos comentarios, como por ejemplo, si están en una misma linea.
* El método sLoC, el cuál nos brindará información sobre la relación que existe entre las lineas de código fuente y los métodos, de forma que podemos medir el tamaño de cada clase. El sLoC deberá tener un valor aproximadamente igual o menor a 10 para así mostrar unas clases que no sean excesivamente complicadas.

Mediante estos indicadores, el equipo considera que se puede brindar un código de calidad.

## Gestión de liberaciones, despliegue y entregas

### Proceso de liberaciones

La liberación del proyecto se realizará cuando todos los módulos que se decidieron implementar estén implementados en la rama master del proyecto, es decir, esto será cuando se haya comprobado que todo lo desarrollado en develop-guadalhorce funciona correctamente. Para desplegar la aplicación usaremos Heroku como herramienta de despliegue.

Vamos a tener una licencia copyleft, es decir, GPL-Like. La elección de esta licencia es simple, en primer lugar, este proyecto es un trabajo para la asignatura Evolución y gestión de la configuración y por tanto, tiene fines educativos, por esto mismo es importante que nuestros compañeros y personas con cierto interés en django puedan mirar el proyecto y fijarse en cómo se realizarían algunas de estas actividades, no como manera de "copiarse" si no como manera de aprender o prepararse para posibles actividades o incluso para el examen. En nuestro caso son cambios no demasiado complicados pero que pueden servir para aprender un poco como funciona el framework. En último lugar, nuestro grupo concuerda más con la filosofía de las licencias copyleft y aún más viendo que estamos trabajando con decide, que de por sí es código libre.

### Proceso de despliegue

El despliegue de nuestra aplicación se realizará de tres formas distintas:

* En local, con un entorno virtual para los requerimientos necesarios para la ejecución y para conseguir implementar los cambios que se iban realizando en el proyecto (Esto se puede ver con más detalle en entorno de desarrollo).
* En remoto con Docker.
* En remoto con Heroku.

Para el despliegue en **Docker**, lo primero a hacer es crear una imagen actualizada de nuestro sistema. Para esto, usamos de base el fichero `Dockerfile` de la asignatura. A continuación mostramos el fichero resultante:
   
    from python:3.7-alpine

    RUN apk add --no-cache git postgresql-dev gcc libc-dev
    RUN apk add --no-cache gcc g++ make libffi-dev python3-dev build-base

    RUN pip install gunicorn
    RUN pip install psycopg2
    RUN pip install ipdb
    RUN pip install ipython

    WORKDIR /app

    RUN git clone https://github.com/davtorcue/decide.git .
    RUN pip install -r requirements.txt

    WORKDIR /app/decide

    # local settings.py
    ADD docker-settings.py /app/decide/local_settings.py

    RUN ./manage.py collectstatic

    #CMD ["gunicorn", "-w 5", "decide.wsgi", "--timeout=500", "-b 0.0.0.0:5000"]

En este fichero se ha cambiado la version de alpine ya que en el fichero original, se apuntaba a la última versión de postgres, pero realmente necesitamos la última versión del 2018, ya que es cuando se realizó la aplicación decide que usamos de base. Además también hemos modificado el repositorio del grupo, que es el que debemos utilizar para descargar nuestro código. La nueva imagen se crea con el comando: 

     docker build -t guadalhorce:v1 .

A continuación, levantamos el entorno con el comando:

    docker-compose up

y utillizando el fichero `docker-compose.yml`:

    version: '3.4'

    services:
      db:
        restart: always
        container_name: decide_db
        image: postgres:10.15-alpine
        volumes:
          - db:/var/lib/postgresql/data
        networks:
          - decide
        environment:
          - POSTGRES_PASSWORD=postgres
      web:
        restart: always
        container_name: decide_web
        image: guadalhorce:v1
        build: .
        command: ash -c "echo y | python manage.py makemigrations --merge && ./manage.py migrate && gunicorn -w 5 decide.wsgi --timeout=500 -b 0.0.0.0:5000"
        expose:
          - "5000"
        volumes:
          - static:/app/static
        depends_on:
          - db
        networks:
          - decide
      nginx:
        restart: always
        container_name: decide_nginx
        image: decide_nginx:latest
        build:
            context: .
            dockerfile: Dockerfile-nginx
        volumes:
          - static:/app/static
        ports:
          - "8000:80"
        depends_on:
          - web
        networks:
          - decide

    volumes:
      static:
        name: decide_static
      db:
        name: decide_db

    networks:
      decide:
        driver: bridge
        ipam:
         driver: default
         config:
           - subnet: 10.5.0.0/16

En el que se añadió la orden para ejecutar las migraciones del sistema, además de cambiar la imagen del contenedor _decide-web_, para que use la imagen desarrollada por el grupo.

Para lanzar la aplicación de Decide en **Heroku**, en primer lugar, se clona el repositorio de trabajo del equipo a una carpeta en local con un nombre adecuado. Esto se haría desde el terminal con la siguiente línea:

    git clone https://github.com/davtorcue/decide.git guadalhorceHeroku

A continuación, entramos en la carpeta que hemos creado, modificamos los archivos requirements.txt y settings.py y añadimos a la raíz de la carpeta el archivo Procfile. Las modificaciones específicas son:
Añadir el archivo Procfile con

    % prepara el repositorio para su despliegue. 
    release: sh -c 'cd decide && python manage.py migrate'
    % especifica el comando para lanzar Decide
    web: sh -c 'cd decide && gunicorn decide.wsgi --log-file -'

Añadir a settings.py situado en decide/decide:

    BASEURL = 'https://TU URL'
    ...
    APIS = {}
    ...
    import django_heroku
    django_heroku.settings(locals())

Y añadir al final del requirements.txt:

    django-heroku
    gunicorn

Una vez listos los archivos, creamos una aplicación en Heroku desde el terminal con el comando:

    heroku create "guadalhorce-heroku"

(Si no estamos logueados, deberemos dar nuestros credenciales)
Podemos entonces hacer un push a heroku con nuestros cambios , y pushearemos a heroku a través de:

    git push heroku master

Nuestra aplicación ya está lanzada, únicamente crearemos un super usuario que pueda acceder como admin a la aplicación escribiendo en la terminal:

    heroku run  -a YOUR APP NAME "sh -c 'cd decide && python manage.py createsuperuser'"

Con esto concluimos el despliegue en heroku, y podemos acceder a la aplicación desde la url que nos proporciona heroku, en nuestro caso: 
https://guadalhorce-heroku.herokuapp.com/admin/ 

### Proceso definido para las entregas

En nuestro caso solo existe una entrega, cuyo plazo es hasta el día 18 de Enero de 2021 a las 10:00 AM. Esta entrega corresponde al plazo de la Milestone 3 y está conformada por toda la documentación y el código del proyecto que tenemos en gitHub https://github.com/davtorcue/decide , el despliegue de la aplicación con heroku y, por último, la entrega en la plataforma de Enseñanza virtual de un formulario propuesto por el profesorado

### Política de nombrado e identificación de los entregables

Para la entrega de nuestro código realizaremos una release de la rama master a la que llamaremos: "decide-single-guadalhorce-cabina", si es necesario crear una versión nueva en un futuro usaremos el siguiente método de etiquetado:
- Se creará una nueva versión (ej: v2.0, v3.0, etc) en el caso de se añada más funcionalidades.
- Se creará una versión intermedia (ej: v1.1, v1.2) en el caso de solo arreglar algún bug que se encuentre o de añadir algún cambio menor respecto a las antiguas funcionalidades.

En cuanto a la entrega de código, en un principio el código se entregará en github pero si es necesario enviar el código por una plataforma como Enseñanza Virtual se hará un archivo zip con el nombre del milestone al que se ve a entregar y el nombre de la release. Ej: M3-decide-single-guadalhorce-cabina.

## Ejercicio de propuesta de cambio

El ejercicio de propuesta de cambio que nuestro equipo ha elegido es uno simple que se realizaría sobre la funcionalidad de preguntas de si/no. Esta propuesta es la siguiente: “Modificar la creación de preguntas de si/no para que se creen preguntas de si/no/no sé” 

Para ello se va a definir el conjunto de pasos a realizar para que se realice el cambio: 

1- Hacer una incidencia de cambio en GitHub según lo que dicta el documento de gestión de incidencias. 

2- Se hablaría en grupo sobre si se acepta, se aplaza o se rechaza la incidencia (En este caso se aceptaría por el hecho de estar en una defensa). Se modificaría la incidencia y añadir todas las etiquetas correspondientes, que en este caso serían: New, Accepted, Enhancement, Rol:All y una prioridad y, por último, se asignaría a los componentes del grupo.

3- En este caso podríamos crear una rama propia para la incidencia o seguir desde la rama que hemos estado usando para integración continua de guadalhorce-yesno. La rama se podría crear desde GitHub y no haría falta ningún comando, si se quiere utilizar un comando se haría:
    
    git branch <nombreDeLaRama>

O si queremos usar la rama ya existente, podemos ir a ella (siempre que tengamos el repositorio clonado) con:

    git switch guadalhorce-yesno

4- Colocamos la tarea en "In progress" en la tabla de incidencias y cambiaremos sus tags según en qué momento de desarrollo se encuentra (en este caso con la etiqueta "Started" por ejemplo.

5- Clonamos el repositorio si no lo teníamos clonado ya y entramos en la rama en la que vamos a hacer el cambio con:

     git switch <nombreDeLaRama>

6- Antes de implementar el cambio realizaremos un test para ese cambio y comprobaremos que dicho test no funciona sin la modificación, para ello usaremos el siguiente comando para correr las pruebas:

    ./manage.py test <Carpeta con los tests> 

7- Realizamos el cambio, en este caso particular hay que cambiar el “@receiver” que crea automáticamente la pregunta de si/no para que añada una tercera opción que sea “no se” y habría que modificar los métodos "clean" para la validación. Miraremos si el test que fallaba antes ahora funciona y nos ayudará a saber si el cambio es correcto. 

8- Se desplegará en local y se comprobará que el cambio que se ha realizado funciona, después se correrán todos los tests para verificar que funcionan. Para desplegar en local se usará el comando:

    ./manage.py runserver  ó ./manage.py runserver 0:8000 //Para los que usan máquina virtual sin interfaz

9- Actualizar el estado de la incidencia a “Fixed” y se pasarla al estado Done. 

10- Una vez que comprobamos que todo funciona en local, procederemos a hacer un pull request hacia la rama master y verificaremos que Travis y Codacy pasen las pruebas. Los comandos a utilizar son los siguientes:

    git status //Mirar los archivos que se han modificado
    git add <archivo> o git add -A //Para meter en el commit los archivos modificados
    git commit -m "mensaje" //Hacer el commit, hay que mirar que tengan el formato descrito en la gestión del código fuente
    git push 

11- Se pasará la incidencia a “verified” y se cerrará explicando su resolución, por último, se cerrará y se le vinculará la pull request. 

12- Una vez aceptado el pull request verificaremos que se lance un build en Travis que, a su vez, automáticamente lanzará el despliegue de la aplicación en heroku.

 
## Conclusiones y trabajo futuro

Durante la evolución del proyecto, el equipo ha comprendido la importancia que tiene conocer en profundidad las tecnologías empleadas en el desarrollo, pues son estas las herramientas con las que trabajarán los miembros del equipo y su habilidad con ellas. También ha aprendido que la que la coordinación con el resto de miembros del equipo es de vital importancia para evitar posibles problemas y malentendidos, o al menos minimizar su impacto al encontrarse en una fase temprana del desarrollo.

Como posible trabajo a futuro, el equipo ha implementado nuevas formas de crear votos y preguntas. La interfaz de cabina está bien desarrollada al igual que el envío de los votos, pero el sistema aún no es capaz de procesar la nueva forma de enviar estos votos a través de los arrays. Creemos que sería interesante implementar por completo estas nuevas funcionalidades, ya que ofrecería nuevas posibilidades para Decide y expandiría el abanico de usuarios que estarían interesados en usar esta aplicación.