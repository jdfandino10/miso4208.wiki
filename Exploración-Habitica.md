# Descripción

[Habitica](https://habitica.com) es un juego como ningún otro. Su principal motivación es ayudar al jugador a alcanzar sus objetivos de la vida real haciendo que éstos tengan valor en el juego y así gamificando la vida del jugador. Entre más objetivos cumpla el jugador, más avanza en el juego obteniendo premios como monedas y experiencia. Además, se puede jugar con amigos, para que, a medida que todos cumplen sus objetivos, puedan derrotar jefes y ganar aún más recompensas.

# Instalación

Queremos poder realizar pruebas en un entorno local. Gracias a que Habitica es un proyecto open source, cuenta con una [guía de instalación](http://habitica.wikia.com/wiki/Setting_up_Habitica_Locally_on_Linux) muy completa. Siguiendo los pasos al pie de la letra casi todo funcionó a la perfección. Solo hubo un inconveniente, en la sección "Review the Server Output" dice que hay que correr el servidor con el comando `npm start`, pero en mi máquina no funcionó ese comando. La alternativa que encontré fue utilizar `node ./website/server/index.js`.

<img src="/jdfandino10/miso4208/blob/master/images/wiki/habitica/instalacion.png?raw=true" alt="Screenshot instalacion" width="550">

*Lo más demorado fue descargar el repositorio con sus dependencias.*


<img src="/jdfandino10/miso4208/blob/master/images/wiki/habitica/local_habitica.png?raw=true" alt="Screenshot local" width="550">

*¡Habitica corriendo en localhost!*


<img src="/jdfandino10/miso4208/blob/master/images/wiki/habitica/personaje_local.png?raw=true" alt="Screenshot local personaje" width="550">

*Después de registrarme en local. Habitica utiliza MongoDB*
# Funcionalidades

Aunque parece un concepto sencillo, cuenta con una multitud de opciones y funcionalidades para brindarle la mejor experiencia a sus usuarios. Las que pudimos identificar son:
* Registrar un usuario
* Personalizar un avatar
* Personalizar los objetivos
* Crear hábitos, dailies y TO-DO's, y registrar el progreso en ellos
* Comprar recompensas
* Crear un grupo
* Invitar usuarios al grupo
* Chatear en la taberna
* Crear desafíos
* Buscar desafíos
* Buscar y unirse a hermandades
* Completar misiones

# Errores/Bugs/Comentarios

Después de haber creado mi personaje y haber empezado a realizar mis logros ganando experiencia no he encontrado errores que hayan dañado o hecho inconsistente la información de la aplicación. Lo que sí encontré fueron dos casos curiosos, uno relacionado al lenguaje y otro a la visibilidad del texto. A continuación se ven imágenes de estos casos.

<img src="/jdfandino10/miso4208/blob/master/images/wiki/habitica/error_1.jpg?raw=true" alt="Screenshot error lenguaje" width="550">

*Un pedazo de texto está en inglés, siendo que todo lo demás está en español.*


<img src="/jdfandino10/miso4208/blob/master/images/wiki/habitica/Inkedtexto_sobre_texto_LI.jpg?raw=true" alt="Screenshot error visibilidad del texto" width="550">

*El texto de abajo se sobre lapa haciendo que no se pueda leer.*

También corrimos pruebas con Lighthouse, y éstos son los resultados:

<img src="/jdfandino10/miso4208/blob/master/images/wiki/habitica/prueba_lighthouse.png?raw=true" alt="Resultados lighthouse" width="550">

*Se observa que la app tiene buen puntaje en accesibilidad, buenas prácticas y SEO, pero no tanto en desempeño ni progressive web app.*

