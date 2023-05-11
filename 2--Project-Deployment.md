# Rover Deployment & Control

## **Rover Positioning**
The rover will be deployed with a 2 metre by 2 metre grid, and this is the only configured region of operation for the rover. This rover will be pedal controlled, and these controls will be sent to the rover using BLE communication. The rover will then respond to these instructions and move accordingly. 

## **Rover Tracking**
The rover will be tracked utilising a number of sensors, namely, the Time of Flight (ToF) and magnetometer sensors. These sensors provide us with distance to the closest barrier, and the angle of rotation, allowing the relative x and y position to be calculated through trigonometry.

Since we have four (4) Time of Flight sensors, we will have 4 distances to the walls, for all faces of the rover, these will be $d_1, \space d_2, \space d_3 \space and \space d_4 $, where each distance is at an angle $\theta$ from the horizontal. For each distance (and angle), the calculations of the possible x and y locations are given as:

*  $\space y_d = d sin(\theta), \space x_d = d cos(\theta)$

(These values are then mapped differently depending on which trigonometric quadrant the angle lies in).

This provides two 'lines' that the rover could be located on (for each distance). The point where all four distances have an intersecting 'line' (the possible locations for each distance all agree on a single point), is where the rover is located.

The angle calculated from the magnetometer sensors will be filtered utilising data fusion with values from the gyroscope, to provide more accurate and reliable positioning data. With both the angle and the distance data (from the ToF sensors), localization of the rover will be achieved.


## **Rover Pedal Control**
**Left Pedal Control**
- Forward controls the forward movement of the two left wheels of the rover
- Backward controls the backward movement of the two left wheels of the rover. <br/>

**Right Pedal Control**
- Forward controls the forward movement of the two right wheels of the rover
- Backward controls the backward movement of the two right wheels of the rover.



<p align="center">
    [[https://github.com/CSSE4011-projects/odin-red/blob/main/wiki/rover_grid.png]]
</p>