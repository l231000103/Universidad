# Trabajo Final: Brazo robótico - Control manual por voz y gestos

Arduino UNO R4 WiFi · Bluetooth LE · MIT App Inventor · 5 servomotores (3 MG90S + 2 MG996R) · 3 joysticks HW-504 · Fuente ATX de 5 V

<p align="center">
  <img src="Diagrama/brazo_terminado.jpg" alt="Brazo robótico armado" width="360">
</p>

## Descripción

El trabajo final de Sistemas Programables consiste en controlar un brazo robótico KUKA (Lozada Dynamics LDArmV2) impreso en 3D. Un Arduino UNO R4 WiFi controla cinco servomotores que mueven la base, el hombro, el codo, la muñeca y la pinza.

- **Control manual.** Tres joysticks físicos mueven las cinco articulaciones: el joystick 1 mueve el hombro y la base, el joystick 2 mueve el codo y la muñeca, y el joystick 3 mueve la pinza. El botón del joystick 2 regresa el brazo a la posición inicial.
- **Control desde el teléfono.** La app de MIT App Inventor envía órdenes por Bluetooth Low Energy (BLE). Las flechas mueven el hombro, la base, el codo y la muñeca mientras se mantienen presionadas. Si se pierde la conexión, el brazo se detiene solo a los 400 ms.
- **Voz y gestos.** Al tocar **HABLAR** una vez se pueden decir varias órdenes seguidas, como «codo arriba», «abre» o «alto». El brazo también hace gestos programados con órdenes como «hola» (sube y baja el brazo tres veces) y «beso».

## Objetivos

- Controlar cinco servomotores dentro del recorrido definido para cada articulación.
- Convertir los movimientos de los joysticks en ajustes graduales de velocidad.
- Comunicar el Arduino con la aplicación por Bluetooth LE para recibir órdenes de voz y de las flechas.
- Ejecutar movimientos de una sola articulación y gestos que coordinan varias articulaciones.
- Mostrar los ángulos que calcula el programa en la aplicación y en el Monitor Serie.

## Herramientas y material utilizado

- Arduino UNO R4 WiFi y Arduino IDE 2 con las librerías `Servo`, `ArduinoBLE` y `EEPROM`.
- Brazo Lozada Dynamics LDArmV2 impreso en 3D.
- Tres servomotores MG90S, dos MG996R y tres joysticks HW-504.
- Fuente ATX de 5 V, protoboard, cables Dupont y cuatro capacitores de 100 µF.
- Teléfono Android y MIT App Inventor con la extensión BluetoothLE.

## Diagrama

En el montaje, la fuente ATX de 5 V alimenta los servomotores y el Arduino alimenta los joysticks. Ambos circuitos comparten GND.

<p align="center">
  <img src="Diagrama/diagrama_conexiones.png" alt="Diagrama de conexiones del brazo robótico" width="680">
</p>

| Articulación | Pin del servo | Joystick y entrada | Recorrido |
| --- | --- | --- | --- |
| S1 · Pinza (MG90S) | D3 | Joystick 3, eje X (A5) | 20° a 110° |
| S2 · Muñeca (MG90S) | D5 | Joystick 2, eje X (A2) | 10° a 170° |
| S3 · Codo (MG90S) | D6 | Joystick 2, eje Y (A1) | 10° a 170° |
| S4 · Hombro (MG996R) | D9 | Joystick 1, eje Y (A3) | 55° a 125° |
| S5 · Base (MG996R) | D10 | Joystick 1, eje X (A4) | 5° a 175° |

El botón del joystick 2 se conecta a A0 y activa la posición inicial (`HOME`).

<table>
  <tr>
    <td align="center"><img src="Diagrama/interior_caja.jpg" width="300"><br><sub>Arduino, protoboard y cableado dentro de la caja</sub></td>
    <td align="center"><img src="Diagrama/fuente_atx.jpg" width="300"><br><sub>Fuente ATX debajo del tablero</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="Diagrama/armado_circuito.jpg" width="300"><br><sub>Armado del circuito</sub></td>
    <td align="center"><img src="Diagrama/brazo_con_pieza.jpg" width="170"><br><sub>Brazo con una pieza para recoger</sub></td>
  </tr>
</table>

## Código

El programa de Arduino lee los joysticks, procesa los mensajes BLE y aplica los límites de cada articulación. Si la app deja de enviar mensajes de las flechas durante 400 ms, el programa cancela esa entrada. Los ángulos también se muestran en el Monitor Serie a 115200 baudios.

- [Ver código Arduino](Codigo/brazo_voz_ble/brazo_voz_ble.ino)
- [Ver proyecto editable de App Inventor (.aia)](Codigo/AppInventor/Brazo_KUKA_Voz7.aia)
- [Ver diseño y bloques de la aplicación](Codigo/AppInventor/)

<p align="center">
  <img src="Codigo/AppInventor/Diseno_App_Brazo.png" alt="Pantalla de la app y árbol de componentes" width="520">
  <br>
  <sub>Pantalla de la app Brazo_KUKA_Voz7 en MIT App Inventor</sub>
</p>

## Reporte

El reporte describe el montaje, los comandos de la app, las pruebas físicas y de simulación, el problema con la alimentación y las conclusiones individuales.

[Ver reporte final del brazo robótico (PDF)](Reporte/Reporte_Brazo_Robotico_KUKA.pdf)

## Resultados

En el brazo armado se comprobó el movimiento de las cinco articulaciones con los joysticks, el control mediante las flechas y la ejecución de varias órdenes de voz seguidas. Durante la prueba se registraron en el Monitor Serie los ángulos que reporta el programa.

<table>
  <tr>
    <td align="center"><img src="Diagrama/control_joysticks.jpg" width="300"><br><sub>Control con los joysticks</sub></td>
    <td align="center"><img src="Diagrama/control_app_voz.jpg" width="300"><br><sub>Control con la app (flechas y voz)</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="Diagrama/monitor_serie_video.jpg" width="300"><br><sub>Monitor Serie durante la demostración</sub></td>
    <td align="center"><img src="Diagrama/monitor_serie.png" width="200"><br><sub>Monitor Serie (versión anterior del programa)</sub></td>
  </tr>
</table>

En la simulación, la orden «codo arriba» movió el codo de 90° a 60° en 0.48 s. También se comprobó que las flechas del hombro respetaron los límites de 55° y 125°.

<p align="center">
  <img src="Diagrama/monitor_serie_simulacion.png" alt="Monitor Serie de la simulación" width="520">
  <br>
  <sub>Monitor Serie de la simulación del programa final</sub>
</p>

<p align="center">
  <img src="Diagrama/graficas_resultados.png" alt="Gráficas de las pruebas simuladas del brazo" width="680">
  <br>
  <sub>Ángulos calculados en la simulación: flechas del hombro y órdenes de voz seguidas</sub>
</p>

Durante las pruebas físicas se corrigió el sentido de giro del codo, que estaba invertido porque el servo está montado al revés. Con el circuito completo conectado, los cinco servomotores funcionaron en conjunto.

## Video

El video muestra el brazo en funcionamiento con los joysticks, las flechas y la voz, además del montaje y el Monitor Serie.

- [Ver demostración en YouTube](https://youtu.be/huKdQpSx9oQ)
- [Ver carpeta Video](Video/)

## Conclusiones

El Arduino integró el control manual, las órdenes de voz y los gestos programados en un mismo sistema. La simulación permitió revisar los recorridos de las articulaciones. Las pruebas con el brazo armado permitieron corregir el movimiento del codo y comprobar la alimentación con los cinco servos conectados.

---

### Apartado extra: problemas encontrados

Durante las pruebas, algunos servos fallaban con la fuente ATX pero funcionaban con el Arduino. La explicación de la causa y cómo lo resolvimos está aquí:
[Ver problemas encontrados y solución](Problemas/README.md)
