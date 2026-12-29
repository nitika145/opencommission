# OpenCommission

**Open-source Enterprise IoT Device Commissioning & Validation Platform**

OpenCommission is an open-source platform designed to simplify and standardise the commissioning of industrial IoT devices, sensors, gateways and connected equipment.

It helps engineers and system integrators verify device connectivity, validate telemetry, identify communication failures and generate commissioning results before handing over systems to customers.

## The Industrial Problem

Industrial IoT commissioning often involves manually checking:

- Whether devices are connected to the network.
- Whether communication protocols are working.
- Whether devices are sending telemetry.
- Whether incoming data has the correct format and values.
- Whether communication remains stable over time.
- Whether every device is ready for customer handover.

These checks can be time-consuming and difficult to track across multiple devices and sites.

**OpenCommission aims to make this process automated, repeatable and evidence-based.**

## Core Features

### Device Registration
- Register devices and gateways.
- Maintain device IDs, site information and protocol configurations.
- Define expected telemetry topics and data formats.

### Connectivity Validation
- Verify MQTT broker connectivity.
- Validate MQTT topic subscriptions.
- Check whether telemetry is being received from configured endpoints.
- Identify communication failures and unavailable devices.

### Telemetry Validation
- Verify incoming message structure.
- Validate required fields and data types.
- Check timestamps and data freshness.
- Identify malformed, duplicate or missing data.

### Commissioning Test Results
- Device-wise PASS / FAIL / NOT TESTED status.
- Test timestamps and failure reasons.
- Connectivity and telemetry evidence.
- Commissioning readiness overview.

### Enterprise Roadmap
- Multi-site device commissioning.
- Automated commissioning reports.
- Stability and communication-gap testing.
- Extensible protocol adapters.
- Edge-based testing for devices inside private industrial networks.

## Architecture

```text
Industrial Devices / Sensors / PLCs
              |
              v
       Protocol Layer
       MQTT / HTTP
              |
              v
       Node-RED Edge Connector
              |
              v
     Commissioning Test Engine
              |
              v
       Validation & Evidence
              |
              v
      Enterprise Dashboard
```

The architecture is designed to support real industrial devices through protocol adapters and an edge connector.

## Technology Stack

- **Frontend:** HTML, CSS, JavaScript
- **IoT Integration:** MQTT, Node-RED
- **Messaging:** HiveMQ MQTT Broker (development)
- **Backend:** REST APIs / Python (planned)
- **Database:** PostgreSQL (planned)
- **Hosting:** GitHub Pages and free-tier cloud services

## Real Device Testing

OpenCommission is being developed for real-world device commissioning.

The initial online prototype uses MQTT connectivity and telemetry endpoints for development and validation. Later, physical devices and gateways can be connected through the appropriate MQTT broker or an edge connector deployed inside the industrial network.

Test results will distinguish between:

- **REAL TEST:** Actual endpoint connectivity or telemetry has been verified.
- **SIMULATED TEST:** Generated data is being used for development.
- **NOT TESTED:** No verification has been performed.

A successful connection to a public MQTT broker does not, by itself, prove that a physical device is connected or commissioned.

## Development Roadmap

| Phase | Planned capability |
|---|---|
| Phase 1 | Device registration and MQTT connectivity testing |
| Phase 2 | Live telemetry reception and data validation |
| Phase 3 | Automated commissioning PASS / FAIL results |
| Phase 4 | Stability testing and evidence collection |
| Phase 5 | Node-RED edge connector for real industrial networks |
| Phase 6 | Modbus TCP and OPC-UA protocol adapters |
| Phase 7 | Multi-site enterprise commissioning and reporting |

## Open-Source Vision

OpenCommission aims to become a vendor-independent commissioning toolkit that industrial engineers, automation teams and system integrators can extend for different devices, protocols and industrial environments.

The long-term goal is to reduce manual commissioning effort, identify integration issues earlier and make device handover more reliable.

## Project Status

**Currently under active prototype development.**

The initial focus is MQTT-based connectivity verification, telemetry validation and device commissioning readiness.

## Repository

GitHub: https://github.com/nitika145/opencommission

---

*OpenCommission — Connect. Validate. Commission.*
