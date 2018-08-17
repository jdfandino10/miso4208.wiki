# Descripción
Si creías que para hablar por chat necesitabas Internet, estabas muy equivocado. Kouchat es una aplicación que permite crear un chat dentro de una red LAN, sin necesidad de tener conexión a Internet global. Esta aplicación está soportada tanto en para dipositivos móviles Android como para computador de escritorio. Provee múltiples funcionalides extra para personalizar el chat, pero el funcionamiento principal funciona como cualquier otro, sólo que: Desconectado de Internet.

# Instalación
Para una instalación simple de la versión más estable, simplemente descargar la versión deseada desde [https://www.kouchat.net/downloads/](https://www.kouchat.net/downloads/). La versión para dispositivos móviles Android se descarga como un APK, que puede ser ejecutado desde el dispositivo. Tener en cuenta que en algunos dispositivos por cuestiones de seguridad, tienen bloqueados la ejecución de APK externos a los descargados desde Google Play, por lo cual para llevar a cabo la instalación se debe desactivar esta protección.

# Funcionalidades
La función principal de esta aplicación es servir como chat en una red LAN. Esto bajo condiciones que no requieran conexión a Internet, lo cual le da una ventaja frente a otras aplicaciones para chat, que generalmente requieren Internet.

Entre otras funcionalides tiene:
Configuración de colores de chat.
Desconexión temporal del chat.
Cambio de nombre de usuario.
Cambio de nombre de chat global.
Entre otras.

# Aplicación bajo prueba (AUT)
Como se menciona en el repositorio del [código fuente del proyecto kouchat-android](https://github.com/blurpy/kouchat-android), la aplicación kouchat está desarrollada sobre Java, por lo cual debemos buscar herramientas que nos permitan realizar pruebas sobre aplicaciones Java en dispositivos Android.

# Estrategia de pruebas
Como estrategia de pruebas, de acuerdo a lo fijado por el curso, se realizarán pruebas E2E Testing y Headless Testing, inicialmente E2E Testing. Se considera Robotium y Appium como herramientas viables para la automatización de pruebas.

