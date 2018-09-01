# Arquitectura de Proyecto
La herramienta <Nombre proyecto> permite a los usuarios o agentes externos correr pruebas sobre sus aplicaciones web y móviles de una manera clara y simple, solamente deben enviar los parámetros de las plataformas sobre las cuales quieren correr pruebas de la aplicación que se esté desarrollando, el sitio sobre el cual se realizarán las pruebas y especificar las pruebas que se desean correr. <Nombre proyecto> permite además integrar las pruebas con un sistema de control de versiones de pruebas externo para tener mayor mantenibilidad y control sobre las pruebas que se ejecutan en la herramienta, como también la generación de las mismas.

La arquitectura detallada definida para <Nombre proyecto> se muestra a continuación

![Arquitectura de solución](https://github.com/jdfandino10/miso4208/blob/master/images/wiki/proyecto/arquitecturapruebas.svg)

De esta manera, el usuario tiene la capacidad de iniciar la ejecución de pruebas desde una aplicación web, así como también lo pueden hacer aplicaciones externas al comunicarse con <Nombre proyecto> desde una API REST.

La aplicación web también permite al usuario interactuar con la creación de pruebas que se ejecutarán de manera automáticamente con una interfaz y lenguaje amigable para una persona.

El núcleo se encarga de coordinar todo: al llegar solicitudes de la aplicación web o de la API REST para ejecutar pruebas, carga las pruebas que están almacenadas en un repositorio local de la herramienta para ejecutarlas de modo automático usando el motor de pruebas designado para la aplicación bajo prueba. Al finalizar la ejecución, envía un mensaje por correo electrónico al usuario para que este esté informado de que su proceso de pruebas ha finalizado.

El motor de pruebas es el encargado finalmente de realizar el proceso de pruebas que el usuario demanda a partir de la aplicación web o la API REST.

El repositorio local de pruebas se encarga de almacenar las pruebas que serán ejecutadas por el motor. Este repositorio es posible modificarlo a través del generador de pruebas o con un sistema de control de versiones externo, como por ejemplo Git. Esto, para permitir mayor flexibilidad y mantenibilidad sobre las pruebas que la herramienta debe ejecutar.

Así queda concluida la arquitectura de <Nombre proyecto>, que permitirá a las empresas de desarrollo de software automatizar su proceso de pruebas de aplicaciones web y móviles de una manera clara y simple!

