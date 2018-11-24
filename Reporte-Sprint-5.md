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

Contamos con 10 horas máquina y persona para ejecutar las pruebas, lo cual creemos es más que suficiente. Para esta aplicación, no contaremos con presupuesto monetario. Las pruebas se correrán en un Windows 10 con 4gb de RAM y un procesador intel core i5 @ 2.30GHz, y se harán sobre las apps que está en producción. Se ejecutarán pruebas sobre apps diferentes a las establecidas para comprobar compatibilidad con otras AUT.

## Objetivos del proceso de pruebas

Nuestros objetivos para este Sprint son varios. Por una parte, queremos consolidar nuestra herramienta, a través de pruebas directas sobre las aplicaciones seleccionadas, estas son, Habitica, Kouchat y My Expenses.


Adicionalmente, queremos mejorar algunos aspectos que nos recomendaron durante nuestra clase presencial para una mejor experiencia del usuario.

## Funcionalidades a probar

Todas las funcionalidades sobre nuestra herramienta de automatización de pruebas y sobre las aplicaciones bajo prueba, AUT. Estas últimas a través de nuestra herramienta

## Tipos y niveles de pruebas a realizar

Por todo lo anterior, vamos a realizar pruebas tipo monkey test sobre Android, usability test para Web, Symian army (Monkey test en producción). Entre las mejoras, pruebas de regresión visual, Behavior driven testing, generación de datos.

# Diseño herramienta
La herramienta Top Testing Tool permite a los usuarios o agentes externos correr pruebas sobre sus aplicaciones web y móviles de una manera clara y simple, solamente deben enviar los parámetros de las plataformas sobre las cuales quieren correr pruebas de la aplicación que se esté desarrollando, el sitio sobre el cual se realizarán las pruebas y especificar las pruebas que se desean correr. Top Testing Tool permite además integrar las pruebas con un sistema de control de versiones de pruebas externo para tener mayor mantenibilidad y control sobre las pruebas que se ejecutan en la herramienta, como también la generación de las mismas.

La arquitectura detallada definida para Top Testing Tool se muestra a continuación

![Arquitectura de solución](https://lh5.googleusercontent.com/D9D7SsMMvMQhJ2nF7xD4NeV6cVf1DyW1ZU4kNNmoDt5VKUMKDBYYLVrwopufp8MBvtgKs2Em34HWOzBOBoF0=w1920-h868)

De esta manera, el usuario tiene la capacidad de iniciar la ejecución de pruebas desde una aplicación web, así como también lo pueden hacer aplicaciones externas al comunicarse con Top Testing Tool desde una API REST.

El server se encarga de coordinar las solicitudes y encolar las pruebas a correr para que los workers se encarguen de la ejecución en paralelo. Cada uno de los workers tiene la capacidad de correr todos los tipos de pruebas, y dichos workers pueden estar corriendo en distintas máquinas para mayor eficiencia. Al finalizar la ejecución de cada worker, se envía un mensaje por correo electrónico al usuario para informarle los resultados del proceso de pruebas.

Cada worker también maneja un repositorio local de pruebas. Este se encarga de almacenar las pruebas que serán ejecutadas. Este repositorio es posible modificarlo a través del generador de pruebas o con un sistema de control de versiones externo, como por ejemplo Git. Esto, para permitir mayor flexibilidad y mantenibilidad sobre las pruebas que la herramienta debe ejecutar.

Así queda concluida la arquitectura de Top Testing Tool, que permitirá a las empresas de desarrollo de software automatizar su proceso de pruebas de aplicaciones web y móviles de una manera clara y simple!

# Funcionalidades herramienta

En este sprint de consolidación de la herramienta, se enfocó en realizar ajustes de acuerdo a la retroalimentación dada durante la clase presencial del curso.

* **BDT+Generación de datos**: Ya con la implementación de BDT con generación de datos realizada en el Sprint 4, se procedió a realizar la mejora sugerida en la retroalimentación. Esta consiste en que dentro del reporte se muestre qué escenarios fueron generados para probar con nuestro BDT, que se anexa al final del mensaje. Adicionalmente, se realizó una mejora para tomar valores aleatorios dentro la base de datos inicial en lugar de valores fijos.

# Demos

## Web Behaviour Driven Testing
A continuación se muestra la mejora realizada para la combinación de BDT con generación de datos y envío de datos al correo:

(Requiere login uniandes) [Mejora BDT Generación de datos](https://uniandes-my.sharepoint.com/:v:/g/personal/jg_angel10_uniandes_edu_co/EZ_BeMGcoyBOkpzLCtEQ2-YB1FuG7zax8TToEXvIbJFUPg?e=jycsCi)


## Android Random Testing
Entre las pruebas sobre nuestras aplicaciones seleccionadas, tenemos random testing sobre Android:

(Requiere login uniandes) [Random android aplicado a My Expenses y Kouchat](https://uniandes-my.sharepoint.com/:v:/g/personal/jg_angel10_uniandes_edu_co/EY7z_42gTkpOnQ7EJfClfzQBI1WZrBZLQbizZ733W2M74Q?e=rgeY3h)



# Defectos encontrados

Después de realizar los tests en las aplicaciones, no encontramos ningún defecto nuevo en ellas.