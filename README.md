# Home Automation Model

A 3D-printed Home Automation demonstration model designed to introduce students to Internet of Things (IoT) concepts through a practical smart home implementation.

The system is powered by an ESP32 and uses the ESP RainMaker platform to provide cloud connectivity, mobile app control, scheduling, device automation, WiFi provisioning, and remote monitoring. The model demonstrates how modern smart homes can automate appliances and environmental monitoring using wireless communication and cloud services.

---

# Project Overview

This project was built as an educational demonstration platform to help students understand:

* Internet of Things (IoT)
* Smart Home Automation
* Cloud-Based Device Control
* Mobile App Integration
* WiFi Provisioning
* Sensor Monitoring
* Scheduled Automation
* Remote Appliance Control

The entire system is integrated into a miniature house model containing multiple rooms, lighting elements, environmental sensors, and water pumping systems.

<p align="center">
<img src="images/3D_model.jpg" width="800">
</p>

---

# Features

## Smart Appliance Control

The model supports cloud-controlled appliances through ESP RainMaker.

Examples include:

* Room Lighting
* Decorative Lighting
* Water Pump
* Relay Controlled Devices
* Future Smart Appliances

All devices can be controlled from:

* Mobile App
* Cloud Dashboard
* Automation Rules
* Scheduled Tasks

---

## WiFi Provisioning

The ESP32 supports onboarding without code modification.

Features:

* First-Time WiFi Setup
* Device Registration
* Automatic Cloud Linking
* Reconfiguration Support

Students can experience how commercial IoT devices are configured.

---

## ESP RainMaker Integration

The project uses the ESP RainMaker ecosystem.

Capabilities include:

* Device Discovery
* Cloud Synchronization
* Remote Control
* Device Grouping
* Scene Creation
* Scheduling
* Automation Rules
* OTA Firmware Updates

---

## Environmental Monitoring

The model monitors indoor environmental conditions.

Measured parameters include:

* Temperature
* Humidity

These values are uploaded to the cloud and displayed on the local interface.

---

## Water Tank Monitoring

The rooftop water tank demonstrates:

* Water Storage
* Pump Automation
* Tank Level Monitoring

This provides a practical example of automated utility management.

---

## Local User Interface

The model contains an OLED-based interface for:

* Device Status
* Sensor Readings
* WiFi Status
* Setup Information
* Configuration Feedback

Students can observe local operation even without the mobile application.

---

# Hardware Used

| Component               | Purpose                             |
| ----------------------- | ----------------------------------- |
| ESP32 Development Board | Main Controller                     |
| OLED Display            | Local Interface                     |
| Relay Module            | Appliance Switching                 |
| DHT11/DHT22             | Temperature & Humidity Monitoring   |
| Water Tank Model        | Water Management Demonstration      |
| Mini Water Pump         | Automated Water Control             |
| LEDs                    | Room Lighting                       |
| Push Buttons            | Local Control & Setup               |
| ESP RainMaker Platform  | Cloud Connectivity                  |
| 3D Printed House        | Educational Demonstration Structure |

---

# System Architecture

```text
Mobile App
     │
     ▼
ESP RainMaker Cloud
     │
     ▼
ESP32 Controller
     │
 ┌───┼───────────┐
 │   │           │
 ▼   ▼           ▼
Relay OLED    Sensors
 │
 ▼
Pump / Lights
```

---

# ESP RainMaker Features Demonstrated

## Device Registration

The ESP32 automatically registers itself as a smart device.

Information synchronized:

* Device Name
* Device Type
* Status
* Control Parameters

---

## Cloud Control

Users can remotely control appliances from anywhere.

Example:

```text
Turn Living Room Light ON
```

Command Flow:

```text
Mobile App
      ↓
RainMaker Cloud
      ↓
ESP32
      ↓
Relay Output
      ↓
Light ON
```

---

## Scheduling

One of the most important demonstrations is scheduled automation.

Example:

```text
Turn Pump ON at 6:00 PM
Turn Pump OFF at 6:05 PM
```

or

```text
Turn Lights ON at Sunset
Turn Lights OFF at Midnight
```

The scheduling engine is handled directly by RainMaker.

---

## Scene Automation

Students can create predefined scenes.

Example:

### Night Mode

```text
Bedroom Light = ON
Pump = OFF
Decorative LEDs = ON
```

### Away Mode

```text
All Lights OFF
Pump OFF
Monitoring Active
```

---

# WiFi Setup Process

The project demonstrates real-world IoT provisioning.

## First Boot

The ESP32 enters setup mode.

The user opens:

```text
ESP RainMaker App
```

and scans for nearby devices.

---

## Device Discovery

The device appears automatically.

Example:

```text
Home Automation Model
```

---

## WiFi Credential Transfer

The application securely transfers:

```text
SSID
Password
```

to the ESP32.

---

## Cloud Registration

After successful connection:

```text
ESP32 → RainMaker Cloud
```

The device becomes available remotely.

---

# Local Display System

The OLED interface provides system feedback.

Possible display screens:

## Startup Screen

```text
CONNECTING
TO WIFI
```

---

## Connected Screen

```text
WIFI
CONNECTED
```

---

## Sensor Screen

```text
Temp : 29°C
Hum  : 74%
```

---

## Device Status Screen

```text
Pump : ON
Light: OFF
```

---

# Sensor Monitoring

## Temperature Monitoring

Used for:

* Smart Home Demonstration
* Climate Awareness
* Data Visualization

---

## Humidity Monitoring

Used for:

* Environmental Monitoring
* Weather Awareness
* Automation Trigger Demonstration

---

# Water Automation Demonstration

The rooftop tank demonstrates automatic water handling.

## Process

```text
Tank Level Low
       ↓
Pump Activated
       ↓
Tank Filling
       ↓
Tank Full
       ↓
Pump Disabled
```

This provides students with a real-world automation example commonly found in smart buildings.

---

# Educational Objectives

Students can learn:

## IoT Concepts

* Sensors
* Actuators
* Cloud Computing
* Remote Monitoring

---

## Smart Home Technology

* Device Networking
* Home Automation
* Scheduling
* Automation Rules

---

## Embedded Systems

* ESP32 Programming
* GPIO Control
* Sensor Interfacing

---

## Cloud Platforms

* ESP RainMaker
* Device Provisioning
* Remote Control
* OTA Concepts

---

# Repository Structure

```text
Home_Automation_Model/
│
├── Home_Automation_Model.ino
├── callback.ino
├── display.ino
├── push.ino
├── reset.ino
├── startup.ino
│
├── images/
│   └── 3D_model.jpg
│
├── docs/
│   ├── RainMaker_Setup.md
│   ├── WiFi_Provisioning.md
│   ├── Device_Control.md
│   ├── Automation_Rules.md
│   ├── Scheduling_System.md
│   └── Hardware_Architecture.md
│
└── README.md
```

---

# Suggested Additional Documentation

To keep the main README clean while still providing full technical details, create these files:

## docs/RainMaker_Setup.md

Include:

* ESP RainMaker Account Creation
* Node Registration
* Device Pairing
* Cloud Configuration

---

## docs/WiFi_Provisioning.md

Include:

* First Boot Process
* QR Pairing
* BLE Provisioning
* Reconfiguration Procedure

---

## docs/Scheduling_System.md

Include:

* Schedule Creation
* Examples
* Time Synchronization
* Automation Rules

---

## docs/Automation_Rules.md

Include:

* Conditional Logic
* Scene Creation
* Smart Home Examples

---

## docs/Hardware_Architecture.md

Include:

* Wiring Diagram
* Pin Mapping
* Power Distribution
* Mechanical Design

---

# Applications

This project can be used for:

* STEM Education
* IoT Demonstrations
* Smart Home Training
* ESP32 Workshops
* University Projects
* Science Exhibitions
* Robotics Competitions
* Technology Awareness Programs

---

# Future Improvements

Potential upgrades include:

* Voice Assistant Integration
* Energy Monitoring
* Mobile Notifications
* Smart Security System
* Occupancy Detection
* MQTT Integration
* Solar Power Monitoring
* AI-Based Automation
* Smart Irrigation Control

---

# Author

**Fazle Elahi Tonmoy**

Areas of Interest:

* Robotics
* IoT Systems
* Embedded Development
* Automation Technologies
* STEM Education

---

# License

MIT License

```text
MIT License © Fazle Elahi Tonmoy
```
