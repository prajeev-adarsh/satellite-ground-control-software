# satellite-ground-control-software

# 🛰️ CanSat Ground Control Software

> **A browser-based, real-time Ground Control Station (GCS) for CanSat mission monitoring, telemetry visualization, mission control, and data analysis.**

[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react\&logoColor=white)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-Strict-3178C6?logo=typescript\&logoColor=white)](https://www.typescriptlang.org/)
[![Three.js](https://img.shields.io/badge/Three.js-3D%20Visualization-black?logo=three.js)](https://threejs.org/)
[![Leaflet](https://img.shields.io/badge/Leaflet-GPS%20Mapping-199900?logo=leaflet\&logoColor=white)](https://leafletjs.com/)
[![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite\&logoColor=white)](https://vite.dev/)
[![Vercel](https://img.shields.io/badge/Deployed%20on-Vercel-black?logo=vercel)](https://vercel.com/)
[![License](https://img.shields.io/badge/Project-Academic%20%2F%20Internship-blue)](#)

---

## 🌐 Live Demo

**Live Application:**
https://can-sat-ground-control-software-umber.vercel.app/

The application is deployed as a web-based Ground Control Software and can be accessed directly through a modern browser.

> **Note:** The current demonstration operates primarily in **Simulation Mode** because physical CanSat hardware was not available during development. The architecture also includes optional Web Serial support for future hardware integration.

---

## 📌 Project Overview

The **CanSat Ground Control Software (GCS)** is a browser-based mission monitoring and control platform developed for CanSat missions.

The system provides a centralized dashboard through which an operator can monitor simulated or serial telemetry, visualize mission parameters, observe GPS position, analyze three-dimensional orientation, monitor a camera feed, inspect telemetry packets, issue mission commands, detect mission faults, and export mission data.

The software was designed around a **modular architecture** so that telemetry acquisition, processing, storage, visualization, command handling, and data export remain logically separated.

The central telemetry store acts as the common data source for the dashboard modules, allowing all visualization components to remain synchronized with incoming mission data.

---

# 🎯 Objectives

The primary objectives of the project are:

* Develop a professional browser-based CanSat Ground Control Station.
* Display mission telemetry in real time.
* Provide centralized mission monitoring through a single dashboard.
* Visualize telemetry using live graphs.
* Track CanSat GPS position and movement.
* Provide real-time 3D orientation visualization.
* Integrate live camera monitoring.
* Maintain a chronological telemetry packet log.
* Provide mission control commands.
* Implement automated four-digit mission error detection.
* Export telemetry and mission logs for post-mission analysis.
* Support both simulation and future hardware-based telemetry.
* Deploy the completed application as a publicly accessible web application.

---

# 🛰️ System Architecture

The overall software architecture follows a centralized telemetry-processing approach.

```text
                         ┌─────────────────────────┐
                         │     TELEMETRY SOURCE    │
                         │                         │
                         │  Simulation / WebSerial │
                         └────────────┬────────────┘
                                      │
                                      ▼
                         ┌─────────────────────────┐
                         │ Telemetry Parser Service│
                         └────────────┬────────────┘
                                      │
                                      ▼
                         ┌─────────────────────────┐
                         │     TELEMETRY STORE     │
                         │   Central State Manager │
                         └────────────┬────────────┘
                                      │
             ┌────────────┬───────────┼───────────┬────────────┐
             ▼            ▼           ▼           ▼            ▼
        Dashboard      Graphs       GPS        3D View      Camera
             │            │           │           │            │
             └────────────┴───────────┴───────────┴────────────┘
                                      │
                                      ▼
                         ┌─────────────────────────┐
                         │ Mission Commands &      │
                         │ Data Export System      │
                         └─────────────────────────┘
```

---

# ✨ Major Features

## 1. 📊 Real-Time Telemetry Dashboard

The dashboard continuously displays mission parameters including:

* Altitude
* Pressure
* Temperature
* Battery Voltage
* Descent Rate
* Latitude
* Longitude
* Roll
* Pitch
* Yaw
* Mission Phase
* Flight Mode
* Error Code

Telemetry values are updated automatically as new packets enter the central telemetry store.

---

## 2. 📈 Live Telemetry Graphs

The graph subsystem provides synchronized visualization of important mission parameters.

Implemented graphs include:

* Altitude
* Pressure
* Temperature
* Battery Voltage
* Descent Rate

The graph system maintains rolling visualization windows for smooth real-time performance while preserving a larger telemetry history for mission export.

---

## 3. 🗺️ GPS Tracking

The GPS subsystem uses **Leaflet** to provide interactive mission tracking.

Features include:

* Live position marker
* Latitude and longitude display
* Mission trail
* Automatic map centering
* Satellite information
* GPS status indication
* Interactive map controls

The system supports a mission trail containing historical position information for improved situational awareness.

---

## 4. 🧭 3D Orientation Visualization

A Three.js-based three-dimensional CanSat model provides an intuitive visualization of payload attitude.

The model responds to:

* Roll
* Pitch
* Yaw

Features include:

* 3D CanSat model
* Reference axes
* Smooth rotation interpolation
* Camera controls
* Reset View
* Expanded visualization
* Numerical attitude readouts

The visualization uses a high-frequency rendering loop so that low-rate telemetry updates can still produce smooth visual motion.

---

## 5. 📹 Camera Monitoring

The Camera Module uses the browser's **MediaDevices API**.

Supported functionality includes:

* Camera device detection
* Camera selection
* Live video preview
* Start camera
* Stop camera
* Camera status indication
* Device switching
* Automatic media-track cleanup

The implementation is independent of the telemetry system, allowing camera operation without interrupting mission monitoring.

---

## 6. 📡 Connection Management

The Connection Manager provides two operating modes:

### Simulation Mode

The application can automatically operate using internally generated telemetry.

This allows the complete dashboard to be demonstrated without physical CanSat hardware.

### Live Serial Mode

The software also supports optional browser-based serial communication through the Web Serial API.

```text
Simulation
    │
    └──────────────┐
                   ▼
              Telemetry
                   ▲
                   │
    ┌──────────────┘
    │
Web Serial Hardware
```

If the serial connection is unavailable, canceled, denied, or disconnected, the system can fall back to Simulation Mode.

---

# 🚨 4-Digit Mission Error Code

The software includes an automated four-digit mission error monitoring system.

Each digit represents the condition of a different subsystem:

| Digit | Subsystem           | `0`            | `1`         |
| ----: | ------------------- | -------------- | ----------- |
|     1 | Descent Rate        | Safe / Nominal | Unsafe      |
|     2 | GPS                 | Available      | Unavailable |
|     3 | Payload Separation  | Nominal        | Failure     |
|     4 | Emergency Parachute | Inactive       | Activated   |

### Example Codes

| Code   | Meaning                                 |
| ------ | --------------------------------------- |
| `0000` | All systems nominal                     |
| `1000` | Descent-rate fault                      |
| `0100` | GPS unavailable                         |
| `0010` | Payload separation fault                |
| `0001` | Emergency parachute active              |
| `1111` | Multiple/all monitored fault conditions |

The error code is displayed in the Mission Overview and associated with telemetry packet and mission event logging.

---

# 🎮 Mission Control

The Mission Control subsystem provides operator command functionality for mission operations.

Supported command concepts include:

* Payload separation
* Emergency parachute deployment
* Redundant system activation

Critical operations are designed with confirmation mechanisms to reduce accidental activation.

Mission commands are also recorded in the mission event history.

> In the current project demonstration, commands are primarily evaluated within the software/simulation environment because physical flight hardware was not available.

---

# 📋 Packet Logging

Every processed telemetry packet can be recorded in the Packet Log.

The logging system supports information such as:

* Packet number
* Timestamp
* Mission phase
* Flight mode
* Telemetry values
* Error code
* Mission events

This provides a chronological record useful for:

* Debugging
* Mission monitoring
* Post-flight analysis
* Report preparation
* Data archival

---

# 💾 Data Export

The application provides mission data export capabilities.

## Telemetry CSV Export

Telemetry can be exported using a structured CSV format containing:

```text
PACKET_NUMBER
TIMESTAMP
MISSION_PHASE
FLIGHT_MODE
ALTITUDE
PRESSURE
TEMPERATURE
BATTERY_VOLTAGE
DESCENT_RATE
LATITUDE
LONGITUDE
ROLL
PITCH
YAW
ERROR_CODE
```

## Mission Log Export

Mission events can also be exported as a text-based mission log.

The mission log can contain:

* Connection events
* Mission state changes
* Operator commands
* Fault events
* System notifications

---

# 🧱 Technology Stack

| Technology                | Purpose                                 |
| ------------------------- | --------------------------------------- |
| **React 19**              | User interface                          |
| **TypeScript**            | Strongly typed application development  |
| **Vite**                  | Development and production build system |
| **Tailwind CSS**          | Interface styling                       |
| **Three.js**              | 3D orientation visualization            |
| **Leaflet**               | GPS mapping                             |
| **Recharts**              | Telemetry graphs                        |
| **TanStack Router/Start** | Application routing                     |
| **Radix UI**              | UI primitives                           |
| **Lucide Icons**          | Interface icons                         |
| **Web Serial API**        | Optional hardware communication         |
| **MediaDevices API**      | Camera integration                      |
| **Git**                   | Version control                         |
| **GitHub**                | Source-code repository                  |
| **Vercel**                | Cloud deployment                        |

---

# 📁 Project Structure

```text
CanSat-Ground-Control-Software/
│
├── public/
│   ├── favicon.svg
│   ├── favicon.ico
│   └── robots.txt
│
├── src/
│   │
│   ├── components/
│   │   ├── gcs/
│   │   │   ├── CameraPanel.tsx
│   │   │   ├── ControlBar.tsx
│   │   │   ├── Footer.tsx
│   │   │   ├── GpsPanel.tsx
│   │   │   ├── GraphsPanel.tsx
│   │   │   ├── Header.tsx
│   │   │   ├── LiveChart.tsx
│   │   │   ├── MissionControls.tsx
│   │   │   ├── MissionOverview.tsx
│   │   │   ├── OrientationPanel.tsx
│   │   │   ├── PacketLog.tsx
│   │   │   ├── Panel.tsx
│   │   │   ├── StatField.tsx
│   │   │   ├── StatusLed.tsx
│   │   │   └── TelemetryCard.tsx
│   │   │
│   │   └── ui/
│   │
│   ├── constants/
│   │
│   ├── hooks/
│   │   ├── useCameraStream.ts
│   │   ├── useConnection.ts
│   │   ├── useCsvExporter.ts
│   │   ├── useGpsMap.ts
│   │   ├── useGraphSystem.ts
│   │   ├── useMissionControl.ts
│   │   ├── useOrientation3D.ts
│   │   └── useTelemetry.ts
│   │
│   ├── services/
│   │   ├── commandService.ts
│   │   ├── connectionManagerService.ts
│   │   ├── csvExportService.ts
│   │   ├── dummyTelemetryGenerator.ts
│   │   ├── errorCodeService.ts
│   │   ├── graphExportService.ts
│   │   ├── telemetryParserService.ts
│   │   └── webSerialService.ts
│   │
│   ├── store/
│   │   └── telemetryStore.ts
│   │
│   ├── types/
│   │
│   ├── utils/
│   │
│   ├── routes/
│   │
│   └── styles.css
│
├── README.md
├── USER_GUIDE.md
├── DEVELOPER_GUIDE.md
├── package.json
├── tsconfig.json
├── vite.config.ts
└── bun.lock
```

---

# 🔄 Software Workflow

```text
START
  │
  ▼
Initialize Application
  │
  ▼
Initialize UI Components
  │
  ▼
Establish Connection
(Simulation / Web Serial)
  │
  ▼
Receive Telemetry Packet
  │
  ▼
Validate & Parse Packet
  │
  ▼
Update Telemetry Store
  │
  ├──────────────┬───────────────┬──────────────┐
  ▼              ▼               ▼              ▼
Dashboard      Graphs           GPS       3D Orientation
  │              │               │              │
  └──────────────┴───────────────┴──────────────┘
                         │
                         ▼
                    Packet Log
                         │
                         ▼
                 Check Commands
                    │       │
                   Yes      No
                    │       │
                    ▼       │
              Send Command  │
                    │       │
                    └───┬───┘
                        ▼
                 Continue Loop
```

---

# 🧪 Testing and Verification

The project was verified throughout development using TypeScript type checking and production builds.

### TypeScript Verification

```bash
./node_modules/.bin/tsc --noEmit
```

The final implementation was verified with **0 TypeScript errors**.

### Production Build

```bash
npm run build
```

The production build completed successfully.

### Functional Testing

The following major subsystems were tested:

* [x] Dashboard
* [x] Telemetry monitoring
* [x] Live graphs
* [x] GPS tracking
* [x] 3D orientation
* [x] Camera streaming
* [x] Packet logging
* [x] Mission controls
* [x] Error code generation
* [x] CSV export
* [x] Mission log export
* [x] Simulation mode
* [x] Web Serial integration
* [x] Connection fallback
* [x] Production deployment

---

# 🖥️ Running the Project Locally

## Prerequisites

Install:

* Node.js
* npm

Verify the installation:

```bash
node -v
npm -v
```

## Clone the Repository

```bash
git clone https://github.com/prajeev-adarsh/CanSat-Ground-Control-Software.git
```

Enter the project directory:

```bash
cd CanSat-Ground-Control-Software
```

## Install Dependencies

```bash
npm install
```

## Start Development Server

```bash
npm run dev
```

The application will normally be available at:

```text
http://localhost:8080/
```

Open the displayed local URL in a modern browser.

---

# 🌐 Production Deployment

The project is deployed using Vercel.

**Live Website:**

https://can-sat-ground-control-software-umber.vercel.app/

The application can therefore be demonstrated without installing the project locally.

---

# 📦 Mission Data Architecture

The project uses a centralized telemetry history capable of retaining up to **10,000 telemetry packets**.

The architecture separates:

```text
Telemetry Acquisition
        ↓
Telemetry Parsing
        ↓
Telemetry Validation
        ↓
Central Store
        ↓
Visualization / Logging / Export
```

Live visualization modules use rolling subsets of the telemetry history to maintain responsive rendering while the larger history remains available for export.

---

# 🔐 Hardware Independence

One of the important design decisions of this project was to ensure that the Ground Control Software remains usable even when physical CanSat hardware is unavailable.

### Current Demonstration

```text
                 ┌───────────────┐
                 │ Simulation    │
                 │ Telemetry     │
                 └───────┬───────┘
                         │
                         ▼
                  Telemetry Store
                         │
              ┌──────────┼──────────┐
              ▼          ▼          ▼
           Graphs       GPS       Dashboard
```

### Future Hardware Integration

```text
CanSat Flight Computer
        │
        ▼
 Radio / Serial Link
        │
        ▼
 Web Serial Interface
        │
        ▼
 Telemetry Parser
        │
        ▼
 Central Telemetry Store
        │
        ▼
 Ground Control Dashboard
```

This allows the same visualization and mission-management architecture to be used when physical hardware becomes available.

---

# 🚀 Future Scope

The modular architecture allows the system to be extended in several directions.

### Hardware Integration

* Real CanSat flight computer integration
* Arduino/ESP32 telemetry
* LoRa communication
* XBee communication
* Dedicated radio telemetry links

### Mission Analysis

* Telemetry replay
* Mission timeline playback
* Historical mission comparison
* Advanced telemetry analytics
* Automated anomaly detection

### Multi-CanSat Support

* Multiple payload tracking
* Multiple telemetry streams
* Team identification
* Multi-payload GPS visualization

### Cloud Features

* Cloud telemetry storage
* Mission history
* Remote monitoring
* Multi-user access
* Online mission archives

### Advanced Intelligence

* Predictive fault detection
* Telemetry anomaly detection
* Descent prediction
* Battery health estimation
* Automated mission alerts

---

# 👨‍💻 Project Information

**Project:** CanSat Ground Control Software

**Domain:** Aerospace / CanSat / Ground Control Systems

**Application Type:** Web-Based Ground Control Station

**Operating Mode:** Simulation + Optional Web Serial

**Frontend:** React + TypeScript

**Deployment:** Vercel

**Version Control:** GitHub

**Repository:**
https://github.com/prajeev-adarsh/CanSat-Ground-Control-Software

**Live Application:**
https://can-sat-ground-control-software-umber.vercel.app/

---

# 📚 Documentation

Additional project documentation is included in this repository:

* `README.md` — Project overview and setup
* `USER_GUIDE.md` — Operator/user instructions
* `DEVELOPER_GUIDE.md` — Technical architecture and development information

---

# 🎓 Internship Project

This project was developed as part of the **India Space Lab CanSat and CubeSat Satellite Internship**.

The project demonstrates the application of modern web technologies to CanSat mission monitoring, telemetry visualization, mission control, and aerospace-oriented software engineering.

---

## ⭐ Project Highlights

```text
┌────────────────────────────────────────────────────┐
│             CanSat Ground Control Software         │
├────────────────────────────────────────────────────┤
│                                                    │
│  📡 Real-Time Telemetry      📈 Live Graphs        │
│  🗺️ GPS Tracking             🧭 3D Orientation     │
│  📹 Camera Monitoring        🚨 Error Detection    │
│  🎮 Mission Control          📋 Packet Logging     │
│  💾 Data Export              🔌 Web Serial         │
│  🧪 Simulation Mode          ☁️ Vercel Deployment  │
│                                                    │
└────────────────────────────────────────────────────┘
```

---

## 📄 Project Status

**Status: Completed**

The current version provides a complete browser-based CanSat Ground Control Software demonstration with simulation telemetry, real-time visualization, mission monitoring, logging, export functionality, optional serial communication, and public cloud deployment.

---

## 📜 License

This project was developed as an academic/internship project. The source code is provided primarily for educational, demonstration, and portfolio purposes.

---

## 🙏 Acknowledgements

Special thanks to **India Space Lab** for providing the CanSat and CubeSat internship opportunity, project modules, technical learning resources, and guidance that supported the development of this project.
