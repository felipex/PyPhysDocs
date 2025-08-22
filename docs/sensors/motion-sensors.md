# Motion Sensors with ESP32

Motion detection is crucial for security systems, automation, and interactive projects. This guide covers various motion sensor types, their interfacing with ESP32, and practical applications using MicroPython.

## Motion Sensor Types Overview

Different motion sensors use various technologies to detect movement, each with specific advantages and use cases.

```mermaid
graph TB
    MOTION[Motion Sensors] --> PIR[PIR Sensors]
    MOTION --> MICROWAVE[Microwave Sensors]
    MOTION --> DUAL[Dual Technology]
    MOTION --> ACCELEROMETER[Accelerometers]
    
    PIR --> HC_SR501[HC-SR501<br/>Standard PIR]
    PIR --> AM312[AM312<br/>Mini PIR]
    
    MICROWAVE --> RCWL[RCWL-0516<br/>Microwave Radar]
    
    DUAL --> COMBO[PIR + Microwave<br/>Reduced false alarms]
    
    ACCELEROMETER --> MPU6050[MPU6050<br/>3-axis gyro + accel]
    ACCELEROMETER --> ADXL345[ADXL345<br/>3-axis accelerometer]
