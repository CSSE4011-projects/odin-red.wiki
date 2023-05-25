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

**3. 11th May 2023**

* Implemented functionality on the disco_l475_iot1 board to calculate the angle (relative to North) using magnetometer values. Uses sensor fusion with gyroscope values to accurately track angle movement. Also identified appropriate scalers and offsets to calibrate the magnetometer and gyroscope sensor readings. Note: required correction of an error in the Zephyr lis3mdl driver (see git for detailed description of driver correction).
* Implemented functionality on the disco_l475_iot1 board to use the onboard TOF sensor (VL53L0X). This sensor uses a slightly different driver to the desired sensors for this project (VL53L1X), and functionality still needs to be implemented for the VL53L1X.

**4. 12th May 2023**

* Implemented functionality on the disco_l475_iot1 board to use an external VL53L1X sensor. Required slight modification of the Zephyr vl53l1x driver due to errors in the existing implementation - detailed description of driver updates in git.
* Implemented most functionality for python script - successfully reading HID values.

**5. 13th May 2023**

* Implemented functionality to use multiple external VL53L1X sensors with the disco_l475_iot1. Since the sensors will use the same I2C bus and they share the same address, functionality was implemented to reconfigure the I2C address for each sensor on startup. Since this needed to be done on startup and the existing Zephyr driver did not include this functionality, it had to be rewritten to account for this. See the git code for a detailed description of changes made.

**6. 15th May 2023**

* UART driver for disco board written - not yet tested.

**6. 16th May 2023**

* BLE driver for ESP written - not yet tested.

**6. 17th May 2023**

* UART driver for ESP written - not yet tested.

**6. 18th May 2023**

* Set up serial communication between the disco board and the ESP.
* Successfully tested motor driver code on the rover.

**7. 19th May 2023**

* Wired up all four ToF sensors and successfully tested all four at the same time.

**8. 20th May 2023**

* ESP BLE driver integration with rest of UART/motor driver interface

**9. 21st May 2023**

* Tested localisation with ToF sensors and angle reading.
* Mostly accurate, some interfere with the floor.
* Achieved 2-way BLE communications between ESP and NRF.
* Python script successfully communicating with NRF over serial through shell interface.

**10. 24th May 2023**

* Raised sensor height and tested localisation again.
* Tested sending communication data and position data over BLE
* Tested driving rover with pedals.
* Added functionality to reset reference angle over BLE - not yet tested.

**11. 25th May 2023**

* Tested localisation with web dashboard.
* Tested resetting reference angle over BLE.
* Final tests of driving rover.
