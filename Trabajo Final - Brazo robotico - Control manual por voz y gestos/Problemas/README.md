# Problemas encontrados y solución

[← Regresar al trabajo final](../Readme.md)

## Problema

Al momento de calar los servos uno por uno, notamos que algunos a veces no funcionaban cuando estaban conectados a la fuente ATX: no se movían o se movían de forma irregular. Pero al conectar ese mismo servo a los 5 V del Arduino, funcionaba correctamente. Esto pasó con los servos pequeños MG90S (S1 pinza, S2 muñeca y S3 codo). Al calar los servos 4 y 5 (hombro y base, MG996R) con la fuente no tuvimos ningún problema.

## Causa

La fuente ATX es una fuente conmutada diseñada para una computadora. Para mantener sus voltajes regulados necesita una **carga mínima**, sobre todo en la salida de 5 V; dependiendo del modelo, esa carga está entre 0.5 A y 1 A aproximadamente. Si se le conecta algo que consume muy poca corriente, el voltaje no se estabiliza y los 5 V pueden subir, bajar o tener mucho rizo. En una computadora esto no pasa porque la tarjeta madre siempre consume bastante.

| Servo  | En reposo | En movimiento | Bloqueado | Usado en                      |
|--------|-----------|---------------|-----------|-------------------------------|
| MG90S  | ≈ 10 mA   | 100 – 250 mA  | ≈ 700 mA  | S1 pinza, S2 muñeca, S3 codo  |
| MG996R | —         | 500 – 900 mA  | ≈ 2.5 A   | S4 hombro, S5 base            |

Con esto se explica lo que observamos:

- **Un MG90S solo con la fuente:** consume entre 10 y 250 mA, que está por debajo de la carga mínima. La fuente queda prácticamente sin carga, el voltaje se vuelve inestable y el servo no responde o se mueve de forma irregular.
- **El mismo MG90S con el Arduino:** los 5 V del Arduino vienen del USB a través de su regulador, que sí mantiene el voltaje estable aunque la corriente sea pequeña. Un solo MG90S consume poco, así que el Arduino lo puede alimentar sin problema (con los cinco servos ya no sería posible).
- **Los servos 4 y 5 con la fuente:** los MG996R consumen de 500 a 900 mA al moverse, lo que ya alcanza la carga mínima. Además, el hombro sostiene el peso de todo el brazo, por lo que consume corriente todo el tiempo aunque no se mueva. Por eso la fuente se mantenía regulada y estos servos no tuvieron problemas.

## Solución

Para resolverlo nos reunimos un fin de semana a revisar el circuito completo. Armamos todo como en el [diagrama de conexiones](../Diagrama/diagrama_conexiones.png): los cinco servos en los rieles de la fuente ATX, los joysticks con los 5 V del Arduino, las tierras unidas y los capacitores cerca de los servos. Al conectar todo al mismo tiempo, nos dimos cuenta de que todo funcionaba correctamente, incluidos los servos que antes fallaban.

<p align="center">
  <img src="../Diagrama/reunion_fin_de_semana.jpg" alt="Reunión de fin de semana para revisar el circuito completo" width="560">
  <br>
  <sub>Reunión de fin de semana: revisión del circuito completo con el Arduino, la protoboard, los joysticks y el brazo</sub>
</p>

Funciona porque, con los cinco servos conectados, la corriente total que pide el brazo (sobre todo el hombro sosteniendo el peso y la base) sí supera la carga mínima de la fuente, y entonces los 5 V se mantienen estables para todos los servos, incluidos los MG90S. Por eso el armado final quedó así: todos los servos alimentados por la fuente ATX con GND común, y el Arduino alimentando solo a los joysticks. Además, el programa conecta los servos uno por uno al arrancar para no provocar un pico de corriente.

**Recomendación:** si se necesita probar un servo pequeño solo con la fuente ATX, se puede poner una carga fija entre +5 V y GND (por ejemplo, una resistencia de potencia de 10 Ω y 5 W, ≈ 0.5 A) o hacer la prueba con los 5 V del Arduino. En cualquier caso, la tierra de la fuente siempre debe estar unida a la del Arduino.

Este tema también está en la sección 7 del [reporte](../Reporte/Reporte_Brazo_Robotico_KUKA.pdf).
