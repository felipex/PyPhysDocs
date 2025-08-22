# Robot Car Project

<div class="difficulty-badge difficulty-intermediate">Intermediate</div>

Build an autonomous robot car that can navigate obstacles, follow lines, and be controlled remotely via WiFi. This project combines multiple sensors, motor control, and wireless communication.

## Project Overview

**What you'll build**: A smart robot car with obstacle avoidance, line following, and remote control capabilities.

**Skills you'll learn**:
- Motor driver control
- Ultrasonic sensor integration
- Line following algorithms
- Remote control via web interface
- Real-time sensor data processing

**Estimated time**: 6-8 hours

### Components Required

<div class="hw-requirements">

**Essential Components:**
- ESP32 development board
- Robot car chassis with wheels
- DC motors (2-4 depending on chassis)
- Motor driver module (L298N or similar)
- Ultrasonic sensor (HC-SR04)
- Line following sensors (IR sensors)
- Servo motor for sensor mounting
- Battery pack
- Jumper wires

**Optional Enhancements:**
- Camera module for FPV
- Accelerometer/gyroscope
- RGB LEDs for status indication
- Speaker for audio feedback

</div>

## System Features

### Core Functions
- **Obstacle Avoidance**: Uses ultrasonic sensor to detect and avoid obstacles
- **Line Following**: IR sensors detect lines for autonomous navigation
- **Remote Control**: WiFi-based web interface for manual control
- **Speed Control**: Variable motor speeds for precise movement

### Control Modes
1. **Manual Mode**: Direct control via web interface
2. **Obstacle Avoidance**: Autonomous navigation avoiding obstacles
3. **Line Following**: Follows black lines on white surface
4. **Exploration**: Combines sensors for room mapping

## Circuit Connections

```python
# Motor Driver Connections
motor_left_forward = Pin(18, Pin.OUT)
motor_left_backward = Pin(19, Pin.OUT)
motor_right_forward = Pin(21, Pin.OUT)
motor_right_backward = Pin(22, Pin.OUT)

# Ultrasonic Sensor
trigger = Pin(5, Pin.OUT)
echo = Pin(23, Pin.IN)

# Line Following Sensors
left_sensor = Pin(34, Pin.IN)
right_sensor = Pin(35, Pin.IN)

# Servo for sensor mount
servo = PWM(Pin(2), freq=50)
```

## Basic Control Code

```python
from machine import Pin, PWM
import time

class RobotCar:
    def __init__(self):
        # Initialize motors
        self.motor_lf = Pin(18, Pin.OUT)
        self.motor_lb = Pin(19, Pin.OUT)
        self.motor_rf = Pin(21, Pin.OUT)
        self.motor_rb = Pin(22, Pin.OUT)
        
        # Initialize sensors
        self.trigger = Pin(5, Pin.OUT)
        self.echo = Pin(23, Pin.IN)
        
    def move_forward(self):
        self.motor_lf.on()
        self.motor_lb.off()
        self.motor_rf.on()
        self.motor_rb.off()
        
    def move_backward(self):
        self.motor_lf.off()
        self.motor_lb.on()
        self.motor_rf.off()
        self.motor_rb.on()
        
    def turn_left(self):
        self.motor_lf.off()
        self.motor_lb.on()
        self.motor_rf.on()
        self.motor_rb.off()
        
    def turn_right(self):
        self.motor_lf.on()
        self.motor_lb.off()
        self.motor_rf.off()
        self.motor_rb.on()
        
    def stop(self):
        self.motor_lf.off()
        self.motor_lb.off()
        self.motor_rf.off()
        self.motor_rb.off()
        
    def measure_distance(self):
        # Send trigger pulse
        self.trigger.off()
        time.sleep_us(2)
        self.trigger.on()
        time.sleep_us(10)
        self.trigger.off()
        
        # Measure echo duration
        start_time = time.ticks_us()
        while self.echo.value() == 0:
            pass
        pulse_start = time.ticks_us()
        
        while self.echo.value() == 1:
            pass
        pulse_end = time.ticks_us()
        
        # Calculate distance in cm
        pulse_duration = time.ticks_diff(pulse_end, pulse_start)
        distance = pulse_duration * 0.034 / 2
        
        return distance

# Initialize robot
robot = RobotCar()

# Obstacle avoidance loop
while True:
    distance = robot.measure_distance()
    
    if distance > 20:  # Clear path
        robot.move_forward()
    else:  # Obstacle detected
        robot.stop()
        time.sleep(0.5)
        robot.turn_right()
        time.sleep(1)
    
    time.sleep(0.1)
```

## Try It Yourself

!!! tip "Simulator Options"
    - [Wokwi Robot Car Simulator](https://wokwi.com/projects/new/micropython-esp32)
    - [Tinkercad Robot Circuit](https://www.tinkercad.com/circuits)

## Next Steps

1. **Add Web Control Interface**: Create HTTP server for remote control
2. **Implement Line Following**: Use IR sensors for line tracking
3. **Add Camera Module**: Stream video for FPV control
4. **Create Mobile App**: Develop smartphone control interface
5. **Advanced Navigation**: Implement SLAM for mapping