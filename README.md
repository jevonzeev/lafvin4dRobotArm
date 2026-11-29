# lafvin4dRobotArm
4-DOF acrylic robotic arm controlled by an Arduino UNO R3, Sensor Shield v5.0, dual analog joysticks, and 4 micro servos.
# 4-DOF Acrylic Robotic Arm (Arduino + Dual Joystick Control)

A 4-degree-of-freedom (4-DOF) black acrylic robotic arm built and programmed on an Arduino UNO R3 platform[cite: 1]. The arm uses four micro servos for base rotation, shoulder, elbow, and claw actuation, controlled in real time via a dual-joystick controller[cite: 1, 2].

## Hardware Components
- **Microcontroller:** Arduino UNO R3 (ATmega328P) + Sensor Shield v5.0[cite: 1]
- **Actuators:** 4x MG90S / SG90 micro servo motors[cite: 1, 2]
- **Input Controller:** Dual 2-axis analog joystick module assembly[cite: 1]
- **Frame & Hardware:** Laser-cut black acrylic chassis, M3 machine screws, M3 nylon lock nuts, and brass standoffs[cite: 1, 3]
- **Optional Wireless:** Bluetooth module header support via Sensor Shield v5.0[cite: 1]

## Features
- Real-time manual control of all 4 axes using dual analog joysticks[cite: 1]
- Custom servo angle limits and smoothing to prevent mechanical binding at pivot joints[cite: 3]
- Modular wiring through the Sensor Shield v5.0 for clean power and signal routing[cite: 1]

## Build & Calibration Notes
- **Pivot Joints:** Secured with M3×10mm screws and M3 nylon lock nuts tightened just enough to eliminate play while keeping linkages free-moving[cite: 3].
- **Servo Centering:** Servos centered to `90°` prior to attaching servo horns so full range of motion stays within safe mechanical limits.
