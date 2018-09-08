# Resultados Monkey Random Testing

A continuación se muestran algunos de los resultados obtenidos a partir de la ejecución de monkey testing que provee el adb de Android Studio.

A pesar de que en la fase de exploración y en la fase de E2E testing no se encontraron defectos notables en la aplicación debido a la simplicidad de la misma, con Random testing el escenario fue muy distinto. La aplicación falló dos veces de dos ejecuciones antes de 1000 acciones realizadas por el monkey, como lo muestran los siguientes mensajes arrojados por el monkey a través del shell del adb, con sus respectivas semillas

* System appears to have crashed at event 852 of 10000 using seed 1536576198065
* System appears to have crashed at event 923 of 10000 using seed 15365844095747

Adicionalmente, a continuación se muestra una de las ejecuciones del monkey gráficamente hasta la aparición del problema

![Monkey random testing Kouchat](https://github.com/jdfandino10/miso4208/blob/master/images/wiki/kouchat/s2ms1.gif)