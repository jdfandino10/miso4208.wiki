# Descripción app y arquitectura

Habitica es un juego cuyo principal propósito es gamificar la vida real de sus usuarios para que así puedan cumplir sus objetivos.
Esta aplicación sigue la arquitectura de cliente-servidor, donde el servidor utiliza el framework Express.js corriendo en Node.js y el cliente está hecho con el framework Vue.js. El proyecto es Open Source, y cuenta con una guía muy detallada en donde se explica cómo se puede contribuir a su desarrollo.

# Contexto de ejecución del proceso de pruebas

Para este proyecto estimamos que contamos con alrededor de 10 horas persona y 10 horas máquina, en donde las horas persona y máquina serán utilizadas en la implementación de las pruebas y la verificación de que corran correctamente. Planeamos correr la aplicación de manera local y hacer pruebas en dicho entorno (Máquina virtual linux, 2 gigas de RAM). No planeamos pagar recursos de pruebas en esta iteración.

# Objetivos del proceso de pruebas

Nuestro objetivo con estas pruebas es verificar la corrección de alguna funcionalidad de principio a fin.

# Funcionalidades a probar
* Login:
  * Usuario inexistente
  * Usuario existente
  * Crear usuario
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
