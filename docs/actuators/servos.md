# Servo Motors with ESP32

Servo motors are precise actuators that can rotate to specific angles or maintain continuous rotation. They're essential for robotics, camera gimbals, robotic arms, and any application requiring accurate position control. This guide covers servo control with ESP32 and MicroPython.

## Understanding Servo Motors

Servo motors are closed-loop systems with built-in position feedback, making them ideal for precise angular control.

### Types of Servo Motors

```mermaid
graph TB
    SERVOS[Servo Motors] --> STANDARD[Standard Servos]
    SERVOS --> CONTINUOUS[Continuous Rotation]
    SERVOS --> LINEAR[Linear Servos]
    
    STANDARD --> MICRO[Micro Servos<br/>SG90, MG90S]
    STANDARD --> STANDARD_SIZE[Standard Size<br/>MG995, MG996R]
    STANDARD --> LARGE[Large Servos<br/>High torque]
    
    CONTINUOUS --> MODIFIED[Modified Standard<br/>360° rotation]
    CONTINUOUS --> DEDICATED[Purpose-built<br/>Continuous rotation]
    
    LINEAR --> ACTUATOR[Linear Actuators<br/>Push/pull motion]
