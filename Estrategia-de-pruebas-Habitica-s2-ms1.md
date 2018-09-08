# Descripción app y arquitectura

Habitica es un juego cuyo principal propósito es gamificar la vida real de sus usuarios para que así puedan cumplir sus objetivos.
Esta aplicación sigue la arquitectura de cliente-servidor, donde el servidor utiliza el framework Express.js corriendo en Node.js y el cliente está hecho con el framework Vue.js. El proyecto es Open Source, y cuenta con una guía muy detallada en donde se explica cómo se puede contribuir a su desarrollo.

# Contexto de ejecución del proceso de pruebas

Contamos con 1,5 horas máquina y persona para ejecutar las pruebas, lo cual creemos es más que suficiente. Para esta aplicación, no contaremos con presupuesto monetario. Las pruebas se correrán en un dispositivo Android Mi A1 con Android Orero. Utilizaremos el comando `adb shell monkey` para correr las pruebas sobre el dispositivo.

# Objetivos del proceso de pruebas

Nuestro principal objetivo en esta prueba es encontrar defectos funcionales que puedan ocurrir al seguir flujos poco comunes. Es decir, la forma en la que pueda responder la aplicación al tener comportamiento aleatorio y de cierta forma "sin sentido" sobre la misma. Para esta etapa no nos interesa la cobertura ni que sea rápido.

# Funcionalidades a probar

Queremos probar el sistema como tal, pero ninguna funcionalidad en específico. Queremos ver si al realizar algún flujo de eventos que sea poco común (pero que de todas maneras sea posible para el usuario) el sistema se llega a romper. Para esto las pruebas consistirán en interacciones pseudo-aleatorias con la interfaz simulando un usuario realizando cosas "sin sentido" en la aplicación. 

# Tipos y niveles de pruebas a realizar

Para esta prueba realizaremos monkey testing sobre la aplicación. La taxonomía de este tipo de prueba se ve a continuación:
![Taxonomía monkey test](https://raw.githubusercontent.com/jdfandino10/miso4208/master/images/wiki/monkey.jpg)

*Imagen tomada de la presentacion [A Taxonomy of Testing Types](https://resources.sei.cmu.edu/asset_files/Webinar/2016_018_101_450425.pdf)*

El nivel de estas pruebas es de sistema, puesto que se probaran distintos flujos aleatorios para validar el comportamiento de la aplicación como un todo.
