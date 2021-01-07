# Decide-Guadalhorce-Cabina

* Grupo 2
* Curso escolar: 2020/2021
* Asignatura: Evolución y gestión de la configuración
* Milestone en el que se entrega la documentación: M3/M4

## Miembros del equipo: escala de 1 al 10 con el esfuerzo hecho en el proyecto
| Miembro del equipo |Esfuerzo |
| ------------- | :-------------: |
| Martínez Cabo, Antonio  | x  | x  | 
| Peñuela Ruíz, Jose  | x  | x  | 
| Perea Olías, Marta  | x  | x  |
| Recio Real, Manuel | x  | x  | 
| Rodríguez Llamas, Alonso  | x  | x  | 
| Toro Cuevas, David | x  | x  |

## Enlaces de interés:

# Documento del desarrollo
## Resumen ejecutivo
### Indicadores del proyecto
| Miembro del equipo | Horas | Commits | LoC| Test | Issues | Incremento |
| ------------- | :-------------: | :-------------: | :-------------: | :-------------: | :-------------: | :-------------: |
| Martínez Cabo, Antonio  | x  | x  | x  | x  | x  | x  |
| Peñuela Ruíz, Jose  | x  | x  | x  | x  | x  | x  |
| Perea Olías, Marta  | x  | x  | x  | x  | x  | x  |
| Recio Real, Manuel | x  | x  | x  | x  | x  | x  |
| Rodríguez Llamas, Alonso  | x  | x  | x  | x  | x  | x  |
| Toro Cuevas, David | x  | x  | x  | x  | x  | x  |
| **TOTAL** | x  | x  | x  | x  | x  | x  |

### Integración con otros equipos
Se trata de un proyecto de un solo equipo, no hay integración con otros grupos.

## Descripción del sistema

Los principales cambios que se plantean para el proyecto son:
- Añadir una interfaz de Sí/No
- Añadir una interfaz de varias preguntas en una misma votación
- Añadir una interfaz de votación por preferencia
- Implementar un cliente para móvil

### Añadir una interfaz de Sí/No.
Para llevar a cabo esta funcionalidad planteamos añadir una opción en las preguntas para hacerlas de este tipo. Lo que implicaría hacer una pregunta de este tipo sería la imposibilidad de añadir ninguna opción a la pregunta (puesto que consideramos que añadir más opciones a una pregunta de sí o no es algo con poco sentido), y que al guardar la pregunta se añadirán automáticamente dos opciones, una de sí y una de no.

### Añadir una interfaz de varias preguntas en una misma votación
Para llevar a cabo esta funcionalidad, se plantea

### Añadir una interfaz de votación por preferencia
Para realizar esta funcionalidad hemos planteado que en las votaciones se cojan las respuestas de todas las opciones puesto que éstas tendrán una numeración no menor de 1 y no mayor del número de opciones para representar la preferencia. Se planifican cambios en la manera de encriptar los datos de este tipo de votación para obtener el voto y en la manera de contar los votos puesto que no se contarán votos como tal si no los números de cada una de las opciones.

### Implementar un cliente para móvil
Esta es la funcionalidad que se plantea más complicada, sin embargo es aquella en la que el equipo trabajará al completo en ella.

## Visión global del proceso de desarrollo

## Entorno de desarrollo

En esta sección, se realizará una descripción del entorno de desarrollo que los diferentes miembros del equipo hemos escogido con el fin de facilitar el desempeño y la comunicación entre nosotros. Este entorno no dependerá del uso de una máquina virtual desde Windows o del propio sistema operativo de Ubuntu. Una vez aclarado este aspecto, se explicará en que se basa nuestro entorno, y en cuales son los pasos necesarios a realizar para que cualquiera persona que lo necesite pueda preparar su equipo para empezar a desarrollar en este proyecto.

El entorno de desarrollo elegido se centrará en Django y cada miembro desarrollará las diferentes funcionalidades de forma local, actualizando con sus implementaciones el repositorio alojado en la herramienta de gestión de código fuente GitHub.

Ahora sí podemos comenzar con la preparación del entorno de desarrollo. Para ello, el primer paso será clonar el repositorio de trabajo desde un terminal, en nuestro caso:

    git clone https://github.com/davtorcue/decide.git

(Cabe mencionar que antes de comenzar a trabajar, el usuario deberá navegar entre las diferentes ramas según su desempeño, pero esto se tratará en otro apartado)

A continuación, dentro de la carpeta clonada decide, crearemos un entorno virtual de python, a través del comando: 

    python3 -m venv guadalhorce 

Destacar que guadalhorce el nombre elegido para nuestro entorno virtual. El siguiente paso es indicar a python que se usará ese entorno para instalar todas las dependencias, esto se encuentra en un script situado dentro de guadalhorce, y se indicará a través de la siguiente línea de comando:

    source guadalhorce/bin/activate

Instalaremos los requisitos a través del archivo requirements.txt (el equipo ha preparado este documento con la versión adecuada de python para evitar errores en la instalación). La instalación se realizará ejecutando:

    pip install -r requirements.txt

Ya podemos configurar la base de datos, en este caso estamos empleando postgres (en el caso de no tener instalado postgres, se deberá ejecutar el comando "sudo apt install postgres”). En el caso de utilizar el subsistema de Ubuntu para Windows, debemos ejecutar un comando adicional que arranque el servicio, este es     sudo service postgresql start. Para crear la base de datos, entramos como usuario postgres en la terminal: 

    sudo su - postgres

Ya tenemos permisos para crear usuarios.

Siendo usuario de postgres, lanzaremos dos sentencias sql, que nos permitan crear primero un usuario, a través de la sentencia:
 
    psql -c “create user guadalhorce with password ‘guadalhorce’”
 
El usuario y la contraseña será el mismo para todos los miembros del equipo, para evitar así posibles olvidos para los diferentes usuarios.

La creación de la base de datos en sí es muy parecida al paso anterior, cambiando la sentencia sql por:
 
    psql -c “create database guadalhorcedb with owner guadalhorce”
 
De nuevo, el valor del nombre de la base de datos es común para todos. Ya podemos salir del usuario postgres “exit”.

Navegamos a la carpeta decide (decide/decide) y copiamos el archivo local_settings.example.py a otro archivo llamado local_settings.py (el archivo viene preparado para poder y desplegar la aplicación de forma local), si algún usuario quisiera lanzar la aplicación desde una dirección diferente, únicamente tendría que modificar el archivo local_settings.py (destacar que este archivo nunca subirá a ninguna de las ramas de GitHub, pues se tratan de configuraciones individuales que dependen de las preferencias de los miembros del equipo). Para copiar el archivo, ejecutamos:

    cp local_settings.example.py local_settings.py 

La edición del archivo, en caso de necesitarse, puede hacerse con cualquier de las herramientas de edición de texto de las que disponga. Se modificarán las URLs en la sección de APIS y la URL de la sección BASEURL.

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

Únicamente señalar que para un mejor desempeño de las tareas, todos los miembros del equipo hemos acordado utilizar Visual Studio Code, que facilita una interfaz de trabajo más cómoda e intuitiva que la terminal convencional, haciendo más eficiente el desempeño del trabajo.

## Gestión de incidencias

## Gestión del código fuente

## Gestión de la construcción e integración continua

## Gestión de liberaciones, despliegue y entregas

## Ejercicio de propuesta de cambio

## Conclusiones y trabajo futuro

