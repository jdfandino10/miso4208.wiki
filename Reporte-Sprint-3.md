# Estrategia de pruebas y descripción
## Descripción apps y arquitectura
* **Habitica**

Habitica es un juego cuyo principal propósito es gamificar la vida real de sus usuarios para que así puedan cumplir sus objetivos.
Esta aplicación sigue la arquitectura de cliente-servidor, donde el servidor utiliza el framework Express.js corriendo en Node.js y el cliente está hecho con el framework Vue.js. El proyecto es Open Source, y cuenta con una guía muy detallada en donde se explica cómo se puede contribuir a su desarrollo.

* **Kouchat**

Nuestra aplicación bajo pruebas (AUT) es Kouchat, cuyo principal propósito es establecer un chat bajo una red de área local. Como se menciona en el repositorio del [código fuente del proyecto kouchat-android](https://github.com/blurpy/kouchat-android), la aplicación kouchat está desarrollada sobre Java, por lo cual debemos buscar herramientas que nos permitan realizar pruebas sobre aplicaciones Java en dispositivos Android.

* **MyExpenses**

MyExpenses es una aplicación móvil cuyo principal propósito ayudar a sus usuarios a manejar sus finanzas personales. Se trata de una aplicación Android nativa escrita en Java usando el Android SDK Version 27. El proyecto es Open Source y se ofrece bajo la licencia GPL v2.0

## Contexto de ejecución del proceso de pruebas

Contamos con 4,5 horas máquina y persona para ejecutar las pruebas, lo cual creemos es más que suficiente. Para esta aplicación, no contaremos con presupuesto monetario. Las pruebas se correrán en un Windows 10 con 4gb de RAM y un procesador intel core i5 @ 2.30GHz, y se harán sobre las apps que está en producción.

## Objetivos del proceso de pruebas

Nuestros principales objetivos son varios. Por un lado, queremos encontrar cambios en lo visual para ver si estos corresponden a cambios deseados o no. También queremos ver si ingresando datos generados aleatoriamente la aplicación sigue funcionando correctamente. Finalmente, queremos ver si la suite de pruebas que tiene cubre efectivamente varios de los casos de pruebas.

## Funcionalidades a probar

Queremos probar el sistema como tal, pero ninguna funcionalidad en específico.

## Tipos y niveles de pruebas a realizar

Por todo lo anterior, vamos a realizar pruebas tipo monkey test, visual regresion tests y mutation tests.

# Diseño herramienta
La herramienta Top Testing Tool permite a los usuarios o agentes externos correr pruebas sobre sus aplicaciones web y móviles de una manera clara y simple, solamente deben enviar los parámetros de las plataformas sobre las cuales quieren correr pruebas de la aplicación que se esté desarrollando, el sitio sobre el cual se realizarán las pruebas y especificar las pruebas que se desean correr. Top Testing Tool permite además integrar las pruebas con un sistema de control de versiones de pruebas externo para tener mayor mantenibilidad y control sobre las pruebas que se ejecutan en la herramienta, como también la generación de las mismas.

La arquitectura detallada definida para Top Testing Tool se muestra a continuación

![Arquitectura de solución](https://lh5.googleusercontent.com/D9D7SsMMvMQhJ2nF7xD4NeV6cVf1DyW1ZU4kNNmoDt5VKUMKDBYYLVrwopufp8MBvtgKs2Em34HWOzBOBoF0=w1920-h868)

De esta manera, el usuario tiene la capacidad de iniciar la ejecución de pruebas desde una aplicación web, así como también lo pueden hacer aplicaciones externas al comunicarse con Top Testing Tool desde una API REST.

El server se encarga de coordinar las solicitudes y encolar las pruebas a correr para que los workers se encarguen de la ejecución en paralelo. Cada uno de los workers tiene la capacidad de correr todos los tipos de pruebas, y dichos workers pueden estar corriendo en distintas máquinas para mayor eficiencia. Al finalizar la ejecución de cada worker, se envía un mensaje por correo electrónico al usuario para informarle los resultados del proceso de pruebas.

Cada worker también maneja un repositorio local de pruebas. Este se encarga de almacenar las pruebas que serán ejecutadas. Este repositorio es posible modificarlo a través del generador de pruebas o con un sistema de control de versiones externo, como por ejemplo Git. Esto, para permitir mayor flexibilidad y mantenibilidad sobre las pruebas que la herramienta debe ejecutar.

Así queda concluida la arquitectura de Top Testing Tool, que permitirá a las empresas de desarrollo de software automatizar su proceso de pruebas de aplicaciones web y móviles de una manera clara y simple!

# Funcionalidades herramienta

* **Headless testing**: La herramienta permite correr en paralelo especificaciones de headless testing utilizando Webdriver.io. El usuario puede especificar los navegadores y las dimensiones con las que quiere correr las pruebas (las cuales correrán en modo headless en paralelo para cada configuración). La herramienta le enviará un correo con los resultados. Los archivos de pruebas se toman a partir de un repositorio de github.

* **Random testing**: La herramienta es capaz de realizar pruebas aleatorias dados ciertos parámetros, tanto para web como para Android. Además, para el caso web, en este tipo de pruebas se generan datos de acuerdo a los campos que se encuentren para así probar más a fondo la página.

* **BDT**: La herramienta permite correr en paralelo especificaciones de BDT utilizando Webdriver.io. El usuario puede especificar los navegadores y las dimensiones con las que quiere correr las pruebas (las cuales correrán en modo headless en paralelo para cada configuración). La herramienta le enviará un correo con los resultados. Los archivos de pruebas se toman a partir de un repositorio de github.

* **Visual Regresion Testing**: El usuario puede especificar dos links (ej. link del proyecto en producción y link del proyecto en el servidor de pruebas) a partir de los cuales se le enviará un correo con una imagen donde se evidencie las diferencias que hay entre las dos.

* **Mutation testing**: El usuario puede especificar un repositorio de Github al cual le quiere hacer mutation testing. Para proyectos java se hace con Pitest, para android con MutAPK.
Para proyectos o archivos en JavaScript, se utiliza Stryker, este último recibe el link del repositorio donde yace el código fuente a mutar y el suite de pruebas de unidad que se desea evaluar a través de mutation testing. Además se especifica la ruta donde se encuentra cada uno de ellos. El repositorio debe tener en su raíz el archivo package.json actualizado con las dependencias de npm necesarias para ejecutar el código y sus respectivas pruebas.

# Demos

https://drive.google.com/file/d/1rejKHOtg18l0FWCpVb238w3BEHFbHaBY/view?usp=sharing



# Defectos encontrados

Después de realizar los tests en las aplicaciones, no encontramos ningún defecto nuevo en ellas.