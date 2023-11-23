                                                    *CONSULTA PROGRAMACION FUNCIONAL Y REACTIVA*

*Pregunta Nro. 1*

1. Crear una función con nombre (integracion) que use el método de Simpson para calcular el valor aproximado de cualquier función . Se recomienda analizar lo siguiente:

¿El tipo de dato que devolverá la función integración?
* La función integración devolverá un valor numérico que será de tipo Double.

¿Cuáles son los parámetros que recibe la función?
La función va a recibir 3 parámetros que son: 
* "f" La función que se desea integrar y los límites inferior y superior de la integral definida "a" y "b".

La finalidad de este código es implementar la regla de Simpson para aproximar la integral definida de una función en un intervalo dado

Primero transformamos la siguiente función de Integral de Simpson 1/3 a scala.

![image](https://github.com/raul8005/Consulta-Programacion-Funcional/assets/115649621/cfbfea04-cfd9-48ba-a4f2-d4c11c728c06)

![image](https://github.com/raul8005/Consulta-Programacion-Funcional/assets/115649621/fa5d5be0-5650-4a9c-8fa0-320001d7a5f1)

Ahora definimos función llamada integración que toma tres parámetros: una función f que toma un valor Double y devuelve un valor Double, y dos valores Double, a y b. La función devuelve un valor Double, que es la aproximación de la integral definida de f en el intervalo (a,b).

Y, en código scala quedaría de la siguiente manera:

![image](https://github.com/raul8005/Consulta-Programacion-Funcional/assets/115649621/17da84ab-8d86-4c09-8f18-9730108fb91c)

Donde:
 
*f:* una función que toma un valor Double y devuelve un valor Double.

*a:* el límite inferior del intervalo de integración.

*b:* el límite superior del intervalo de integración.

*(b-a)*: representa la longitud del intervalo (a,b)

*f(a):* Este término representa el valor de la función en el extremo izquierdo del intervalo a.

*(4 * f((a+b)/2)* Se multiplica por 4 el valor de la función en el punto medio del intervalo.

*f(b):* Este término representa el valor de la función en el extremo izquierdo del intervalo b.

*(f(a) + (4 * f((a+b)/2)) + f(b) / 6):* Esta es la suma ponderada, a la cual se le va a multiplicar la escala de longitud del intervalo *(b-a)*, con lo cual nos dará la aproximación de la integral definida. 

En resumen, así quedaría la regla se Simpson 1/3 en scala:

![image](https://github.com/raul8005/Consulta-Programacion-Funcional/assets/115649621/8a8109fa-712c-4e9c-9833-ca11125679cc)





