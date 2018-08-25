# Descripción app y arquitectura

[MyExpenses](https://myexpenses.mobi) es una aplicación que ayuda a las personas a llevar la cuenta de sus finanzas personales. Se trata de una aplicación nativa de Android escrita en Java y usando como soporte el Android SDK y las librerías *open source* que se mencionan a continuación:
StickyListHeaders
 - Itext
 - MPAndroidChart
 - MaterialSeekBarPreference
 - Picasso
 - Caldroid
 - Icepick
 - Apache Commons Lang and CSV
 - Guava
 - dav4android

# Contexto de ejecución del proceso de pruebas

Las pruebas en esta segunda etapa son E2E (end-to-end) con el fin de automatizar las posibles interacciones del usuario con la aplicación. Para esto se usan herramientas automatizadas que permiten interactuar con la UI a través de una interfaz de código, lo cual nos permite implementar todo una vez y correrlo cuantas veces se considere necesario. A continuación se listan los recursos de tiempo destinados en esta etapa:

 - 2 horas persona (implementación de pruebas E2E)
 - 1 horas máquina (tiempo usado por la herramienta de pruebas E2E)

Las máquinas que se utilizaron fueron las siguientes:

### MacBook Pro Retina 2014 con las siguientes especificaciones técnicas:
 - macOS High Sierra 10.13.6
 - Procesador: 2.8 GHz Intel Core i7
 - RAM: 16 GB 1600 MHz DDR3
 - SSD: 256 GB

### Xiaomi Mi A1 con las siguientes especificaciones técnicas:
 - Android Oreo
 - Procesador: Qualcomm Snapdragon 625 2.0GHz octa-core Cortex A53 14nm FinFET
 - RAM: 4 GB
 - SSD: 64 GB

# Objetivos del proceso de pruebas

El objetivo de esta etapa es probar algunas funcionalidades de la aplicación de manera similar a como lo haría un usuario mediante la UI.

# Funcionalidades a probar
* Login:
  * Usuario inexistente
  * Usuario existente
* Tareas/habitos:
  * Añadir tarea diaria
  * Añadir tarea pendiente
  * Añadir hábito
  * Cumplir tarea diaria
  * Cumplir tarea pendiente
  * Cumplir habito
  * Buscar tareas/habitos
* Tienda:
  * Comprar recompensa

# Tipos y niveles de pruebas a realizar

Las pruebas se harán a nivel de integración y serán de tipo bottom up, iniciando con las pruebas de login para luego hacer flujo de login + añadir tarea y finalmente login + añadir tarea + cumplir tarea + comprar recompensa.
