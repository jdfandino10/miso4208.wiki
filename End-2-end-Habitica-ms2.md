# Descripción

Para hacer las pruebas de Habitica utilizamos el framework Cypress. Las pruebas que desarrollamos se pueden ver en [habitica_test.js](https://github.com/jdfandino10/miso4208/blob/master/MS2/habitica/cypress/integration/habitica_test.js). Éstas pruebas se realizaron en la aplicación de Habitica que se encuentra en producción.

# Resultados

Como se puede observar en el archivo, probamos 10 funcionalidades de la aplicación. En su mayoría de veces las pruebas corrían bien, en especial si se corría una a una, pero hubo varios casos donde daba error.

![Test con error](/jdfandino10/miso4208/blob/master/images/wiki/habitica/ms2/Captura%20de%20pantalla%20(63).png?raw=true)
_Se observa el test con error_

![Test sin error](/jdfandino10/miso4208/blob/master/images/wiki/habitica/ms2/Captura%20de%20pantalla%20(69).png?raw=true)
_Se observa el test sin error_

Este _flakiness_ se debió principalmente a que el estado de la aplicación podía cambiar con cada prueba, pues se estaba probando en el ambiente de producción. Es decir, al probar pasaba que nuestro usuario de pruebas ganaba experiencia, y en un punto subió de nivel causando que salieran modales que antes no salían. En otros casos se debieron a fallas de conexión, e incluso por la lentitud de la máquina al correr las pruebas.

# Conclusión

Para correr pruebas end-to-end de forma efectiva lo mejor es tener una máquina con la capacidad de correr la app en local a la vez que le corre las pruebas. De esta manera, se puede controlar mejor el ambiente en el cual se van a ejecutar las pruebas garantizando un estado predecible al correr las pruebas de manera que se reducen los _flakiness_ de manera considerable.