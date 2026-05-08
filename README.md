# WRO Robot Hardware

This repository contains the hardware design documentation for the WRO robot. The robot uses a Raspberry Pi 3 as the main controller, a regulated 5 V power system, distance and color sensors, a CSI camera, and an L298N motor driver for drivetrain control.

Robot software repository: [WRO Robot Software](https://github.com/Ricsi1231/WRO-Robot-Software)

## System Overview

The robot is powered by a two-cell 18650 Li-ion battery pack. The battery pack feeds a DC-DC converter module, which generates a stable 5 V supply for the Raspberry Pi 3 and the connected control electronics.

The Raspberry Pi 3 runs the robot control software, reads the sensor signals, processes camera information, and controls the motors through the L298N motor driver. The robot uses front and rear sensing so it can detect line or color markers, measure obstacle distance, and choose the correct path around red or green obstacles.

## Hardware Architecture

| Subsystem | Component | Function |
| --- | --- | --- |
| Power source | 2-cell 18650 Li-ion battery pack, 2000 mAh cells | Main robot battery supply |
| Voltage regulation | DC-DC converter module | Converts battery voltage to regulated 5 V |
| Main controller | Raspberry Pi 3 | Runs the robot software and controls the hardware |
| Color detection | 2 IR digital sensors | Detect front and rear color or line markers |
| Obstacle detection | 2 HC-SR04 ultrasonic sensors | Measure front and rear obstacle distance |
| Vision | Raspberry Pi CSI camera | Detects red and green obstacles |
| Motor control | L298N dual H-bridge motor driver | Drives the rear propulsion motor and front steering motor |

## Component Photos

| Component | Photo | Notes |
| --- | --- | --- |
| Raspberry Pi 3 | <img src="WRO%20Robot%20Hardware/Pictures/raspberry-pi-3.jpg" alt="Raspberry Pi 3" width="180"> | Main controller running the robot software. |
| IR sensor | <img src="WRO%20Robot%20Hardware/Pictures/ir_sensor.jpg" alt="IR sensor" width="180"> | Two sensors are used: one at the front and one at the rear. |
| HC-SR04 ultrasonic sensor | <img src="WRO%20Robot%20Hardware/Pictures/hc_sr04.jpg" alt="HC-SR04 ultrasonic sensor" width="180"> | Two sensors are used for front and rear obstacle detection. |
| CSI camera | <img src="WRO%20Robot%20Hardware/Pictures/csi_camera.jpg" alt="CSI camera module" width="180"> | Connected to the Raspberry Pi CSI port for obstacle color detection. |
| L298N motor driver | <img src="WRO%20Robot%20Hardware/Pictures/l298n_motor_driver.jpg" alt="L298N motor driver module" width="180"> | Controls one drive motor and one steering motor. |
| Battery pack | Image pending | Two-cell 18650 Li-ion battery pack. |
| DC-DC converter | Image pending | Regulates the battery voltage to 5 V. |

## Power System

The robot battery is a two-cell 18650 Li-ion pack using 2000 mAh cells. This battery pack is connected to a DC-DC converter module. The converter output is set to 5 V and supplies the Raspberry Pi 3 and the control electronics.

## Controller and Sensors

The Raspberry Pi 3 is the central controller. It receives digital inputs from two IR sensors and distance measurements from two HC-SR04 ultrasonic sensors.

The IR sensors are mounted at the front and rear of the robot. They provide digital color or marker detection signals used by the software when the robot needs to turn.

The HC-SR04 sensors are also mounted at the front and rear. They allow the robot to detect obstacles in both driving directions.

## Camera System

The robot includes a CSI camera connected directly to the Raspberry Pi camera interface. The camera is used to detect red and green obstacles. The software uses this information to decide which side of the obstacle the robot should drive around.

## Motor Control

The L298N motor driver controls two motors:

- the rear motor drives the robot forward and backward
- the front motor controls left and right steering

This separates propulsion and steering control, which keeps the movement system simple and easy to debug.

## Wiring Overview

The full wiring connects the battery pack to the DC-DC converter, the converter to the Raspberry Pi 3, the sensors to the Raspberry Pi GPIO pins, the CSI camera to the Raspberry Pi camera connector, and the motors to the L298N motor driver.

Add the final wiring photo here when the robot assembly is complete:

`WRO Robot Hardware/Pictures/finished-wiring.jpg`

## Schematic

The second page of the robot hardware schematic is shown below.

<p align="center">
  <img src="WRO%20Robot%20Hardware/Pictures/schematic-page-2.png" alt="Robot hardware schematic page 2" width="85%">
</p>

Full schematic PDF: [WRO Robot Hardware/Docs/Schematic.pdf](WRO%20Robot%20Hardware/Docs/Schematic.pdf)

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
