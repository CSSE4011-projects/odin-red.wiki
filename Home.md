# Project Homepage  

[![Hits](https://hits.seeyoufarm.com/api/count/incr/badge.svg?url=https%3A%2F%2Fgithub.com%2FCSSE4011-projects%2Fodin-red&count_bg=%23C71616&title_bg=%23555555&icon=&icon_color=%23E7E7E7&title=Repo+Stalker+Count&edge_flat=false)](https://hits.seeyoufarm.com)

<!-- ## Team Name: -->
<p align="center">
      <b> ODIN - RED </b>
</p>

<!-- Centred Image (Team logo i guess) -->


<p align="center">
  <img src=https://github.com/CSSE4011-projects/odin-red/blob/main/wiki/project_homepage_gif.gif alt="Block Diagram of System" height=400 width=700/>
</p>

<!-- A list of the team members -->
## **Team Members:** <img height="40" src="https://raw.githubusercontent.com/innng/innng/master/assets/kyubey.gif"/> <br/>

### **1. Cody Burnett** <br/>
Cody will be utilising the STM Discovery Kit to fetch real-time sensor data from the Time of Flight, Magnetometer & Gyroscope. These sensor values will be combined using sensor fusion, in conjunction with trigonometry, to identify the relative x and y position of the rover. 
<p align="center">
  <img src=https://github.com/CSSE4011-projects/odin-red/blob/main/wiki/cody_burnett.jpg alt="Cody" height=300 width=300/>
</p>

### **2. Declan McMahon** <br/>
Declan will be utilising the second NRF52840 Dongle to receive packet data containing positional x and y data for the rover. These values will be filtered with a Kalman Filter, and then displayed to a web dashboard via MQTT on [Tago](https://tago.io).
<p align="center">
  <img src=https://github.com/CSSE4011-projects/odin-red/blob/main/wiki/declan_mcmahon.jpg alt="Declan" height=300 width=300/>
</p>

### **3. Lachlan Edwards** <br/>
Lachlan will be utilising the ESP32-C3 as a central node that will be receiving and transmitting data via BLE & UART. The ESP32C3 will receive data from the first NRF52840 Dongle, and will trasmit this across UART to the STM Discovery. The ESP32-C3 will then process the data received from the STM across UART and send this to the second NRF52840 Dongle for data processing and display.

<p align="center">
  <img src=https://github.com/CSSE4011-projects/odin-red/blob/main/wiki/lachlan_edwards.jpg alt="Lachlan" height=300 width=300/>
</p>

### **4. Riley Mosca** <br/>
Riley will be utilising the pedals and the first NRF52840 Dongle. The pedal will be sending HID data to the PC via USB, and the PC will then process these values and write them to the Serial port of the NRF52840 Dongle. The Dongle will read the values in serial, and store them in a HCI packet to be transferred across to the ESP32-C3 for transmission to the STM32.

<p align="center">
  <img src=https://github.com/CSSE4011-projects/odin-red/blob/main/wiki/riley_mosca.jpg alt="Riley" height=400 width=300/>
</p>



