# lafvin4dRobotArm

Four-axis acrylic robotic arm controlled by an Arduino UNO R3, Sensor Shield v5.0, dual analog joysticks, and 4 micro servos.

A four-degree-of-freedom black acrylic robotic arm built and programmed on an Arduino UNO R3 platform. The arm uses four micro servos for base rotation, shoulder, elbow, and claw movement, controlled in real time via a dual-joystick controller.

## Hardware Components

- **Microcontroller:** Arduino UNO R3 (ATmega328P) + Sensor Shield v5.0
- **Actuators:** 4x MG90S / SG90 micro servo motors
- **Input Controller:** Dual two-axis analog joystick module assembly
- **Frame & Hardware:** Black acrylic chassis, M3 machine screws, M3 nylon lock nuts, and brass standoffs
- **Optional Wireless:** Bluetooth module header support via Sensor Shield v5.0

## Features

- Real-time manual control of all 4 axes using dual analog joysticks
- Custom servo angle limits and smoothing to prevent mechanical binding at pivot joints
- Modular wiring through the Sensor Shield v5.0 for clean power and signal routing

## Assembly Documentation

### Base Assembly

![Base Assembly](doc/1.jpeg)

- Begin by assembling the acrylic base plate and attaching the base rotation servo. Ensure the servo is centered before securing it.

### Arm Structure

![Arm Structure](doc/2.jpeg)

- Assemble the main acrylic linkages for the shoulder and elbow joints. Attach the servos for these joints according to the manufacturer's instructions.

### Controller Wiring

![Controller Wiring](doc/3.jpeg)

- Connect the dual analog joysticks to the Sensor Shield. Pay close attention to the pinout (GND, VCC, VRx, VRy) to ensure correct joystick mapping.

### System Integration

![System Wiring](doc/4.jpeg)

- Connect all four servos to the appropriate pins on the Sensor Shield. Route the wires neatly using the provided cable management slots in the acrylic chassis. Connect the Arduino to your computer via USB to upload the code.

## Build & Calibration Notes

- **Pivot Joints:** Secured with M3×10mm screws and M3 nylon lock nuts tightened just enough to eliminate play while keeping linkages free-moving.
- **Servo Centering:** Servos centered to `90°` prior to attaching servo horns so the full range of motion stays within safe mechanical limits.
