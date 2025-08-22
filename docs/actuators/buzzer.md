# Buzzers and Sound Generation with ESP32

Buzzers provide audio feedback and alerts in physical computing projects. This comprehensive guide covers different buzzer types, sound generation techniques, and musical applications with ESP32 and MicroPython.

## Buzzer Types Overview

Different buzzers offer various capabilities for sound generation and control.

```mermaid
graph TB
    BUZZERS[Buzzers] --> PASSIVE[Passive Buzzers]
    BUZZERS --> ACTIVE[Active Buzzers]
    BUZZERS --> SPEAKERS[Small Speakers]
    
    PASSIVE --> PWM_CONTROL[PWM Controlled<br/>Variable frequency]
    PASSIVE --> MUSICAL[Musical tones<br/>Melodies possible]
    
    ACTIVE --> FIXED_FREQ[Fixed frequency<br/>Simple on/off]
    ACTIVE --> EASY_USE[Easy to use<br/>No PWM needed]
    
    SPEAKERS --> QUALITY[Better sound quality<br/>Wider frequency range]
    SPEAKERS --> AMPLIFIER[May need amplifier<br/>for higher volume]
