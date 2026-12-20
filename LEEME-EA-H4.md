# DipStick EA para NanoVNA-H4 (versión de pruebas)

> ⚠️ **Versión de pruebas.** Funciona en el simulador del firmware, pero aún no se ha probado en un H4 real. Si la pruebas, cuéntanos cómo va.

Versión en español de **DipStick DT-1.17** (HamRadioDude) para el **NanoVNA-H4 de 4"**, con el modo **Duplexor**. Mantenida por **EA7BW**. Para el H de 2,8" está la rama `dipstick-ea`.

## Qué cambia respecto al original

- **Todo en español**: menús, teclas, avisos, asistentes y páginas de ayuda.
- **Región IARU 1** por defecto, **PMR446** en lugar de MURS y longitudes en **metros**.
- **Modo Duplexor** (Menú → Avanzado → Duplexor):
  - Pérdida de paso y rechazo de cada rama de un duplexor (S21 de CH0 a CH1).
  - Offset automático: −600 kHz en 2 m y −7,6 MHz en 70 cm.
  - Gráfica S21 en directo con 193 puntos.
  - Calibración propia de 4 pasos con pasante.

## Instalar (Windows)

Kit: [`release/DipStick-EA-H4-DT-1.17-EA1-Windows.zip`](release/DipStick-EA-H4-DT-1.17-EA1-Windows.zip). Descomprímelo entero, pon el H4 en modo DFU (rueda pulsada al encender) y ejecuta `install.bat`. Antes de instalar hace copia de seguridad de tu firmware.

**Si vienes del firmware de fábrica:** este firmware es unos 5 KB más largo que el DipStick original y ocupa la zona de la ranura 0 de calibración de fábrica. Esa calibración no se importa, las de las ranuras 1 a 6 sí. Calibra los rangos que uses. Si vienes de DipStick, tus calibraciones se conservan.

## Compilar

```sh
make TARGET=F303          # build/H4.bin
cd tools/sim
gcc -O1 -w -I../.. -I../../vna_modules -o dt_sim dt_sim.c ../../vna_modules/dt_screens.c \
    ../../vna_modules/dt_gfx.c ../../vna_modules/dt_fonts.c -lm
mkdir -p out && ./dt_sim --check h4_golden.txt
```

Software libre (GPL). Basado en DipStick de HamRadioDude, NanoVNA-D de DiSlord y el NanoVNA original de edy555.

73 de EA7BW
