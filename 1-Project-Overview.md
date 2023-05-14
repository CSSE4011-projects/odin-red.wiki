# Overview
Control of a small rover utilising a USB Foot Pedal interface. With instructions sent to the rover over bluetooth low energy (BLE). Localize positon using Time-of-flight (ToF) sensors, and track heading using magnetometer and Kalman filter. <br></br>

## **Equipment**
1. 1x Saitek flight rudder pedals
2. 2x Sparkfun Qwiic motor driver 
3. 1x Rover kit
4. ST Micro B-L475E-IOT1A Discovery Kit
5. 2x Nordic Semiconductor NRF52840 USB dongles
6. 1x ESP32-C3 Microcontroller
7. 4x VL53L1X Laser Time of Flight (ToF) sensors <br></br>


**Key Performance Indicators (KPIs)**
1. **Control response time**
Target less than one second for pedal input value change to effect noticeable change to vehicle speed or direction. 

2. **Localisation accuracy**
Rover localisation should be accurate to 15cm in x and y directions, at all points on the grid. 

3. **Heading accuracy**
Rover heading (direction) relative to middle-top part of grid, is tracked continuously and accurate to 10 degrees. 

4. **Web dashboard response time (latency)**
Changing values for heading and position are updated within 2 seconds of value changing

5. **Web dashboard refresh rate (throughput)**  
Web dashboard values update at rate of 1Hz during operation. 

6. **Control 'feel'**
Controls feel responsive, and vehicle moves at speeds proportional to pedal input level. Controls are accurate and precise. <br></br>

<!-- TODO - ADD SOME LIMITATIONS OF THE MODEL -->
## **Project Limitations**
**1. ToF Sensor Range**
The Time of FLight (ToF) sensor is limited to a 4 metre range, which is sufficient for this application, however, if scaling the project, ToF sensors with longer ranges may be necessary.

**2. Position Tracking**
The position tracking of the rover is conditional on a fixed boundary around the rover, as the ToF sensors will need this to measure appropriate distances. Unfortunately, this boundary needs to have known dimensions if meaningful x and y positional data is to be determined, therefore, this functionality only remains effective in a closed/ fixed boundary setup.

**3. Angle detection**
Given that the rover is not guaranteed to be at the same angular position during operation, it's important to consider the angle in the distance calculations. When the rover rotates, the sensors on every face of the micro-controller, are now no longer directly perpendicular to the surface of the boundary. Therefore, it is necessary to calculate the individual x and y components given the distance from the ToF (the hypotenuse). This requires additional usage of a Gyroscope and/ or Magnetometer to track the angular drift, to accurately correct the x and y positions. This is extra computation and complexity, and needs to be adjusted correctly to provide meaningful results.

**4. Ambient Lighting**
The TOF sensors used for this project (VL53L1X) reduce performance as the ambient lighting of the room increases. This may pose limitations to localization if operating the rover in bright conditions.