# Descripción

[Habitica](https://habitica.com) es un juego como ningún otro. Su principal motivación es ayudar al jugador a alcanzar sus objetivos de la vida real haciendo que éstos tengan valor en el juego y así gamificando la vida del jugador. Entre más objetivos cumpla el jugador, más avanza en el juego obteniendo premios como monedas y experiencia. Además, se puede jugar con amigos, para que, a medida que todos cumplen sus objetivos, puedan derrotar jefes y ganar aún más recompensas.

# Instalación

Queremos poder realizar pruebas en un entorno local. Gracias a que Habitica es un proyecto open source, cuenta con una [guía de instalación](http://habitica.wikia.com/wiki/Setting_up_Habitica_Locally_on_Linux) muy completa. Siguiendo los pasos al pie de la letra casi todo funcionó a la perfección. Solo hubo un inconveniente, en la sección "Review the Server Output" dice que hay que correr el servidor con el comando `npm start`, pero en mi máquina no funcionó ese comando. La alternativa que encontré fue utilizar `node ./website/server/index.js`.
-- TODO: add image

# Funcionalidades

# Errores/Bugs/Comentarios

Después de haber creado mi personaje y haber empezado a realizar mis logros ganando experiencia no he encontrado errores que hayan dañado o hecho inconsistente la información de la aplicación. Lo que sí encontré fueron dos casos curiosos, uno relacionado al lenguaje y otro a la visibilidad del texto. A continuación se ven imágenes de estos casos.

<img src="/jdfandino10/miso4208/blob/master/images/wiki/habitica/error_1.jpg?raw=true" alt="error_1.jpg" width="400">

*Un pedazo de texto está en inglés, siendo que todo lo demás está en español.*

