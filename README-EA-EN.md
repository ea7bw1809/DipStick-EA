# DipStick EA (English) for the 2.8" NanoVNA-H

DipStick Lite 0.16 by HamRadioDude, in English, with one addition: a **Duplexer mode** to measure and tune repeater duplexers on the unit itself. Maintained by **EA7BW**. The Spanish version is on the `dipstick-ea` branch; the 4" H4 version on `dipstick-ea-h4-en`.

## Duplexer mode (main menu, under Coax Test)

- Pass loss and rejection of each duplexer branch: S21 from PORT 1 (CH0) to PORT 2 (CH1).
- Automatic input offset: −600 kHz on 2 m; on 70 cm −7.6 MHz in IARU Region 1 and +5 MHz elsewhere. Other offsets with the OFFSET key; tap the row to flip the sign.
- Big PASS and REJECT readings, SWR at the pass frequency and a live S21 trace from 0 to −100 dB.
- TX and RX branches with the BRANCH key.
- Its own 4-step calibration: open, short, load and **THRU**, saved in slot 5.

Everything else is exactly DipStick Lite 0.16: Antenna Check, Tune Mode, SWR Chart, HF Overview, Cable Check, Coax Test, Region 2 and feet by default.

## Install (Windows)

Kit: [`release/DipStick-EA-EN-0.16-EA3-Windows.zip`](release/DipStick-EA-EN-0.16-EA3-Windows.zip). Unzip it, hold the jog in while switching the H on (update mode), plug it in and run `install.bat`. It backs up your firmware first; `restore.bat` takes you back.

## Build

```sh
make TARGET=F072                # build/H.bin
cd tools/sim && gcc -O1 -w -o dtl_sim dtl_sim.c -lm && mkdir -p out_lite && ./dtl_sim
```

Free software (GPL), based on DipStick by HamRadioDude, NanoVNA-D by DiSlord and the original NanoVNA by edy555.

73 de EA7BW
