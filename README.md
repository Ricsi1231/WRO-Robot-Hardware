# WRO Robot Hardware

This repository contains the hardware design documentation for the WRO robot. The robot uses a Raspberry Pi 3 as the main controller, an LM2596-based regulated 5 V power system, front and rear sensors, a Raspberry Pi CSI camera, an L298N motor driver, and two DC motors for propulsion and steering control.

Robot software repository: [WRO Robot Software](https://github.com/Ricsi1231/WRO-Robot-Software)

## System Overview

The robot is powered by a two-cell 18650 Li-ion battery pack. The battery voltage is routed into an LM2596 DC-DC buck converter, which produces a regulated 5 V rail for the Raspberry Pi 3 and the connected control electronics. The Raspberry Pi 3 then provides the processing, GPIO control, camera interface, and sensor input handling required for autonomous operation.

The sensing system is built around two IR digital sensors, two HC-SR04 ultrasonic distance sensors, and a CSI camera. The IR sensors provide fast front and rear marker detection, the ultrasonic sensors measure obstacle distance in both driving directions, and the camera identifies red and green obstacles so the software can choose the correct side to pass.

Motion is handled through an L298N dual H-bridge motor driver. One DC motor is used for rear propulsion, while the second DC motor is used for the front steering mechanism. This separates speed control from steering control and keeps the drivetrain electrically simple, easy to debug, and suitable for repeated autonomous runs.

## Hardware Architecture

| Subsystem | Component | Function |
| --- | --- | --- |
| Power source | 2-cell 18650 Li-ion battery pack, 2000 mAh cells | Main robot battery supply |
| Voltage regulation | LM2596 DC-DC buck converter module | Converts battery voltage to regulated 5 V |
| Main controller | Raspberry Pi 3 | Runs the robot software and controls the hardware |
| Color and marker detection | 2 IR digital sensors | Detect front and rear color or line markers |
| Obstacle distance sensing | 2 HC-SR04 ultrasonic sensors | Measure front and rear obstacle distance |
| Vision | Raspberry Pi CSI camera | Detects red and green obstacles |
| Motor control | L298N dual H-bridge motor driver | Drives the rear propulsion motor and front steering motor |
| Propulsion | DC motor | Moves the robot forward and backward |
| Steering | DC motor | Turns the front steering mechanism left and right |

## Component Photos

| Component | Photo | Notes |
| --- | --- | --- |
| Raspberry Pi 3 | <img src="WRO%20Robot%20Hardware/Pictures/raspberry-pi-3.jpg" alt="Raspberry Pi 3" width="180"> | Main controller running the robot software. |
| IR sensor | <img src="WRO%20Robot%20Hardware/Pictures/ir_sensor.jpg" alt="IR sensor" width="180"> | Two sensors are used: one at the front and one at the rear. |
| HC-SR04 ultrasonic sensor | <img src="WRO%20Robot%20Hardware/Pictures/hc_sr04.jpg" alt="HC-SR04 ultrasonic sensor" width="180"> | Two sensors are used for front and rear obstacle detection. |
| CSI camera | <img src="WRO%20Robot%20Hardware/Pictures/csi_camera.jpg" alt="CSI camera module" width="180"> | Connected to the Raspberry Pi CSI port for obstacle color detection. |
| L298N motor driver | <img src="WRO%20Robot%20Hardware/Pictures/l298n_motor_driver.jpg" alt="L298N motor driver module" width="180"> | Controls one drive motor and one steering motor. |
| Battery pack | Image pending | Two-cell 18650 Li-ion battery pack. |
| LM2596 DC-DC converter | Image pending | Regulates the battery voltage to 5 V. |

## Detailed Hardware Documentation

### Raspberry Pi 3

The Raspberry Pi 3 is the central computing unit of the robot. It is a compact single-board computer with enough processing power to run the control program, read multiple sensors, process camera frames, and generate motor-control signals through its GPIO pins.

In our robot, the Raspberry Pi 3 is deployed as the main decision-making controller. It receives digital sensor data from the front and rear IR modules, timing-based distance measurements from the HC-SR04 ultrasonic sensors, and image data from the CSI camera. The software combines these inputs to determine the robot's position relative to obstacles, walls, markers, and track features.

The Raspberry Pi 3 is powered from the regulated 5 V output of the LM2596 converter. This stable supply is important because voltage drops on the controller can cause resets, corrupted sensor readings, or inconsistent camera behavior. The design keeps the Raspberry Pi on the regulated logic rail while the motors are switched by the L298N driver, reducing the chance that motor current spikes directly disturb the controller.

The Raspberry Pi GPIO header provides the electrical interface between the software and the rest of the hardware. Output pins are used to command the L298N motor driver and trigger the ultrasonic sensors, while input pins read IR sensor states and ultrasonic echo pulses. The CSI connector is reserved for the camera, giving the vision system a direct high-speed interface instead of using a slower USB camera path.

We selected the Raspberry Pi 3 because it gives the robot a practical balance between computing capability, GPIO access, camera support, and software flexibility. It can run higher-level autonomous logic while still controlling low-level hardware directly, which makes it suitable for a WRO robot that needs both quick reactions and visual obstacle recognition.

### 2-Cell 18650 Li-ion Battery Pack

The battery pack is the primary energy source for the robot. It is built from two 18650 Li-ion cells rated at 2000 mAh, connected as a two-cell pack to provide a higher input voltage than a single cell can supply.

In our robot, this battery pack feeds the main power path. Its output is routed to the LM2596 DC-DC converter, which steps the battery voltage down to a stable 5 V rail for the Raspberry Pi and control electronics. The same battery system also supports the motor power path through the motor driver, allowing the robot to operate from one compact onboard supply.

The two-cell configuration was chosen because it provides enough voltage headroom for buck regulation. A single Li-ion cell can fall below the level needed to generate a reliable 5 V rail, especially under load. With two cells, the LM2596 has sufficient input voltage to maintain regulation through most of the battery discharge cycle.

The 2000 mAh capacity gives the robot useful runtime while keeping the battery physically small and light enough for a mobile competition chassis. Lower mass improves acceleration, braking, and steering response, which matters in autonomous rounds where the robot repeatedly changes speed and direction.

This battery pack is therefore responsible for the robot's overall electrical endurance. A stable and adequately sized battery source helps the controller, sensors, and motors behave consistently throughout a run instead of changing performance as the cells discharge.

### LM2596 DC-DC Buck Converter

The LM2596 DC-DC converter is a step-down switching regulator used to convert the two-cell battery voltage into a regulated 5 V supply. The LM2596 is well suited for this role because it can efficiently reduce a higher input voltage without wasting as much energy as a linear regulator.

In our robot, the LM2596 module is connected directly after the battery pack. Its output is adjusted to 5 V and used as the main logic supply for the Raspberry Pi 3 and the connected electronics. This regulated rail is critical because the Raspberry Pi is sensitive to undervoltage and the sensors require a predictable supply to produce reliable readings.

The buck converter also improves power efficiency. Instead of burning excess voltage as heat, it switches energy through an inductor and feedback circuit to maintain the desired output voltage. This keeps the power system cooler and extends usable runtime from the 18650 battery pack.

We selected the LM2596 module because it is robust, widely available, adjustable, and capable of delivering the current required by the Raspberry Pi and sensor stack when properly set up. Its screw terminals and module layout also make it practical for a robot prototype, where power wiring must be serviceable and easy to verify.

This converter forms the electrical foundation of the control system. By isolating the Raspberry Pi and sensors behind a stable 5 V regulator, the robot can continue making accurate decisions even while the motors create changing load conditions during acceleration, braking, and steering.

### L298N Dual H-Bridge Motor Driver

The L298N motor driver is a dual H-bridge module designed to control two DC motors independently. Each bridge can reverse polarity across a motor, allowing the Raspberry Pi to command forward motion, reverse motion, braking behavior, and directional changes through logic input pins.

In our robot, the L298N controls both movement actuators. One channel drives the rear propulsion motor, which moves the robot forward and backward. The second channel drives the front steering motor, which turns the steering mechanism left and right. This arrangement keeps propulsion and steering electrically separate while using one compact driver module.

The Raspberry Pi sends control signals to the L298N inputs and enable pins. Direction inputs determine motor polarity, while enable control allows the software to start, stop, or modulate the motor channels. This gives the control program direct authority over speed and steering behavior without driving the motors from the Raspberry Pi pins directly.

The L298N was selected because it is simple, durable, and easy to integrate with small DC motors. It can handle higher motor current than GPIO pins and provides the polarity switching required for bidirectional control. The module also keeps motor wiring centralized, which makes testing and troubleshooting easier during robot assembly.

This driver is essential for transforming software decisions into physical motion. It lets the Raspberry Pi convert path-planning and obstacle-avoidance commands into controlled motor movement, enabling the robot to accelerate, reverse, steer, and recover from navigation corrections during a run.

### Rear Propulsion DC Motor

The rear propulsion motor is the main drive actuator of the robot. It converts electrical power from the motor driver into rotational motion that moves the robot forward or backward through the rear drivetrain.

In our robot, this motor is connected to one channel of the L298N motor driver. The Raspberry Pi controls the motor indirectly by sending direction and enable signals to the L298N. This allows the software to command forward movement, reverse movement, stopping, and speed changes while keeping the high-current motor load away from the controller pins.

The rear-drive layout gives the robot a simple and predictable motion structure. With propulsion handled at the rear and steering handled at the front, the software can treat movement as two coordinated actions: how fast the robot should move and which direction the front steering system should point.

We use a DC motor for propulsion because it provides continuous rotation, fast response, and straightforward control through an H-bridge. For a WRO robot, this is enough to produce reliable autonomous motion without requiring the complexity of more advanced motor controllers.

This motor directly determines how quickly the robot can complete track sections. Consistent propulsion helps the software maintain timing assumptions for ultrasonic measurements, camera decisions, and turns, which improves the repeatability of the full autonomous system.

### Front Steering DC Motor

The front steering motor is the actuator responsible for changing the robot's direction. Instead of using it for propulsion, the robot uses this motor to move the steering mechanism left and right.

In our robot, the front steering motor is connected to the second channel of the L298N motor driver. The Raspberry Pi controls its direction through the driver inputs, allowing the steering system to turn in both directions. This gives the robot the ability to make course corrections, avoid obstacles, and follow the required path around red and green objects.

The steering motor is mechanically linked to the front wheel assembly. When the motor turns, the steering mechanism changes the angle of the front wheels, causing the chassis to follow a curved path. This separation between steering and rear propulsion makes the robot easier to understand and tune because the two main movement tasks are handled by separate actuators.

We selected a DC motor steering approach because it is simple to drive from the existing L298N module and provides enough movement authority for a small competition robot. The bidirectional control from the H-bridge allows quick left-right corrections under software control.

This motor is central to the robot's agility. It allows the Raspberry Pi to translate sensor and camera decisions into real direction changes, helping the robot avoid obstacles, align with the track, and recover when its path begins to drift.

### IR Digital Sensors

The IR digital sensors are short-range reflective sensors used to detect color differences, line markers, or surface changes near the robot. Each module emits infrared light and measures the reflected signal, then outputs a digital state that the Raspberry Pi can read through a GPIO input.

In our robot, two IR sensors are used: one at the front and one at the rear. The front sensor helps detect markers or surface changes before the robot reaches them, while the rear sensor provides additional feedback after the robot has passed a point or when the robot is reversing. This front-rear arrangement gives the software more context than a single sensor would provide.

The sensors are connected to the Raspberry Pi as simple digital inputs. This keeps the software interface fast and reliable because the Pi only needs to read whether each sensor is active or inactive. The result can be used immediately in movement logic, especially when the robot must decide when to turn or confirm that it has crossed a marker.

We selected IR digital sensors because they are compact, inexpensive, and fast enough for real-time robot control. Their digital output reduces processing overhead and avoids the need for external analog conversion hardware.

These sensors improve local awareness close to the chassis. While the camera observes objects farther ahead and the ultrasonic sensors measure distance, the IR sensors provide immediate ground-level feedback that helps the robot time maneuvers accurately.

### HC-SR04 Ultrasonic Sensors

The HC-SR04 ultrasonic sensor is a distance-measuring module that uses sound pulses to estimate the distance to nearby objects. It sends an ultrasonic pulse from its transmitter, waits for the echo to return, and reports the result as a timed echo signal.

In our robot, two HC-SR04 modules are installed: one facing forward and one facing backward. The front sensor measures obstacles and walls in the normal driving direction, while the rear sensor gives the robot distance awareness when reversing or checking clearance behind the chassis.

Each HC-SR04 uses a trigger input and an echo output. The Raspberry Pi sends a short trigger pulse, then measures how long the echo signal remains active. The software converts that time into distance, allowing the robot to estimate how close it is to an obstacle.

We selected the HC-SR04 because it provides a simple and proven way to measure distance without relying only on camera vision. It works well for detecting nearby solid objects and gives the control program direct numerical feedback for obstacle avoidance and positioning.

The ultrasonic sensors add an important layer of redundancy to the robot. The camera can classify obstacle color and general scene information, while the HC-SR04 modules provide direct range measurements. Combining both types of sensing helps the robot make more reliable movement decisions than either sensor type could provide alone.

### Raspberry Pi CSI Camera

The Raspberry Pi CSI camera is the robot's vision sensor. It connects directly to the Raspberry Pi camera interface and provides image data for detecting colored obstacles and interpreting the path ahead.

In our robot, the camera is used to identify red and green obstacles. The software processes the camera image to determine obstacle color and position, then chooses the correct side to drive around each object. This is a key part of the robot's autonomous strategy because obstacle handling depends on visual classification, not only distance measurement.

The CSI connection gives the camera a dedicated interface to the Raspberry Pi. This is cleaner and faster than routing vision through a generic USB camera, and it leaves the GPIO pins available for sensors and motor control. The camera module is mounted so it can observe the track in front of the robot before the chassis reaches the obstacle.

We selected a Raspberry Pi CSI camera because it integrates naturally with the Raspberry Pi 3 hardware and software ecosystem. It supports real-time image capture with low overhead, which is important when the robot must react while moving.

This camera gives the robot high-level environmental awareness. The IR and ultrasonic sensors tell the robot what is close, but the camera helps it understand what kind of obstacle it is approaching and how to plan around it before contact or near-collision distance.

## Wiring Overview

The full wiring connects the two-cell battery pack to the LM2596 DC-DC converter, the converter output to the Raspberry Pi 3 5 V rail, the sensors to the Raspberry Pi GPIO pins, the CSI camera to the Raspberry Pi camera connector, and the motors to the L298N motor driver.

The L298N receives control signals from the Raspberry Pi and drives the two DC motors through its H-bridge outputs. The IR sensors provide digital signals to the Raspberry Pi. Each HC-SR04 sensor uses a trigger signal from the Raspberry Pi and returns an echo signal for distance timing. The camera uses the CSI ribbon connection instead of normal GPIO.

All control electronics share a common ground reference. This is required so the Raspberry Pi, sensors, converter, and motor driver interpret signal voltages consistently.

`WRO Robot Hardware/Pictures/finished-wiring.jpg`

## Schematic

The second page of the robot hardware schematic is shown below.

<p align="center">
  <img src="WRO%20Robot%20Hardware/Pictures/schematic-page-2.png" alt="Robot hardware schematic page 2" width="85%">
</p>

Full schematic PDF: [WRO Robot Hardware/Docs/Schematic.pdf](WRO%20Robot%20Hardware/Docs/Schematic.pdf)

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
