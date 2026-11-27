# Problemas encontrados y solución

[← Regresar al trabajo final](../Readme.md)

**Problema:** al calar los servos uno por uno, algunos a veces no funcionaban con la fuente ATX, pero sí funcionaban conectados a los 5 V del Arduino. Esto pasó con los MG90S (pinza, muñeca y codo). Los servos 4 y 5 (hombro y base, MG996R) no tuvieron problemas.

**Causa:** la fuente ATX es una fuente conmutada que necesita una **carga mínima** en la salida de 5 V (aprox. 0.5 a 1 A) para mantener el voltaje regulado.

- Un MG90S solo consume de 10 a 250 mA, así que la fuente casi no tiene carga, el voltaje se vuelve inestable y el servo no responde bien.
- Con el Arduino sí funciona, porque su regulador mantiene los 5 V estables aunque la corriente sea pequeña.
- Los MG996R consumen de 500 a 900 mA al moverse y el hombro sostiene el peso del brazo todo el tiempo, por eso la fuente sí se mantenía regulada con los servos 4 y 5.

**Solución:** nos reunimos un fin de semana para revisar el circuito completo. Al conectar todo como en el diagrama (los cinco servos en la fuente, los joysticks en el Arduino, GND común y capacitores), todo funcionó correctamente: con los cinco servos la fuente ya tiene la carga mínima y los 5 V se mantienen estables para todos.

<p align="center"><img src="../Diagrama/reunion_fin_de_semana.jpg" width="520"><br><sub>Reunión de fin de semana para revisar el circuito completo</sub></p>

La explicación completa está en la sección 7 del [reporte](../Reporte/Reporte_Brazo_Robotico_KUKA.pdf).
