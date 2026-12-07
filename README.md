# SmartPosture — corrector de postura vestible

Dispositivo **IoT vestible** que detecta en tiempo real cuando el usuario se encorva o inclina demasiado y lo avisa con **vibración**. Combina un acelerómetro **MPU-6050** y un **sensor flex** leídos por un **ESP32-C3 SuperMini** con MicroPython.

<!-- Agrega aquí una foto del dispositivo puesto y una del circuito -->
<!-- ![SmartPosture](docs/smartposture.jpg) -->

## Cómo funciona

```mermaid
flowchart LR
    A["MPU-6050<br/>eje Z (I2C)"] --> C{"ESP32-C3<br/>¿pasa el umbral?"}
    F["Sensor flex<br/>(ADC)"] --> C
    C -- "sí" --> V["Motor vibrador ON<br/>+ alerta por serial"]
    C -- "no" --> OK["Vibrador OFF<br/>postura OK"]
```

Cada 300 ms el microcontrolador:

1. Lee la curvatura de la espalda con el sensor flex (ADC de 12 bits, 0–3.3 V).
2. Lee la aceleración en el eje Z del MPU-6050 para estimar la inclinación del torso.
3. Si alguna lectura supera su umbral calibrado, activa el vibrador e indica la causa (`FLEX` o `INCL`).

## Hardware

| Componente | Uso | Pin ESP32-C3 |
| --- | --- | --- |
| ESP32-C3 SuperMini | Microcontrolador | — |
| MPU-6050 | Acelerómetro/giroscopio (I2C, dir. 0x68) | SDA 8, SCL 9 |
| Sensor flex + resistencia (divisor de voltaje) | Curvatura de la espalda | GPIO 1 (ADC) |
| Motor vibrador + transistor NPN + diodo | Alerta háptica | GPIO 10 |
| Batería LiPo + cargador | Alimentación portátil | — |

> El motor vibrador no debe conectarse directo al GPIO: usa un transistor y un diodo de protección.

## Calibración

| Parámetro | Valor | Significado |
| --- | --- | --- |
| `UMBRAL_FLEX` | 1150 | Lectura ADC a partir de la cual la espalda se considera encorvada |
| `UMBRAL_Z` | 10000 | Valor absoluto del eje Z a partir del cual el torso está muy inclinado |

Los umbrales se obtuvieron observando las lecturas por el monitor serial en postura correcta e incorrecta. Ajusta estos valores según la persona y la posición del sensor.

## Cómo usarlo

1. Flashea MicroPython en el ESP32-C3.
2. Sube `src/main.py` al microcontrolador (con Thonny o `mpremote cp src/main.py :main.py`).
3. Abre el monitor serial para ver las lecturas y calibrar.

## Lo que aprendí

- Comunicación **I2C** y lectura de registros de un sensor (conversión a entero con signo de 16 bits).
- Uso del **ADC** y atenuación para medir sensores resistivos.
- Calibración de umbrales a partir de datos reales.
- Diseño de un dispositivo vestible: tamaño, consumo y comodidad.

## Mejoras futuras

- [ ] Calcular el ángulo real con los 3 ejes y fusionar acelerómetro + giroscopio (filtro complementario).
- [ ] Evitar falsas alarmas: vibrar solo si la mala postura dura más de N segundos.
- [ ] Enviar estadísticas por **Bluetooth (BLE)** a una app móvil.
- [ ] Calibración automática al encender.
- [ ] Modo de bajo consumo (deep sleep).

## Autor

**Pedro Ernesto Martínez Morales** · Ingeniería Mecatrónica, Universidad Iberoamericana CDMX
[LinkedIn](https://www.linkedin.com/in/pedro-ernesto-martinez-morales-ba7b472b4)
