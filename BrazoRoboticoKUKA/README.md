# Brazo robótico KUKA controlado con joysticks, app y voz

Arduino UNO R4 WiFi · Bluetooth LE · MIT App Inventor · 5 servomotores (3 MG90S + 2 MG996R) · 3 joysticks HW-504 · Fuente ATX de 5 V

## Descripción

Se controla un brazo robótico KUKA impreso en 3D (Lozada Dynamics LDArmV2) de cinco servomotores con un **Arduino UNO R4 WiFi**. El brazo se puede mover de tres formas:

- **Joysticks físicos:** el joystick 1 mueve el hombro (S4) y la base (S5), el joystick 2 mueve el codo (S3) y la muñeca (S2), y el joystick 3 mueve la pinza (S1). El botón del joystick 2 regresa el brazo a la posición inicial.
- **Flechas en la app:** la app hecha en **MIT App Inventor** se conecta al Arduino por **Bluetooth LE**. Mientras una flecha está presionada el servo se mueve y al soltarla se detiene. Si se pierde la conexión, el brazo se detiene solo a los **400 ms**.
- **Voz continua:** se toca *HABLAR* una vez y se pueden decir varias órdenes seguidas («sube… baja… codo arriba…»); cada palabra se ejecuta al instante.

> **Importante:** los servos se alimentan con la fuente ATX de 5 V y los joysticks con los 5 V del Arduino. Los dos positivos **no** se unen, pero las tierras **sí** (GND común).

## Objetivos de aprendizaje

- Controlar varios servomotores con señales PWM y mantener cada uno dentro de límites seguros (hombro 55–125°).
- Leer joysticks analógicos y convertir su posición en velocidad, con zona muerta, para que el brazo no dé saltos.
- Comunicar el Arduino con una app de App Inventor por Bluetooth LE.
- Reconocer varias órdenes de voz seguidas sin volver a tocar el botón de hablar.
- Mostrar en la app y en el Monitor Serie los ángulos de cada servo.
- Alimentar los servos con una fuente ATX de forma estable.

## Material utilizado

- 1 Arduino UNO R4 WiFi
- 1 brazo Lozada Dynamics LDArmV2 (piezas impresas en 3D)
- 3 servomotores MG90S (pinza, muñeca y codo) y 2 MG996R (hombro y base)
- 3 joysticks HW-504
- 1 fuente ATX de computadora (5 V para los servos)
- 1 protoboard, 4 capacitores de 100 µF / 50 V y cables Dupont
- Teléfono Android con la app `Brazo_KUKA_Voz7`

Software: Arduino IDE 2 con las librerías `ArduinoBLE`, `Servo` y `EEPROM`, Monitor Serie a 115200 baudios y MIT App Inventor con la extensión BluetoothLE.

## Diagrama del circuito

<table>
  <tr>
    <td colspan="2" align="center"><img src="Diagrama/diagrama_conexiones.png" width="680"></td>
  </tr>
  <tr>
    <td align="center"><img src="Diagrama/brazo_terminado.jpg" width="300"></td>
    <td align="center"><img src="Diagrama/interior_caja.jpg" width="380"></td>
  </tr>
</table>

Arriba: diagrama de conexiones. Abajo: brazo armado y conexiones del Arduino dentro de la caja.

### Conexiones

| Elemento             | Pin del Arduino | Joystick que lo mueve     | Límite      |
|----------------------|-----------------|---------------------------|-------------|
| S1 Pinza (MG90S)     | D3              | Joystick 3, eje X (A5)    | 20–110°     |
| S2 Muñeca (MG90S)    | D5              | Joystick 2, eje X (A2)    | 10–170°     |
| S3 Codo (MG90S)      | D6              | Joystick 2, eje Y (A1)    | 10–170°     |
| S4 Hombro (MG996R)   | D9              | Joystick 1, eje Y (A3)    | **55–125°** |
| S5 Base (MG996R)     | D10             | Joystick 1, eje X (A4)    | 5–175°      |
| Botón del joystick 2 | A0              | Regresa el brazo a HOME   | —           |
| Fuente ATX           | +5 V / GND      | Alimenta solo los servos  | GND común   |

## Código

- [brazo_voz_ble.ino](Codigo/brazo_voz_ble/brazo_voz_ble.ino): joysticks, comandos por Bluetooth LE (voz, flechas y botones), límites de cada servo, tiempo límite de 400 ms y telemetría al Monitor Serie.
- [Brazo_KUKA_Voz7.aia](Codigo/AppInventor/Brazo_KUKA_Voz7.aia): proyecto de MIT App Inventor. El diseño de la pantalla y los bloques están en [Codigo/AppInventor](Codigo/AppInventor/).

## Video del funcionamiento

Se muestra el control con los tres joysticks, el control desde la app con flechas y con voz, las conexiones dentro de la caja, la fuente ATX y el Monitor Serie con los ángulos de cada servo.
- [Readme](Video/Readme.txt)
- [Ver video en YouTube](https://youtu.be/huKdQpSx9oQ)

## Resultados

<table>
  <tr>
    <td align="center"><img src="Diagrama/control_joysticks.jpg" width="300"><br><sub>Control con los joysticks</sub></td>
    <td align="center"><img src="Diagrama/control_app_voz.jpg" width="300"><br><sub>Control con la app (flechas y voz)</sub></td>
    <td align="center"><img src="Diagrama/monitor_serie_video.jpg" width="300"><br><sub>Monitor Serie con los ángulos</sub></td>
  </tr>
</table>

| Prueba                          | Resultado                                                         |
|---------------------------------|-------------------------------------------------------------------|
| Joystick 1 (hombro y base)      | Se mueven de forma suave y se detienen al soltar la palanca       |
| Joystick 2 (codo y muñeca)      | Responden sin mover el resto del brazo                            |
| Joystick 3 (pinza)              | Abre y cierra dentro de su límite                                 |
| Flechas de la app               | El servo se mueve mientras la flecha está presionada              |
| Voz continua                    | Obedece varias órdenes seguidas con un solo toque de HABLAR       |
| «codo arriba» (simulación)      | El codo va de 90° a 60° en 0.48 s sin mover lo demás              |
| Flecha del hombro (simulación)  | Se detiene en 125° y en 55°                                       |

- En el brazo real, «codo abajo» hacía subir el codo porque el servo está montado al revés; se corrigió cambiando el signo en el programa.
- Con todo el circuito conectado, los cinco servos funcionan correctamente con la fuente ATX.

## Problemas encontrados y solución

**Problema:** al calar los servos uno por uno, algunos a veces no funcionaban con la fuente ATX, pero sí funcionaban conectados a los 5 V del Arduino. Esto pasó con los MG90S (pinza, muñeca y codo). Los servos 4 y 5 (hombro y base, MG996R) no tuvieron problemas.

**Causa:** la fuente ATX es una fuente conmutada que necesita una **carga mínima** en la salida de 5 V (aprox. 0.5 a 1 A) para mantener el voltaje regulado.

- Un MG90S solo consume de 10 a 250 mA, así que la fuente casi no tiene carga, el voltaje se vuelve inestable y el servo no responde bien.
- Con el Arduino sí funciona, porque su regulador mantiene los 5 V estables aunque la corriente sea pequeña.
- Los MG996R consumen de 500 a 900 mA al moverse y el hombro sostiene el peso del brazo todo el tiempo, por eso la fuente sí se mantenía regulada con los servos 4 y 5.

**Solución:** nos reunimos un fin de semana para revisar el circuito completo. Al conectar todo como en el diagrama (los cinco servos en la fuente, los joysticks en el Arduino, GND común y capacitores), todo funcionó correctamente: con los cinco servos la fuente ya tiene la carga mínima y los 5 V se mantienen estables para todos.

<p align="center"><img src="Diagrama/reunion_fin_de_semana.jpg" width="520"><br><sub>Reunión de fin de semana para revisar el circuito completo</sub></p>

## Reporte

Reporte formal con introducción, objetivos, material, metodología, evidencia del circuito y del monitor serie, análisis de resultados, problemas encontrados y solución, conclusiones individuales y referencias.
[Reporte_Brazo_Robotico_KUKA.pdf](Reporte/Reporte_Brazo_Robotico_KUKA.pdf)

## Conclusiones

El brazo quedó controlado por joysticks, flechas y voz continua desde el teléfono. Usar el mismo mensaje `J` para las flechas permitió cambiar la app sin modificar el programa del Arduino, y el tiempo límite de 400 ms detiene el brazo si se pierde la conexión. La prueba en el brazo real fue necesaria porque mostró que el codo estaba invertido, algo que la simulación no podía detectar. También aprendimos que la fuente ATX necesita una carga mínima para regular sus 5 V: por eso un servo pequeño solo fallaba con la fuente y funcionaba con el Arduino, mientras que con todo el circuito conectado los cinco servos funcionan correctamente.
