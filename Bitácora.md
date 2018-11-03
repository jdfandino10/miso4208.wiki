# Sprint 1
## Micro Sprint 1
* **[Habitica, 16/08/18]** Primeras pruebas exploratorias de la app. Se describió en qué consiste y se explicó la instalación. Luego la utilizamos a manera de prueba viendo qué funcionalidades tenía. A partir de la exploración también se agregaron unos comentarios. Finalmente, hicimos pruebas rápidas con Lighthouse.
* **[General, 18/08/18]** Creación bitácora. La hemos creado un poco tarde porque creímos que el documento de entrega en sí era la bitácora.
* **[General, 18/08/18]** Nuestra entrega del MS1 estuvo incompleta. Creímos que la entrega era solamente el link al repo y lo demás era para ir adelantando (porque creíamos que algunas de las cosas que se pedían iban a ser explicadas más a fondo en los siguientes capítulos del libro/talleres, pues la descripción del Sprint 1 dice que tiene los primeros 3 capítulos y talleres como pre-requisitos). También se nos olvidó que además de foros hay Slack, por lo cual nos perdimos de información valiosa para dicha entrega.
* **[Habitica, 18/08/18]** Descripción de app y su arquitectura. Se explicó de qué trata la app y qué tecnologías utiliza.
* **[Habitica, 18/08/18]** Agregar objetivos de pruebas. Se describió que lo que buscamos es: 1. conocer mejor la app, 2. mejorar la experiencia de usuario, 3. agregar nuevas funcionalidades sin romper lo anterior.
## Micro Sprint 2
* **[Kouchat, 24/08/18]** Se implementan las pruebas E2E bajo el framework Espresso para algunas de las funcionalidades dadas por Kouchat.
* **[Kouchat, 23/08/18]** Se define la estrategia de pruebas y con ella el framework sobre el cuál se realizara la automatización: Espresso.
* **[Habitica, 23/08/18]** Decidimos que contamos con 10 horas persona y máquina para la implementación de las pruebas e2e.
* **[Habitica, 23/08/18]** Definimos las funcionalidades que vamos a probar. Al rededor de 10.
* **[Habitica, 23/08/18]** Concluimos que las pruebas iban a ser a nivel de integración y de tipo bottom up.
* **[Habitica, 23/08/18]** Describimos que realizaríamos las pruebas e2e con Cypress, corriendo en local Cypress para hacer pruebas sobre la página en producción de habitica.
## Cierre Sprint 1
* **[Proyecto, 30/08/18]** Tenemos dos ideas: una es tener una plataforma que sea un cronjob configurable para correr pruebas y que tenga un api que permita correrlas cuando se pida, y la otra es ofrecer cypress-as-a-service para que los usuarios puedan especificar una configuración de user-agents y resoluciones para correr sus tests en la nube y así no tener que instalar los distintos user-agents.
* **[Proyecto, 30/08/18]** Escogimos la idea de cypress-as-a-service
* **[Proyecto, 30/08/18]** Nos dimos cuenta que cypress no soporta firefox
# Sprint 2
## Micro Sprint 4
* **[Proyecto, 07/09/18]** Decidimos que vamos a integrar nuestra aplicación con gremlin JS para web.
## Micro Sprint 5
* **[Proyecto, 14/09/18]** Decidimos que vamos a integrar nuestra aplicación con Cucumber.
* **[Proyecto, 14/09/18]** Decidimos no usar front para concentrar nuestros esfuerzos en la plataforma que expondremos mediante APIs.
## Cierre Sprint 2
* **[Proyecto, 21/09/18]** Se actualizó la herramienta para soportar BDT y random testing en aplicaciones web. Se modificó la configuración del servidor para ajustarse más al esquema de RabbitMQ.

# Sprint 3
## Micro Sprint 7
* **[Proyecto, 22/09/18]** Debemos probar el esquema de RabbitMQ utilizado en paralelo en varios servidores.
* **[Proyecto, 22/09/18]** Debemos validar los demos antes de mostrarlos.
* **[Proyecto, 25/09/18]** Se empezó la idea de cómo implementar VRT en nuestra herramienta.

## Micro Sprint 8
* **[Proyecto, 4/10/18]** Se ideó la manera de cómo ingresar generación automática de datos a nuestras funcionalidades existentes.
* **[Proyecto, 5/08/18]** Decidimos utilizar Stryker como framework para ejecutar mutation testing.

## Cierre Sprint 3
* **[Proyecto, 11/10/18]** Se implementó VRT en nuestra herramienta de pruebas automáticas.
* **[Proyecto, 12/10/18]** Se implementó Mutation testing a través de stryker en nuestra herramienta.

# Sprint 4
## Micro Sprint 10
* **[Proyecto, 18/10/18]** Debemos mezclar BDT con generación de datos.
* **[Proyecto, 18/10/18]** Debemos mezclar VRT con E2E testing.
* **[Proyecto, 19/10/18]** Nos dimos cuenta que es necesario para poder grabar videos claros para los reportes la utilización de Cypress nuevamente en nuestra herramienta.

## Micro Sprint 11
* **[Proyecto, 25/10/18]** Se realizó el merge de los branches refactor y master que estaban separados desde el Sprint 3.
* **[Proyecto, 26/08/18]** Se empezó a buscar posibles soluciones sobre la implementación de usability testing.

## Cierre Sprint 4
* **[Proyecto, 31/10/18]** Se implementó mezcla BDT con generación de datos.
* **[Proyecto, 1/11/18]** Se implementó mezcla VRT con E2E testing.
* **[Proyecto, 2/11/18]** Se implementó usability testing.