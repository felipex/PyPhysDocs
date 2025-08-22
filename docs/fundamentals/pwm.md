# Pulse Width Modulation (PWM) with ESP32

PWM is a powerful technique for controlling analog-like outputs using digital signals. This comprehensive guide covers PWM theory, implementation, and practical applications with ESP32 and MicroPython.

## Understanding PWM

PWM generates a square wave with a variable duty cycle to control average power delivered to a load.

**Key PWM Parameters:**
- **Frequency**: How fast the signal repeats (Hz)
- **Duty Cycle**: Percentage of time the signal is HIGH (0-100%)
- **Period**: Time for one complete cycle (1/frequency)

```mermaid
graph TB
    subgraph "PWM Signal Characteristics"
        A[PWM Signal] --> B[Frequency<br/>Determines switching rate]
        A --> C[Duty Cycle<br/>Controls average voltage]
        A --> D[Resolution<br/>Precision of control]
    end
    
    subgraph "Duty Cycle Examples"
        E[10% Duty<br/>Mostly OFF] --> F[50% Duty<br/>Half power]
        F --> G[90% Duty<br/>Mostly ON]
    end
