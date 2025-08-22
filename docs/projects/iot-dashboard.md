# IoT Dashboard Project

<div class="difficulty-badge difficulty-advanced">Advanced</div>

Create a comprehensive IoT monitoring and control dashboard that aggregates data from multiple ESP32 devices, provides real-time visualization, and enables remote management through a modern web interface.

## Project Overview

**What you'll build**: A centralized IoT dashboard system with data collection, real-time visualization, historical analysis, and device management capabilities.

**Skills you'll learn**:
- Multi-device IoT architecture
- Real-time data visualization
- WebSocket communication
- RESTful API design
- Data aggregation and storage
- Responsive dashboard design
- Device fleet management

**Estimated time**: 10-15 hours

### System Components

<div class="hw-requirements">

**Hub Device (ESP32 #1):**
- ESP32 development board
- OLED display for local status
- microSD card for data logging
- Real-time clock module (DS3231)

**Sensor Nodes (ESP32 #2-4):**
- ESP32 development boards
- Various sensors per location
- Battery pack for remote deployment
- Status LEDs

**Dashboard Sensors:**
- DHT22 (temperature/humidity)
- BMP280 (pressure)
- Light sensors (LDR)
- Motion sensors (PIR)
- Air quality sensors (optional)
- Soil moisture sensors (optional)

</div>

## System Architecture

```mermaid
graph TB
    subgraph "IoT Dashboard System"
        HUB[ESP32 Hub Controller]
        WEB[Web Dashboard]
        API[REST API Server]
        DB[Data Storage]
        SCHEDULER[Task Scheduler]
    end
    
    subgraph "Sensor Network"
        NODE1[Living Room Node<br/>Temp, Humidity, Motion]
        NODE2[Garden Node<br/>Soil, Light, Weather]
        NODE3[Garage Node<br/>Door, Temperature]
        NODE4[Bedroom Node<br/>Air Quality, Light]
    end
    
    subgraph "Client Interfaces"
        BROWSER[Web Browser]
        MOBILE[Mobile App]
        ALERTS[Alert System]
    end
    
    subgraph "External Services"
        WEATHER[Weather API]
        NOTIFICATIONS[Push Notifications]
        CLOUD[Cloud Backup]
    end
    
    NODE1 -->|WiFi/MQTT| HUB
    NODE2 -->|WiFi/MQTT| HUB
    NODE3 -->|WiFi/MQTT| HUB
    NODE4 -->|WiFi/MQTT| HUB
    
    HUB --> API
    API --> DB
    API --> WEB
    
    WEB --> BROWSER
    WEB --> MOBILE
    
    API --> WEATHER
    SCHEDULER --> ALERTS
    ALERTS --> NOTIFICATIONS
    DB --> CLOUD
