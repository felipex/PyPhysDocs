# Projeto Controlador Casa Inteligente

<div class="difficulty-badge difficulty-advanced">Avançado</div>

Construa um sistema abrangente de automação residencial inteligente que controla luzes, monitora condições ambientais e fornece acesso remoto via interface web e integração com aplicativo móvel.

## Visão Geral do Projeto

**O que você construirá**: Um controlador central de casa inteligente com interface web, monitoramento de sensores, controle de dispositivos e regras de automação.

**Habilidades que você aprenderá**:
- Desenvolvimento de servidor web
- Protocolos de automação residencial
- Comunicação tempo real (WebSockets)
- Integração com aplicativo móvel
- Gerenciamento de banco de dados
- Segurança e autenticação
- Lógica de automação e agendamento

**Tempo estimado**: 8-12 horas

### Componentes Necessários

<div class="hw-requirements">

**Componentes Essenciais:**
- Placa de desenvolvimento ESP32
- Módulo relé (4 canais)
- Sensor temperatura/umidade DHT22
- Sensor de movimento PIR
- LDR (Resistor Dependente de Luz)
- Fita LED RGB ou LEDs individuais
- Botões (2-3 peças)
- Display OLED (0.96" SSD1306)
- Módulo cartão microSD (opcional)
- Protoboard e fios jumper

**Integração Residencial:**
- Módulos relé AC/DC para chaveamento alta tensão
- Tomadas inteligentes para dispositivos existentes
- Fitas LED para iluminação ambiente
- Sensores porta/janela
- Sensores fumaça/gás

</div>

## Arquitetura do Sistema

```mermaid
graph TB
    subgraph "ESP32 Smart Home Hub"
        CORE[ESP32 Core Controller]
        WEB[Web Server]
        API[REST API]
        SCHEDULER[Task Scheduler]
        STORAGE[Local Storage]
    end
    
    subgraph "Sensors"
        TEMP[Temperature/Humidity]
        MOTION[Motion Detection]
        LIGHT[Light Sensor]
        DOOR[Door Sensors]
    end
    
    subgraph "Actuators"
        RELAY[Relay Controls]
        LED[LED Lighting]
        SERVO[Servo Motors]
        SPEAKER[Audio Alerts]
    end
    
    subgraph "External Interfaces"
        MOBILE[Mobile App]
        CLOUD[Cloud Services]
        VOICE[Voice Assistant]
        MQTT_BROKER[MQTT Broker]
    end
    
    CORE --> TEMP
    CORE --> MOTION
    CORE --> LIGHT
    CORE --> DOOR
    
    CORE --> RELAY
    CORE --> LED
    CORE --> SERVO
    CORE --> SPEAKER
    
    WEB --> MOBILE
    API --> CLOUD
    SCHEDULER --> MQTT_BROKER
    
    MOBILE --> VOICE
