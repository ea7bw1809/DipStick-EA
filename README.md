# DipStick EA

> **🇬🇧 English:** DipStick EA is a Spanish build of DipStick Lite (HamRadioDude) with a Duplexer mode. For the English version, go to branch [`dipstick-ea-en`](../../tree/dipstick-ea-en) (NanoVNA-H 2.8") or [`dipstick-ea-h4-en`](../../tree/dipstick-ea-h4-en) (H4, test build). The original DipStick README is in [README-original.md](README-original.md).

Versión en español de **DipStick Lite** (HamRadioDude) para el **NanoVNA-H de 2,8"** (STM32F072), con un modo **Duplexor** para ajustar duplexores de repetidor.

Mantenida por **EA7BW**. ¿Tienes un **NanoVNA-H4** de 4"? Hay una versión de pruebas en la rama [`dipstick-ea-h4`](../../tree/dipstick-ea-h4). **English version** with the Duplexer mode: branches [`dipstick-ea-en`](../../tree/dipstick-ea-en) (2.8" H) and [`dipstick-ea-h4-en`](../../tree/dipstick-ea-h4-en) (H4, test build). Basada en DipStick Lite 0.16 ([HamRadioDude/NanoVNA-DipStick](https://github.com/HamRadioDude/NanoVNA-DipStick)), que a su vez se basa en NanoVNA-D de DiSlord y en el NanoVNA original de edy555. Licencia GPL, igual que el original. El README original del autor está en [README-original.md](README-original.md).

## Pantallas

| Menú principal | Comprobar antena | Resumen HF | Comprobar cable |
|:-:|:-:|:-:|:-:|
| <img src="docs/ea/img/menu.png" width="240" alt="Menú principal"> | <img src="docs/ea/img/comprobar_antena.png" width="240" alt="Comprobar antena"> | <img src="docs/ea/img/resumen_hf.png" width="240" alt="Resumen HF"> | <img src="docs/ea/img/comprobar_cable.png" width="240" alt="Comprobar cable"> |
| **Duplexor: rama TX** | **Duplexor: rama RX** | **Duplexor calibrado** | **Gráfica ROE** |
| <img src="docs/ea/img/duplexor_tx.png" width="240" alt="Duplexor rama TX"> | <img src="docs/ea/img/duplexor_rx.png" width="240" alt="Duplexor rama RX"> | <img src="docs/ea/img/duplexor_calibrado.png" width="240" alt="Duplexor calibrado"> | <img src="docs/ea/img/grafica_roe.png" width="240" alt="Gráfica ROE"> |

Capturas del simulador de pantallas incluido en `tools/sim`.

## Qué cambia respecto al original

- **Todo en español**: menús, teclas, avisos y asistentes.
- **Región IARU 1** por defecto: 60 m de la Región 1, objetivos de 20 m (14,231 MHz) y 70 cm (435,000 MHz).
- **PMR446** en lugar de MURS; bandas "Aviacion" y "Marina".
- Longitudes en **metros** por defecto.
- **Modo Duplexor** (nuevo):
  - Mide S21 entre CH0 y CH1 alrededor de la salida (TX) y la entrada (RX) del repetidor.
  - Offset automático: −600 kHz en 2 m y −7,6 MHz en 70 cm. Otros con la tecla OFFSET.
  - Pérdida de paso, rechazo y ROE en grande, y gráfica S21 en directo de 0 a −100 dB.
  - Ramas TX y RX con la tecla RAMA.
  - Calibración propia de 4 pasos (abierto, corto, carga y pasante), guardada en la ranura 5.

Todas las funciones del original siguen igual y las calibraciones de antenas se conservan al instalar.

Detalle completo: [docs/ea/Cambios DipStick EA.pdf](docs/ea/Cambios%20DipStick%20EA.pdf)
Manual del duplexor: [docs/ea/Ajustar duplexor DipStick EA.pdf](docs/ea/Ajustar%20duplexor%20DipStick%20EA.pdf)

## Instalar (Windows)

1. Descarga el kit [`release/DipStick-EA-0.16-EA3-Windows.zip`](release/DipStick-EA-0.16-EA3-Windows.zip) (botón "Download raw file") y descomprímelo entero.
2. NanoVNA apagado: mantén pulsada la rueda y enciéndelo (pantalla oscura = modo DFU).
3. Conéctalo por USB y ejecuta `install.bat`. Hace una copia de seguridad antes de instalar.
4. Si dice que Windows no le deja hablar con el aparato: [Zadig](https://zadig.akeo.ie) → Options → List All Devices → **STM32 BOOTLOADER** → **WinUSB** → Install Driver.
5. Apaga y enciende el NanoVNA.

Para volver atrás: `restore.bat` con tu copia `h-backup-....bin`.

Guía detallada: [docs/ea/Actualizar firmware NanoVNA-H.pdf](docs/ea/Actualizar%20firmware%20NanoVNA-H.pdf)

## Compilar

```sh
sudo apt-get install gcc-arm-none-eabi libnewlib-arm-none-eabi
make TARGET=F072          # build/H.bin
```

Simulador de pantallas y pruebas:

```sh
cd tools/sim
gcc -O1 -w -o dtl_sim dtl_sim.c -lm && mkdir -p out_lite && ./dtl_sim
```

## Versiones

| Versión | Cambios |
|---|---|
| 0.16-EA1 | Español, Región IARU 1, PMR446, metros por defecto |
| 0.16-EA2 | Modo Duplexor con calibración de 4 pasos |
| 0.16-EA3 | Corregido: con configuración anterior del Lite en metros salían pies |

73 de EA7BW
