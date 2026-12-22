# dsPIC33AK 4 Channel Oscilloscope

A portable four-channel oscilloscope for signals up to 1 MHz. A dsPIC33AK512MPS506 does the sampling and an ESP32-S3 runs the display.

Designed by Willow V. Pichardo and Madelyn Scott for Printed Circuit Board Design II at the University of Connecticut.

**[Full write-up](https://willowpichardo.com/project-oscilloscope.html)**: how each stage works, plus renders and layout pictures from every step.

![3D render of the board: four matching input channels along the bottom, with the microcontrollers and power supply above](images/board.webp)

*3D render from November 30, 2026.*

## Design targets

These are what the design aims for. Measured results are not published yet.

| | |
| --- | --- |
| Channels | 4 |
| Maximum signal frequency | 1 MHz |
| Smallest signal | 3 mVpp |
| Sampling | 12-bit ADC at 40 MSPS |
| Input impedance | 1 MΩ |
| Input modes | AC/DC and 1x/10x, switched by relays |
| Gain | 1x, 2x, 5x or 10x, then 1x or 10x |
| Filter | 2nd-order Bessel lowpass at 5 MHz |
| Display | 7 inch, 1024 x 600 touch screen |
| Board | 4 layers, 128 x 114 mm |

## Files

Everything is in [`OscilliscopeMaxxing/`](OscilliscopeMaxxing).

| File | What it is |
| --- | --- |
| [`OscilliscopeMaxxing.pdf`](OscilliscopeMaxxing/OscilliscopeMaxxing.pdf) | All 7 schematic pages. Start here if you don't have KiCad |
| `OscilliscopeMaxxing.kicad_pro` | The project. Open this one in KiCad |
| `OscilliscopeMaxxing.kicad_sch` | Top page, connecting the sheets below |
| `frontend.kicad_sch` | One input channel, used four times |
| `Power.kicad_sch` | Power supply |
| `dsPIC33AK.kicad_sch` | dsPIC33, ESP32-S3 and display connections |
| `OscilliscopeMaxxing.kicad_pcb` | Board layout |
| [`OscilliscopeMaxxing.csv`](OscilliscopeMaxxing/OscilliscopeMaxxing.csv) | Parts list |

Made with KiCad 10, so older versions can't open it. A few parts use a personal footprint library called `Created`, which is not included. The board file keeps its own copies, so the layout still opens.
