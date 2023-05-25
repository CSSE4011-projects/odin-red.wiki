# Project Diagrams

## Project Block Diagram
This block diagram represents the entire system architecture. The PC is the controlling interface, and reads HID data from the pedal, with this data being written to the serial port of the NRF52840 Dongle. The NRF52840 Dongle will receive this message (in the form of a shell command) which will invoke a shell callback, triggering a data transfer across BLE for the left pedal, right pedal and rudder values. The ESP32 will then receive these values, to control the forward/ backward direction and angular orientation of the rover - through writing to the motor drivers, with the ESP32 RGB changing colour simultaneously. The ESP32 has a bridges UART connection with the STM, which will allow the ESP to read position data from the STM. The STM is continuously calculating the component x and y values in reference to the angular heading (as determined by the compass formed by sensor fusion of the magnetometer sensors). The STM calculates a solution given the ToF sensor data on either face of the Rover. The ESP32 then transmits this data to the NRF52840, which will print to its shell (the x and y values), which can then be read from the python script and sent to the InfluxDB bucket via writing of an API. The Grafana visualisation tool, will extract this data and meaningful process and plot it. 

<p align="center">
  <img src=https://github.com/CSSE4011-projects/odin-red/blob/main/wiki/sys_block_diagram_csse4011_odin_red.png alt="Block Diagram of System" height=1000/>
</p>



## System & Sensor Integration
This schematic diagram outlines how the ST Micro B-L475E-IOT1A Discovery Kit interfaces with the ToF sensors, Magnetometer, Gyroscope and the ESP32-C3 Dev Kit. Outlining clearly which GPIO pins are utilised, and where specified, onboard components are used.

<p align="center">
  <img src=https://github.com/CSSE4011-projects/odin-red/blob/main/wiki/system_integration_csse4011_odin_red.png alt="Block Diagram of System" height=600/>
</p>



## Message Protocol Diagram
This protocol diagram indicates the communication from between the Dongle One $^{1}$ and the ESP32-C3 as well as the ESP32-C3 and Dongle Two $^{2}$. This will detail the immediate communication steps, establishing a connection, data sharing, and terminating a connection.


### NRF52840 Dongle $^{1}$ to ESP32-C3
```mermaid
sequenceDiagram
    DONGLE-1->>+DONGLE-1: Initialise BLE
    ESP32-C3->>+ESP32-C3: Initialise BLE
    DONGLE-1->>+ESP32-C3: Start scanning
    ESP32-C3->>+DONGLE-1: Start advertising
    DONGLE-1->>+ESP32-C3: Initiate connection, stop scanning
    ESP32-C3->>+DONGLE-1: Confirm connection, stop advertising
    DONGLE-1->>+ESP32-C3: Transmit HCI data packet (Receive Dongle Packet)
    ESP32-C3->>+DONGLE-1: Receive HCI data packet (Transmit Dongle Packet)
    ESP32-C3->>+ESP32-C3: Filter & process HCI data packet
    DONGLE-1->>+ESP32-C3: ...
    ESP32-C3->>+DONGLE-1: ...
    ESP32-C3->>+DONGLE-1: Disconnect from Dongle
    DONGLE-1->>+ESP32-C3: Disconnect from ESP32-C3
```


## System Flow Charts:
### Pedal to PC Interface

<p align="center">
  <img src=https://github.com/CSSE4011-projects/odin-red/blob/main/wiki/flowcharts/python_nrf_fid_1_5.png alt="FID2-5" height=750/>
</p>

### NRF52840 Dongle #1 to ESP32-C3

<p align="center">
  <img src=https://github.com/CSSE4011-projects/odin-red/blob/main/wiki/flowcharts/nrf_fid_2_5.png alt="FID1-5" height=750/>
</p>