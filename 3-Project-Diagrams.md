# Project Diagrams

## Project Block Diagram
This block diagram outlines the entire system architecture. The pedal data will be processed internally on the PC, with data being written to the serial port of the NRF52840 Dongle $^{1}$ . This Dongle $^{1}$ will communicate with the ESP32-C3 over BLE, sending the HID instructions. The ESP32-C3 will send these instructions to the ST Micro B-L475E-IOT1A Discovery, which will process the pedal data, to control the motor drivers, whilst it is calculating ToF data to be sent back to the ESP32-C3 across full-duplex UART protocol. The ESP32-C3 will now receive the positional data $^{3}$ from UART and transmit this to the other NRF52840 Dongle $^{2}$ over BLE. This NRF52840 Dongle will now read this data over BLE, and write the data to serial to the PC. The PC will now utilise developed libraries to filter and fit the data (with use of mathematics/trigonometry). This will then be written to the [Tago Web Server](https://tago.io/) where it will be published and formatted accordingly on a Web Dashboard. 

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
    DONGLE-1->>+ESP32-C3: Transmit HCI data packet
    ESP32-C3->>+DONGLE-1: Receive HCI data packet
    ESP32-C3->>+ESP32-C3: Filter & process HCI data packet
    DONGLE-1->>+ESP32-C3: ...
    ESP32-C3->>+DONGLE-1: ...
    ESP32-C3->>+DONGLE-1: Disconnect from Dongle
    DONGLE-1->>+ESP32-C3: Disconnect from ESP32-C3
```

### ESP32-C3 to NRF52840 Dongle $^{2}$
```mermaid
sequenceDiagram
    DONGLE-2->>+DONGLE-2: Initialise BLE
    ESP32-C3->>+ESP32-C3: Initialise BLE
    DONGLE-2->>+ESP32-C3: Start scanning
    ESP32-C3->>+DONGLE-2: Start advertising
    DONGLE-2->>+ESP32-C3: Initiate connection, stop scanning
    ESP32-C3->>+DONGLE-2: Confirm connection, stop advertising
    ESP32-C3->>+DONGLE-2: Transmit HCI Data Packet
    DONGLE-2->>+ESP32-C3: Receive HCI Data Packet
    DONGLE-2->>+DONGLE-2: Filter & process HCI data packet
    ESP32-C3->>+DONGLE-2: ...
    DONGLE-2->>+ESP32-C3: ...
    ESP32-C3->>+DONGLE-2: Disconnect from Dongle
    DONGLE-2->>+ESP32-C3: Disconnect from ESP32-C3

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




<br/> <br/>
____$^{1}$ NRF52840 Dongle #1 <br/>____
____$^{2}$ NRF5284 Dongle #2 <br/>____