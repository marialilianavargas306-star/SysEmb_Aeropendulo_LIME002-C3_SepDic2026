# Aeropéndulo en STM32F407 Discovery (Arduino + núcleo STM32)

Ocho etapas, una carpeta (sketch) por etapa. Cada una prueba una sola cosa nueva.
Están hechas a partir de tu código del ESP32 y de tu clase `DisplayGC9A01A`.

## Preparación (una sola vez)
1. Arduino IDE, Archivo, Preferencias, "URLs adicionales para el gestor de tarjetas":
   `https://github.com/stm32duino/BoardManagerFiles/raw/main/package_stmicroelectronics_index.json`
2. Gestor de tarjetas: instala **STM32 MCU based boards**.
3. Herramientas: Placa **Discovery**, Board part number **STM32F407G-DISC1**, Upload method **STM32CubeProgrammer (SWD)** (instala STM32CubeProgrammer). Cable mini-USB en el ST-LINK (CN1).
4. Gestor de librerías: **Adafruit GFX Library** y **Adafruit GC9A01A**.
5. Abre el `.ino` de la carpeta de la etapa que vas a probar (cada carpeta es independiente).

## Puerto serie (monitor y LabVIEW)
`Serial` sale por **USART2: PA2 (TX) y PA3 (RX)**. Necesitas un adaptador USB-TTL de **3.3 V**:
TX del adaptador a PA3, RX del adaptador a PA2 y GND común. Velocidad 115200.
Alternativa: en Herramientas, USB support, "CDC (generic 'Serial' supersede U(S)ART)" y un segundo cable USB al micro-USB CN5.

## Etapas
| Etapa | Qué prueba | Debe pasar |
|---|---|---|
| 1 pantalla | Pantalla GC9A01A con datos de prueba | Los números se mueven y el resaltado cambia entre P, I y D |
| 2 interfaz | Pot de setpoint, encoder, botón y LED RGB (ángulo simulado) | El setpoint sigue al pot; el botón cambia de modo; el encoder cambia Kp/Ki/Kd; el LED cambia de color |
| 3 motor solo | ESC y PWM de 50 Hz, sin sensor | El ESC se arma y el motor sube suave mientras mantienes el botón azul |
| 4 sensor de ángulo | Lectura del WTH118 y **calibración** | Imprime la tabla `x_puntos[]` lista para pegar |
| 5 sensor + motor | Lazo abierto con el pot como acelerador | **El ángulo aumenta al subir el acelerador** |
| 6 control P | Solo proporcional | Sube hacia el setpoint con error permanente |
| 7 control PI | Proporcional + integral con anti-windup | Llega al setpoint sin error permanente |
| 8 control PID | Tu código original portado | Funciona igual que en el ESP32 (encoder, pantalla, LED, CSV a LabVIEW) |

## Archivos comunes (copiados en cada carpeta)
- `Config.h`: pines, ESC (TIM1 en PE9, 50 Hz) y seguridad.
- `Calibracion.h`: tabla de calibración y lectura filtrada del ángulo.
- `DisplayGC9A01A.h/.cpp`: tu clase. Solo cambia el constructor (recibe el SPI2) y `abs` por `fabsf`.

## Pasos obligatorios antes de las etapas 5 a 8
La tabla de calibración del ESP32 **no sirve** en la STM32 (el ADC es distinto).
1. Haz la etapa 4 y copia la línea `x_puntos[]` que imprime a `Calibracion.h`.
2. Pon `CALIBRACION_LISTA` en 1 en `Calibracion.h`. Mientras sea 0, las etapas 5 a 8 **no compilan** a propósito.
3. Copia el `Calibracion.h` actualizado a las carpetas de las etapas 5 a 8.

## Seguridad
- Desconecta el cable de la pared antes de tocar el circuito.
- En las pruebas con motor, **quita la hélice** o asegura el brazo.
- El motor solo funciona mientras mantienes el **botón azul** de la Discovery (`USAR_HOMBRE_MUERTO` en `Config.h`) y se corta si el ángulo pasa de 85 grados.
- Pon una resistencia de 10 kOhm entre PE9 (señal del ESC) y GND.
- El ESC necesita 4 segundos de armado al encender (el código ya los espera).
- Etapa 5: si al subir el acelerador el ángulo **baja**, la calibración está al revés. No pases a las etapas 6 a 8 sin corregirlo.

## Límites de esta entrega
- Revisé la sintaxis de todas las etapas y los nombres de las funciones contra el código fuente de STM32duino, pero **no las compilé con el núcleo real ni las probé en tu hardware**. Pueden salir errores al compilar.
- Las ganancias iniciales (Kp 2.0, Ki 0.5, Kd 0) son las de tu código original; no se sabe si eran las finales.
