# DipStick EA (English) for the NanoVNA-H4 — test build

> ⚠️ **Test build.** It passes all the firmware simulator's tests but has not yet been tried on a real H4. Please report how it goes.

DipStick DT-1.17 by HamRadioDude, in English, with one addition: a **Duplexer mode** (Menu → Advanced → Duplexer). Maintained by **EA7BW**.

- Pass loss and rejection of each duplexer branch (S21, CH0 → CH1), 193-point sweep.
- Automatic offset: −600 kHz on 2 m; on 70 cm −7.6 MHz in Region 1, +5 MHz elsewhere.
- Live S21 trace, TX/RX branches, help page, and a 4-step calibration with THRU.

**Coming from the stock firmware:** the image is about 5 KB longer than DT-1.17 and reaches into stock calibration slot 0, so that slot is not imported (slots 1–6 are). Calibrate the ranges you use. Coming from DipStick, your calibrations are kept.

Kit: [`release/DipStick-EA-EN-H4-DT-1.17-EA1-Windows.zip`](release/DipStick-EA-EN-H4-DT-1.17-EA1-Windows.zip).

Free software (GPL), based on DipStick by HamRadioDude, NanoVNA-D by DiSlord and the original NanoVNA by edy555.

73 de EA7BW
