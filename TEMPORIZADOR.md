# Descripción 
Con los conocimientos adquiridos en la práctica 1 y 2, el alumno desarrollará un temporizador de hasta 3 minutos en donde utilizaremos 3 displays de 7 segmentos, uno para los minutos y dos para los segundos.  Deberá tener tres botones push bottoms.  Uno de ellos es para pausar la cuenta, el otro para iniciar el temporizador o reiniciar la cuenta y el tercero es para precargar un valor de inicio de conteo.
# Objetivo 
Como objetivo se evaluaran los conocimientos de la practica 1 y 2. 
# Material
-Protoboard
![](https://github.com/andreamgr/Practica_Integradora1/blob/master/protoboard.jpg)
-PIC18F4550
![](https://github.com/andreamgr/Practica_Integradora1/blob/master/PIC18.jpg)
-Display 7 segmentos
![](https://github.com/andreamgr/Practica_Integradora1/blob/master/display.jpg)
-3 push buttom
![](https://github.com/andreamgr/Practica_Integradora1/blob/master/push.jpg)
# Desarrollo
1. Lo primero que hicimos fue tomar como base el código de la práctica pasada pues trabajaremos con retardos.
2. Declaramos los puertos que estaremos utilizando de entrada y de salida.
3. Inicializamos las variables, el valor inicial es de 180 ya que será un temporizador de 3 min.
4. Aquí en el _loop_ se lee cada uno de los botones dependiendo de lo que queramos ya sea inicio, pausa o precarga
5. En esta parte de _precarga_ se va reduciendo el valor de inicio "INIT_VALUE" y se guarda en "RESULT"
6. Aquí en _pausa_ lo que pasa es que limpia las variables y lee otra vez los botones.
7. En esta parte de _play_ se vuelve a llamar al valor inicial y se limpian las variables, nuevamente ve si hay alguna otra acción si no seguimos en en el mismo, en esta parte entra el reloj ya que mandamos llamar al _delay_ .
8. Aquí en _OP_ se imprimen los displays mediante la variable RESULT, aquí se mandan llamar SET_MINUTOS, SET_SEGUNDOSD y SET_SEGUNDOSU (cada display). 
9. En esta parte se muestran las salidas de cada número para los displays. 
10. Por último están los retardos que se utilizaron en la práctica pasada. 
11. En la siguiente imagen se muestra nuestra simulación en Proteus del temporizador.

# Preguntas y resultados
1.  ¿Cómo garantizas que los retardos son de aproximadamente 1 segundo? R= A través de una variable la cuál se encarga de realizar ese conteo, además de qué se toma a consideración 
2.  Presenta el diagrama de flujo del programa desarrollado 
# Video 
**https://www.youtube.com/watch?v=jLNOixNhobE**


