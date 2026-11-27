# TECNOLOGICO DE COSTA RICA

# FUNDAMENTOS DE COMPUTACION EN LA NUBE

## Laboratorio: Introducción a Git y GitHub

## Alumno: Ricardo J Calvo Vargas

## Entrega: Sábado 21 de Noviembre 2026

San José, Costa Rica - 2026
____________________________
<br>

**¿Que Es Git?**

Git es un sistema de control de versiones distribuido. Es una herramienta que instalas en tu computadora y que registra los cambios que haces en tus archivos (normalmente código) a lo largo del tiempo. Te permite volver a versiones anteriores, trabajar en ramas paralelas (branches) y fusionar cambios. Funciona de forma local, sin necesidad de internet.

*Comprobación de que git fue instalado correctamente, configuración de usuario y correo electrónico*

![Foto](Imagenes/Comprobacion_git_setup.png)

**¿Qué es Github?**

GitHub es una plataforma web que aloja repositorios de Git en la nube. Está construida sobre Git, pero añade servicios para colaborar: guardar tu código en línea, revisar cambios de otros, discutir problemas y compartir proyectos.

**¿Cuál es la diferencia entre Git y Github?**

**Git:**
* Software de control de versiones
* Funciona en tu computadora (local).
* Creado por Linus Torvalds (2005).
* No necesita internet, salvo para sincronizar.
* Uso principal: Registrar y gestionar el historial de cambios.
* Interfaz: Línea de comandos (o herramientas gráficas)

**Github:**
* Servicio en línea para alojar repositorios.
* Funciona en internet (la nube).
* Fundado en 2008; hoy pertenece a Microsoft.
* Si necesita internet.
* Uso principal: Colaborar, compartir y respaldar código.
Interfaz: Sitio web, además de apps y su CLI.

Funciones propias de Github:

    + Pull requests: proponer cambios y que otros los revisen antes de integrarlos.
    + Issues: seguimiento de errores y tareas.
    + Actions: automatización (pruebas, despliegues, etc.).
    + Fork: copiar el repositorio de otra persona a tu cuenta.
    + Perfiles y comunidad: portafolio público, estrellas, seguidores, etc.

**¿Qué es un repositorio?**

Un repositorio (o "repo") es una carpeta de tu proyecto que Git vigila y en la que guarda el historial completo de todos los cambios que haces.

<U>¿Que contiene un repositorio?</U>

* Tus archivos: el código, textos, imágenes o lo que contenga tu proyecto.
* El historial: una lista de "fotos" del proyecto (llamadas commits), cada una con un mensaje que describe qué cambió.
* Una carpeta oculta llamada .git: es donde Git guarda toda esa información. Normalmente no necesitas tocarla.

<U>Tipos de repositorio:</U>

* Local: vive en tu computadora. Es el que creas con git init.
* Remoto: vive en un servidor, como GitHub. Sirve de respaldo y para compartir o colaborar con otros.

**¿Para qué sirve configurar el nombre de usuario y correo electrónico de Git?**

Sirve para que Git sepa quién eres y pueda firmar cada cambio que guardas.

Cada vez que haces un commit (guardar una versión), Git registra quién lo hizo, junto con la fecha y el mensaje. Sin nombre ni correo configurados, Git no puede identificar al autor y, de hecho, te pedirá configurarlos antes de dejarte hacer tu primer commit.

<U>¿Por que se necesita esta información?</U>

* Historial claro: al revisar el historial con git log, ves quién hizo cada cambio. Es fundamental cuando trabajas en equipo.
* Atribución de tu trabajo: tus commits quedan marcados como tuyos.
* Vincular con GitHub: si el correo coincide con el de tu cuenta de GitHub, tus commits se asocian a tu perfil (aparece tu foto y nombre, y cuentan en tu gráfico de contribuciones).

## Creacion del primer depositorio

Inicialización de repositorio Git y comprobación de la inicialización del mismo.

![Foto](Imagenes/Inicializacion_depositorio_git.png)

**¿Qué significa inicializar un repositorio?**

Inicializar un repositorio significa decirle a Git: "empieza a vigilar esta carpeta y a guardar su historial". Se hace con el comando:

```
git init
```
Git crea dentro de la carpeta una subcarpeta oculta llamada .git. Ahí guarda toda la información del historial: las versiones, los mensajes, las ramas, etc. Tus archivos no se modifican ni se mueven.

Antes de git init, la carpeta es una carpeta normal. Después, es un repositorio.

**Mostrar estructura de archivos del proyecto**

![Foto](Imagenes/Estructura%20de%20archivos%20del%20proyecto.png)

**Función del archivo HTML**
El archivo contiene el título del proyecto y la identificación de mi persona como creadora del proyecto.  Explica que es Git, enlista las ventajas con un diseño de puntos conectados por una línea semejante al historial de commits de Git.  Finalmente conlleva un enlace a GitHub.

![Foto](Imagenes/Codigo%20index%20HTML%201.png)

![Foto](Imagenes/Codigo%20index%20HTML%202.png)

![Foto](Imagenes/Codigo%20index%20HTML%203.png)


# Primer commit y publicación en GitHub

**Actividades**

![Foto](Imagenes/Actividades%20en%20Git.png)

![Foto](Imagenes/Archivo%20index%20HTML%20en%20GitHub.png)


**¿Qué es un commit?**

Un commit es una "foto" del proyecto en un momento determinado. Cuando se hace un commit, Git guarda el estado de los archivos junto con un mensaje que describe qué cambió, quién lo hizo y cuándo.

**¿Qué es el staging area?**

El staging area (área de preparación) es una zona intermedia donde eliges qué cambios van a entrar en el próximo commit.

Piensa en una mudanza: primero decides qué cosas metes en la caja (staging), y luego cierras y etiquetas la caja (commit). Así puedes modificar cinco archivos pero guardar solo dos en el commit.

**¿Qué diferencia existe entre un repositorio local y uno remoto?**

<U>LOCAL</U>

* Se encuentra en el computador
* No necesita Internet.
* Sirve para trabajar y guardar versiones.


<U>REMOTO</U>

* Está en un servidor, por ejemplo GitHub.
* Si necesita internet.
* Sirve de respaldo, compartir y colaborar

Es como un documento en tu computadora frente a una copia del mismo documento en la nube. Haces los cambios en el local y luego los sincronizas con el remoto. Si tu computadora falla, la copia remota sigue ahí.

**¿Qué hace el comando git push?**

Git push envía los commits del repositorio local al remoto. Es el paso que "sube" tu trabajo a GitHub.

Importante: git push solo sube lo que ya está en un commit. Si hiciste cambios pero no los guardaste con git commit, no se suben.

Su opuesto es git pull, que descarga los cambios del remoto a tu computadora.

**¿Qué función cumple la rama main?**

Una rama es una línea de desarrollo independiente dentro del repositorio. La rama main es la rama principal: contiene la versión "oficial" y estable del proyecto.

Cuando quieres probar algo nuevo sin riesgo, creas otra rama (una ramificación del tronco), trabajas ahí y, si todo funciona, la fusionas de vuelta al tronco

Antes, el nombre por defecto era master. Hoy el estándar es main, y GitHub lo usa así.


**Explique qué es GitHub y para qué se utiliza**

GitHub es una plataforma web de alojamiento de código y colaboración en la nube construida sobre Git, el sistema de control de versiones distribuido más utilizado en el desarrollo de software.

Aunque muchas personas confunden ambos términos, la diferencia es clave: Git es la herramienta que corre en tu computadora para rastrear cambios en archivos y crear un historial de versiones, mientras que GitHub es el servicio en la nube (propiedad de Microsoft) que hospeda esos repositorios de forma centralizada y añade funciones de colaboración, revisión de código, gestión de tareas y automatización.

GitHub concentra gran parte del ciclo de vida del desarrollo de software moderno y del trabajo técnico colaborativo:

Respaldo y control de versiones en la nube: Alojas tus repositorios públicos o privados para tenerlos respaldados y accesibles desde cualquier equipo.

Trabajo colaborativo y ramas (Branches): Las ramas permiten crear líneas paralelas de desarrollo (por ejemplo, una rama para una nueva funcionalidad o corrección de errores) sin romper la rama principal (main).

Revisión de código mediante Pull Requests (PR): Cuando terminas un cambio en una rama, abres un Pull Request para proponer integrarlo a la rama principal. Otros desarrolladores (o un profesor o revisor) pueden comentar línea por línea, sugerir mejoras o aprobarlo antes de hacer merge (fusión).



