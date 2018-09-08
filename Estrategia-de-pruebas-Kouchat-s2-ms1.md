# Descripción app y arquitectura

Nuestra aplicación bajo pruebas (AUT) es Kouchat, cuyo principal propósito es establecer un chat bajo una red de área local. Como se menciona en el repositorio del [código fuente del proyecto kouchat-android](https://github.com/blurpy/kouchat-android), la aplicación kouchat está desarrollada sobre Java, por lo cual debemos buscar herramientas que nos permitan realizar pruebas sobre aplicaciones Java en dispositivos Android.

# Contexto de ejecución del proceso de pruebas

Se cuenta con 1.5 horas máquina y 1.5 horas hombre para ejecutar las pruebas, lo cual creemos es más que suficiente. Para esta aplicación, no contaremos con presupuesto monetario. Las pruebas se correrán en un Windows 10 con procesador Intel Core i7, 2.4GHz, emulando un Nexus 5X con API 28, sistema Operativo Android Oreo. El dispositivo emulado tiene 1.5GB de memoria RAM y 3.8GB de disco.  Utilizaremos el comando `adb shell monkey` para correr las pruebas sobre el dispositivo.

# Objetivos del proceso de pruebas

Nuestro principal objetivo en esta prueba es encontrar defectos funcionales que puedan ocurrir al seguir flujos poco comunes. No nos interesa la cobertura ni que sea rápido. Esto es fundamental, debido a que en las iteraciones de los sprints anteriores, para E2E testing y Headless testing, no se encontraron errores o bugs críticos en la aplicación debido a que el comportamiento esperado fue el percibido por la aplicación.

# Funcionalidades a probar

Queremos probar el sistema como tal, pero ninguna funcionalidad en específico. Queremos ver si al realizar algún flujo de eventos aleatorio, sin importar su probabilidad de ocurrencia en un usuario real la aplicación se muestra robusta sin problemas adicionales. 

# Tipos y niveles de pruebas a realizar

Para esta prueba realizaremos monkey testing sobre la aplicación. La taxonomía de este tipo de prueba se ve a continuación:
![Taxonomía monkey test](https://raw.githubusercontent.com/jdfandino10/miso4208/master/images/wiki/monkey.jpg)

*Imagen tomada de la presentacion [A Taxonomy of Testing Types](https://resources.sei.cmu.edu/asset_files/Webinar/2016_018_101_450425.pdf)*

El nivel de estas pruebas es de sistema, puesto que se probaran distintos flujos aleatorios para validar el comportamiento de la aplicación como un todo.
