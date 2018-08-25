# Descripción app y arquitectura
Nuestra aplicación bajo pruebas (AUT) es Kouchat, cuyo principal propósito es establecer un chat bajo una red de área local. Como se menciona en el repositorio del [código fuente del proyecto kouchat-android](https://github.com/blurpy/kouchat-android), la aplicación kouchat está desarrollada sobre Java, por lo cual debemos buscar herramientas que nos permitan realizar pruebas sobre aplicaciones Java en dispositivos Android.

# Estrategia de pruebas
Para esta fase, se ejecutarán pruebas de integración E2E sobre nuestra aplicación Android, para probar partes funcionales de la aplicación bajo prueba. Esto de acuerdo a lo establecido para este microsprint y sprint.

# Contexto de ejecución del proceso de pruebas

Para llevar a cabo la ejecución de pruebas, se tomaron los recursos:

* 6 horas-persona
* 2 horas-máquina

En este proceso toca tener en cuenta que parte de las horas persona se dedicaron a la instalación de las herramientas E2E para móviles Android, y la curva de aprendizaje de estas herramientas. Las horas máquina fueron usadas para la validación de las pruebas automáticas.

El ambiente de desarrollo consistió en un computador personal
* ASUS X555L
* Intel Core i7 5500U
* 8GB RAM
* 1TB HDD
 
conectado a un dispositivo móvil

* Android  7.0
* MOTO G4
* 2GB RAM
* 16GB ROM

# Objetivos del proceso de pruebas

El objetivo principal de desarrollar este proceso de pruebas consiste en probar funcionalidades de la interfaz gráfica con la que interactúa el usuario. Las pruebas a desarrollar son tipo E2E, es decir que se prueban funcionalidades que ofrece la aplicación.

# Funcionalidades a probar

* Chat principal
  * Envío de mensaje general
  * Ingreso a menú
  * Navegación a configuración
  * Navegación a información de la app

* Configuración
  * Cambio de nombre (nickname)
