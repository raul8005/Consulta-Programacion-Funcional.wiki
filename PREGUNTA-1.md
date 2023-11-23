                                                    *CONSULTA PROGRAMACION FUNCIONAL Y REACTIVA*

*Pregunta Nro. 1*

La finalidad de este código es implementar la regla de Simpson para aproximar la integral definida de una función en un intervalo dado

1. Primero se crea la función de Integración


Y, en código scala quedaría de la siguiente manera:

![image](https://github.com/raul8005/Consulta-Programacion-Funcional/assets/115649621/17da84ab-8d86-4c09-8f18-9730108fb91c)

Aquí definimos función llamada integración que toma tres parámetros: una función f que toma un valor Double y devuelve un valor Double, y dos valores Double, a y b. La función devuelve un valor Double, que es la aproximación de la integral definida de f en el intervalo (a,b).

Donde: 

*(b-a)*: representa la longitud del intervalo (a,b)
*f(a):* Este término representa el valor de la función en el extremo izquierdo del intervalo a.
*(4 * f((a+b)/2) * Se multiplica por 4 el valor de la función, se reemplazo x con su equivalente (a+b)/2 y se evalúa la función f(x) en los puntos a y b, respectivamente. 
*f(b):* Este término representa el valor de la función en el extremo izquierdo del intervalo b.

*(f(a) + (4 * f((a+b)/2)) + f(b)):* Esta es la suma 

Además tenemos:
 
*f:* una función que toma un valor Double y devuelve un valor Double.

*a:* el límite inferior del intervalo de integración.

*b:* el límite superior del intervalo de integración.




