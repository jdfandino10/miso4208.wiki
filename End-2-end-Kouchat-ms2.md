# Descripción

Para hacer las pruebas E2E en nuestra App bajo pruebas Kouchat utilizamos la API espresso, mantenida por developers.android. Las pruebas que desarrollamos se pueden ver en [MainChatWindow.java](https://github.com/jdfandino10/miso4208/blob/master/MS2/kouchat/MainChatWindow.java). Se probaron funcionalidades básicas que se pueden ejcutar desde la pantalla principal, que es el chat general.

# Resultados

Las pruebas se ejecutaron correctamente, sin embargo debido a la poca especificación de id's de los views o elementos de los xml que especifican la GUI de la aplicación, las pruebas a ejecutar suelen ser difíciles de implementar, e incluso más difícil de mantener, ya que algunos "Locators" están basados en el contenido de los controles.
![Ejecución de pruebas kouchat](https://github.com/jdfandino10/miso4208/blob/master/MS2/kouchat/tests_e2e_kouchat.png)

Por eso mismo, el espacio de pruebas que se tuvo en cuenta fue algo reducido, ya que la sintaxis de espresso es algo estricta a diferencia de otras herramientas de automatización E2E, que permiten buscar elementos a partir de distintas propiedades, dándoles mayor flexibilidad en la búsqueda.

# Conclusión

Hay que tener en cuenta cuál framework de pruebas se va a ejecutar antes de empezar a desarrollar la aplicación, ya que muchas veces el framework pone restricciones sobre el diseño de la aplicación que puede llegar a ser difícil de cumplir una vez el proyecto se encuentre bastante avanzado, como es en este caso. Kouchat afortunadamente ya tiene un framework más flexible (Robotium) que permite tener locators compatibles con la aplicación bajo pruebas (AUT).