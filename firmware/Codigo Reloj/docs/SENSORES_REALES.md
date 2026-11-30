# Validación física de sensores del reloj NERA

## Alcance

El reloj usa el componente `components/sensores` para leer tres dispositivos en
I2C1: MAX30102 (`0x57`), MLX90614 (`0x5A`) y MPU6050 (`0x68`). El táctil usa
otro bus (I2C0, GPIO48/47) y no debe modificarse durante estas pruebas.

- SDA externo: GPIO21.
- SCL externo: GPIO2.
- Frecuencia: 100 kHz.

El firmware publica cada dato junto con su validez. Un valor conservado no
equivale a una medición actual y la ausencia de un sensor no debe bloquear la
pantalla, BLE ni el resto del bus.

## Preparación segura

1. Apagar la placa antes de conectar o desconectar módulos.
2. Comprobar alimentación, masa común, dirección y pull-ups antes de cambiar
   pines o corrientes de LED.
3. Mantener el MAX30102 desconectado si se calienta; revisar el hardware antes
   de seguir. El firmware no compensa ese síntoma.
4. Compilar antes de flashear y confirmar el puerto serie, que puede cambiar.

No se deben interpretar estas lecturas como mediciones clínicas. La temperatura
del MLX90614 es de objeto IR y la SpO2 del MAX30102 es experimental para este
montaje.

## Secuencia de validación

1. Arrancar sin sensores y verificar que la interfaz permanece utilizable y
   que el registro informa estados sin lectura.
2. Conectar el MLX90614, apuntarlo a objetos de distinta temperatura y confirmar
   que cambia el valor de objeto IR. No usar una cifra cercana a 36 °C como
   prueba de exactitud corporal.
3. Conectar el MPU6050, mover la placa y comprobar cambios en aceleración y
   velocidad angular.
4. Conectar el MAX30102 solo después de revisar su alimentación. Con contacto
   estable, esperar varios latidos; al retirar el dedo, BPM y SpO2 deben perder
   validez.
5. Apagar la placa, retirar cada módulo por separado y repetir el arranque. Los
   dispositivos restantes deben seguir reportando su propio estado.

## Evidencia a registrar

Conservar fecha, versión del firmware, puerto, módulos conectados, resultados
observados y cualquier falla de bus. Las pruebas offline cubren la lógica de
pulso y decodificación FIFO, pero no sustituyen contacto óptico, ruido, calor,
calibración ni desconexiones físicas.
