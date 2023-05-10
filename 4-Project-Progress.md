# Progress
This page is a live document, detailing the current implementation progress:

**1. 9th May 2023**
Created a brute-force test script for the position calculation. Found **[here](https://github.com/CSSE4011-projects/odin-red/blob/main/test_scripts/test_pos_trig.py)**.

```
pip install matplotlib
python3 test_pos_trig.py
```

**2. 10th May 2023** <br/>

* Created a Kicad Schematic for the system integration of sensors and $\mu C's$ (ESP32-C3, STM Discovery, ToF, Magetometer, Gyroscope)
* Created a high level block diagram of the entire system with all $\mu C's$, peripherals, detailing connection between devices.
* Created a protocol message diagram that illustrates how both the NRF52840 Dongles inetrface with the ESP32-C3