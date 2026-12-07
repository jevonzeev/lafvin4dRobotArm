# lafvin4dRobotArm

Four axis acrylic robotic arm controlled by an Arduino UNO R3, Sensor Shield v5.0, dual analog joysticks, and 4 micro servos.

A four degree of freedom black acrylic robotic arm built and programmed on an Arduino UNO R3 platform. The arm uses four micro servos for base rotation, shoulder, elbow, and claw movement, controlled in real time via a dual joystick controller.

## Hardware Components
- **Microcontroller:** Arduino UNO R3 (ATmega328P) + Sensor Shield v5.0
- **Actuators:** 4x MG90S / SG90 micro servo motors
- **Input Controller:** Dual two axis analog joystick module assembly
- **Frame & Hardware:** Black acrylic chassis, M3 machine screws, M3 nylon lock nuts, and brass standoffs
- **Optional Wireless:** Bluetooth module header support via Sensor Shield v5.0

## Features
- Real time manual control of all 4 axes using dual analog joysticks
- Custom servo angle limits and smoothing to prevent mechanical binding at pivot joints
- Modular wiring through the Sensor Shield v5.0 for clean power and signal routing

## Build & Calibration Notes
- **Pivot Joints:** Secured with M3×10mm screws and M3 nylon lock nuts tightened just enough to eliminate play while keeping linkages free moving.
- **Servo Centering:** Servos centered to `90°` prior to attaching servo horns so full range of motion stays within safe mechanical limits.
