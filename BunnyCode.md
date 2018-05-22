![bunny](https://user-images.githubusercontent.com/26826268/40385558-989442fe-5dcc-11e8-8317-562ee0de53f8.png)

BunnyCode es una herramienta que permite desarrollar el pensamiento lógico en niños desde temprana edad, ésto a través de la programación tangible, con la cual se pueden implementar simples programas de computador sin que el niño deba aprender toda la sintaxis de un lenguaje de programación.

## Componentes del sistema

![sistema](https://user-images.githubusercontent.com/26826268/40385974-0b809e88-5dce-11e8-8769-8baeac62cc60.PNG)

* ### Set de instrucciones

La programación tangible se desarrolla con Bunny Code gracias a la conexión secuencial de un set de instrucciones, el cual está implementado en forma de fichas plásticas que pueden ser conectadas entre si. Cada una de las fichas representa una instrucción, el inicio y el fin del algoritmo implementado. También se tienen fichas que representan distintos apartes de alguna historia o cuento infantil, que conectándose apropiadamente permiten escuchar la narración de dicha historia. A continuación se muestran las diferentes instrucciones con las que cuenta el sistema:

![set](https://user-images.githubusercontent.com/26826268/40385728-2f506bdc-5dcd-11e8-93c3-81b7fb57d53b.PNG)


* ### Módulo central

El set de instrucciones se conecta al modulo central, el cual se encarga de procesar las instrucciones y enviarlas al robot. En la siguiente imagen se observa un diagrama que indica los componentes del módulo y su conexión.

![mainboardchip](https://user-images.githubusercontent.com/26826268/40385727-2efd1ffe-5dcd-11e8-91e1-bd7e739fa168.PNG)

* ### Robot

El robot es el componente del sistema que se encarga de ejecutar el algoritmo implementado con el set de instrucciones. Como se observa en la siguiente imagen, el robot posee conectividad con el modulo central, motores para el movimiento, sensores de sonido, infrarrojo y luz, un sistema de linux embebido y un microcontrolador STM32F100.

![bunnyrobot](https://user-images.githubusercontent.com/26826268/40385726-2ea3e402-5dcd-11e8-9926-074ef6ded440.PNG)
