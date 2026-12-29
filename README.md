# OpenCommission
### Universal Industrial IoT Device Commissioning & Diagnostics Platform

**Discover. Connect. Validate. Diagnose. Commission.**

OpenCommission is an open-source platform designed to simplify the commissioning, connectivity testing, telemetry validation and operational readiness verification of Industrial IoT devices across different manufacturers, hardware platforms and communication protocols.

Its goal is to help commissioning engineers verify that devices are correctly configured, communicating reliably and delivering valid data before they are handed over to operations teams.

---

## The Problem

Industrial IoT deployments involve devices from multiple vendors, communication protocols, gateways and network environments.

During installation and commissioning, engineers often need to manually:

- Discover and register devices.
- Configure communication parameters.
- Verify network and protocol connectivity.
- Confirm that telemetry is reaching the platform.
- Validate sensor readings, tags and timestamps.
- Identify missing, duplicate or stale data.
- Investigate devices that fail to communicate.
- Prepare commissioning and handover reports.

These activities can be time-consuming, inconsistent and difficult to document.

**OpenCommission aims to bring these commissioning activities into one intelligent, unified application.**

---

## Our Vision

Build a universal commissioning workspace where an engineer can register devices, select their communication protocol, execute automated tests, identify failures and generate evidence-based commissioning reports.

The platform is designed around a common commissioning engine with protocol-specific adapters.

This makes it extensible across different IoT hardware and industrial environments.

---

## Supported Device Ecosystem

The architecture is intended to support:

| Device category | Examples |
|---|---|
| Microcontrollers | Arduino, ESP32, ESP8266 |
| Edge computers | Raspberry Pi, industrial Linux gateways |
| Industrial controllers | PLCs, RTUs |
| Field instruments | Pressure, temperature, flow and level sensors |
| IoT gateways | Industrial protocol gateways |
| Wireless devices | LoRaWAN and other gateway-connected devices |
| Building automation | HVAC, energy meters and environmental sensors |

Device compatibility depends on the available communication interface, firmware and protocol adapter.

---

## Communication Protocol Roadmap

| Protocol | Purpose | Planned integration |
|---|---|---|
| MQTT | Lightweight IoT messaging | First adapter |
| HTTP / REST | Device APIs and telemetry endpoints | Planned |
| Modbus TCP | Industrial controller communication | Planned edge adapter |
| Modbus RTU | Serial industrial communication | Planned edge adapter |
| OPC-UA | Industrial interoperability | Planned edge adapter |
| CoAP | Constrained IoT devices | Planned |
| WebSocket | Real-time data connections | Planned |
| Serial | USB-connected controllers and gateways | Browser / edge integration |
| LoRaWAN | Gateway and network-server integration | Planned |

Protocol support will be marked available only after implementation and testing.

---

## Core Platform Capabilities

### 1. Universal Device Registry
- Register devices, sites, zones and assets.
- Store communication parameters.
- Maintain device identity and configuration.
- Import and export device configurations.

### 2. Device Discovery
- Identify available communication interfaces.
- Discover devices through supported protocol adapters.
- Register discovered devices.
- Associate devices with sites and assets.

### 3. Connectivity Testing
- Verify communication endpoint availability.
- Test protocol connections.
- Validate authentication where supported.
- Record connection failures and evidence.

### 4. Live Device Monitoring
- Monitor device communication status.
- Track last-seen timestamps.
- Observe telemetry messages.
- Detect communication interruptions.
- Identify heartbeat failures.

### 5. Telemetry Quality Validation
- Validate payload structure and data types.
- Verify device identity and tag mappings.
- Check engineering units and configured ranges.
- Detect duplicate messages.
- Identify missing and stale telemetry.
- Validate timestamps and data quality.

### 6. Intelligent Diagnostics
- Identify failed commissioning checks.
- Explain observed communication and telemetry problems.
- Suggest corrective actions.
- Maintain diagnostic evidence.
- Distinguish confirmed failures from possible causes.

### 7. Commissioning Workflow
- Execute device-level commissioning tests.
- Track PASS, FAIL and NOT TESTED results.
- Maintain test timestamps and evidence.
- Support real-device and simulation testing separately.

### 8. Commissioning Reports
- Generate device-level test reports.
- Export CSV and JSON evidence.
- Summarise site commissioning progress.
- Support operational handover documentation.

---

## Intelligent Commissioning Workflow

1. Register or discover a device.
2. Select its communication protocol.
3. Configure the endpoint and device parameters.
4. Execute connectivity checks.
5. Verify actual telemetry flow.
6. Validate telemetry quality and freshness.
7. Generate diagnostic findings.
8. Produce a commissioning report.

A device must not receive a PASS result simply because its communication endpoint is reachable. The required communication and telemetry checks must also succeed.

---

## Architecture

```text
        INDUSTRIAL IoT DEVICES
                   |
    +--------------+--------------+
    |              |              |
  Sensors         PLCs         Gateways
    |              |              |
    +--------------+--------------+
                   |
          PROTOCOL ADAPTERS
                   |
    +--------------+--------------+
    |       |       |      |      |
   MQTT   HTTP   Modbus  OPC-UA  Serial
    |       |       |      |      |
    +--------------+--------------+
                   |
       COMMISSIONING ENGINE
                   |
    +--------------+--------------+
    |              |              |
 Connectivity  Telemetry       Diagnostics
    Testing     Validation
    |              |              |
    +--------------+--------------+
                   |
       OPENCOMMISSION DASHBOARD
                   |
       REPORTS AND DEVICE READINESS
```

Industrial protocols requiring access to private networks will use an authorised edge connector deployed within the site network. The cloud dashboard will communicate with that connector through a secured integration.

---

## Real Device Testing vs Simulation

OpenCommission distinguishes between two testing modes.

**REAL MODE**
- Uses actual device communication.
- Listens to authorised device endpoints.
- Validates real telemetry.
- Records observed connection and data evidence.
- Does not inject simulated messages into production topics.

**SIMULATED MODE**
- Uses virtual devices and generated telemetry.
- Tests application workflows and validation logic.
- Is clearly labelled as simulated.
- Never represents physical-device commissioning success.

A public MQTT broker is suitable for demonstrations, not production commissioning.

---

## Technology Stack

The architecture is designed to integrate:

- **Frontend:** HTML, CSS and JavaScript
- **Messaging:** MQTT
- **Integration:** REST APIs and WebSocket
- **Edge connectivity:** Node-RED and Python
- **Industrial protocols:** Modbus and OPC-UA adapters
- **Data storage:** PostgreSQL / time-series database (planned)
- **Visualisation:** Grafana integration (planned)
- **Deployment:** Static web hosting and containerised edge services (planned)

Individual components will be introduced as their corresponding capabilities are implemented.

---

## Current Development Status

| Capability | Status |
|---|---|
| Web dashboard | Prototype |
| CSV device configuration import | Implemented |
| Device registry | Prototype |
| MQTT connectivity | Prototype |
| Simulated MQTT commissioning | Demonstrated |
| Basic telemetry validation | Prototype |
| Real MQTT device monitoring | In development |
| USB hardware discovery | Planned |
| Universal protocol adapter framework | Planned |
| Modbus integration | Planned |
| OPC-UA integration | Planned |
| Intelligent diagnostics | In development |
| Persistent central audit history | Planned |
| Evidence-based handover reports | In development |

---

## Project Roadmap

**Phase 1 — Commissioning Foundation**
- Universal device registry.
- MQTT adapter.
- Real and simulated test separation.
- Basic telemetry validation.

**Phase 2 — Hardware and Protocol Integration**
- USB serial hardware integration.
- ESP32 and Arduino demonstrations.
- Modbus TCP / RTU edge connector.
- OPC-UA integration.
- HTTP and REST device integration.

**Phase 3 — Intelligent Diagnostics**
- Configurable telemetry rules.
- Heartbeat and freshness analysis.
- Duplicate and missing data detection.
- Automated failure explanations.
- Corrective-action recommendations.

**Phase 4 — Enterprise Capabilities**
- Multi-site device management.
- Centralised audit history.
- User roles and access control.
- Secure edge-to-cloud communication.
- Evidence-backed commissioning certificates.
- Grafana and operational monitoring integration.

---

## Design Principles

- Vendor-independent architecture.
- Protocol-driven extensibility.
- Real evidence over assumed connectivity.
- Clear separation between simulation and physical hardware.
- Secure industrial network integration.
- Explainable commissioning results.
- Open-source and modular development.

---

## Who Is This For?

- Industrial IoT engineers.
- Commissioning and field engineers.
- System integrators.
- Automation engineers.
- Building management system teams.
- Smart water and utility operators.
- Industrial digital transformation teams.

---

## Project

**Repository:** https://github.com/nitika145/opencommission

**Live Demo:** https://nitika145.github.io/opencommission/

OpenCommission is an evolving open-source project. It is currently a prototype and is not yet a certified or production-ready industrial commissioning solution.

### The goal

**Make industrial IoT commissioning faster, more consistent, measurable and easier to troubleshoot — regardless of device manufacturer or communication protocol.**
