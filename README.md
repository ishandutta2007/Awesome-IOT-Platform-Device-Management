# Awesome-IOT-Platform-Device-Management

# Awesome-IOT-Platform-Device-Management

# Top IoT Platform & Device Management Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on IoT Device Provisioning & Twins, MQTT/CoAP/LwM2M Brokers, Over-the-Air (OTA) Firmware Updates, Edge Gateways & Industrial Telemetry*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **IoT Platform & Device Management**. These systems onboard, authenticate, monitor, and control connected sensors, gateways, industrial PLCs, and edge Linux/MCU fleets—handling bidirectional MQTT/CoAP/LwM2M messaging, digital twin state synchronization, fleet-wide Over-the-Air (OTA) firmware/container updates, real-time rule engines, and time-series telemetry dashboards.

**Examples** include Oracle Internet of Things (IoT) Cloud, AWS IoT Core, Azure IoT Hub, Particle, Samsara, Losant, ThingsBoard Cloud, BalenaCloud, ClearBlade, and PTC ThingWorx (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for full-stack IoT device & dashboard platforms (`ThingsBoard Community Edition`, `Mainflux / Magistrala`, `Kaa IoT`, `Eclipse Ditto`, `Eclipse Kapua`, `SiteWhere`), OTA firmware & edge fleet managers (`Mender`, `Eclipse hawkBit`, `OpenBalena`, `SWUpdate`), high-concurrency MQTT/LwM2M brokers (`EMQX`, `Mosquitto`, `NanoMQ`, `Eclipse Leshan`), and edge industrial frameworks (`EdgeX Foundry`, `Node-RED`, `Home Assistant`) — ideal for IoT architects, embedded engineers, IIoT builders, and DevOps teams.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Oracle Internet of Things (IoT) Cloud](https://oracle.com)**  
  Enterprise IoT and digital twin cloud platform connecting industrial assets, fleets, and smart manufacturing equipment directly into Oracle ERP and Supply Chain apps.

- **[AWS IoT Core & Device Management](https://amazon.com)**  
  Managed serverless MQTT/HTTPS/LoRaWAN cloud broker and device fleet service supporting X.509 mutual TLS auth, Device Shadows, Jobs OTA updates, and rule routing.

- **[Microsoft Azure IoT Hub & IoT Central](https://microsoft.com)**  
  Cloud-hosted bidirectional IoT messaging hub and SaaS application platform offering Device Twins, Azure IoT Edge orchestration, and automated device provisioning (DPS).

- **[Particle](https://particle.io)**  
  Integrated edge-to-cloud IoT platform unifying cellular/Wi-Fi hardware modules, Device OS, cloud device management, and OTA firmware rollouts.

- **[Samsara](https://samsara.com)**  
  Connected Operations Cloud combining industrial IoT gateways, GPS fleet telematics, AI dashcams, and real-time equipment diagnostics.

- **[Losant](https://losant.com)**  
  Enterprise low-code IoT application enablement platform featuring a visual workflow engine, edge compute agents, digital twins, and customizable end-user dashboards.

- **[ThingsBoard Cloud](https://thingsboard.io)**  
  Fully managed SaaS edition of the open-source ThingsBoard IoT platform providing multi-tenant device management, rule chains, alarms, and white-label telemetry dashboards.

- **[BalenaCloud](https://balena.io)**  
  Container-based IoT fleet management platform enabling developers to build, deploy, and atomically update Docker workloads across fleets of embedded Linux edge devices.

- **[ClearBlade](https://clearblade.com)**  
  Enterprise IoT and Intelligent Assets platform offering edge-to-cloud synchronization, digital twins, real-time streaming analytics, and industrial asset tracking.

- **[PTC ThingWorx](https://ptc.com)**  
  Industrial IoT (IIoT) and digital twin platform engineered for smart manufacturing, predictive maintenance, shop-floor connectivity, and AR-assisted operations.

## Open-Source GitHub Projects

- **[ThingsBoard Community Edition (`thingsboard/thingsboard`)](https://github.com)**  
  Apache-2.0 full-featured open-source IoT platform supporting MQTT, CoAP, HTTP, and LwM2M device connectivity, visual rule engines, RPC device control, and real-time dashboards.

- **[Magistrala / Mainflux (`absmach/magistrala`)](https://github.com)**  
  Apache-2.0 cloud-native, microservice-based open-source IoT middleware written in Go supporting MQTT, HTTP, WebSocket, CoAP, fine-grained RBAC, and multi-tenant messaging.

- **[Mender (`mendersoftware/mender`)](https://github.com)**  
  Apache-2.0 robust Over-the-Air (OTA) software and firmware update manager for embedded Linux devices featuring atomic dual-rootfs A/B rollbacks, phased rollouts, and remote terminal access.

- **[Eclipse hawkBit (`eclipse-hawkbit/hawkbit`)](https://github.com)**  
  EPL-2.0 domain-independent back-end framework for rolling out software updates to constrained edge controllers and IoT gateways over HTTP/DDI APIs.

- **[openBalena (`balena-io/open-balena`)](https://github.com)**  
  AGPL-3.0 self-hosted open-source server infrastructure for managing fleets of balenaOS edge devices, pushing Docker container releases, and configuring fleet variables.

- **[EMQX (`emqx/emqx`)](https://github.com)**  
  Apache-2.0 massively scalable, distributed MQTT 5.0 / 3.1.1 broker written in Erlang/OTP capable of handling 100M+ concurrent IoT device connections with SQL-based rule routing.

- **[Eclipse Mosquitto (`eclipse-mosquitto/mosquitto`)](https://github.com)**  
  EPL-2.0 lightweight, ultra-fast open-source MQTT broker written in C ideal for embedded edge gateways, Raspberry Pi nodes, and low-footprint IoT messaging.

- **[NanoMQ (`nanomq/nanomq`)](https://github.com)**  
  MIT-licensed ultra-lightweight, multi-threaded MQTT broker and messaging bus built on NNG for resource-constrained IoT edge computing platforms.

- **[Eclipse Ditto (`eclipse-ditto/ditto`)](https://github.com)**  
  EPL-2.0 open-source Digital Twin framework for IoT synchronizing physical device state, metadata, access policies, and search queries via HTTP, WebSocket, MQTT, and Kafka.

- **[EdgeX Foundry (`edgexfoundry/edgex-go`)](https://github.com)**  
  Linux Foundation Apache-2.0 vendor-neutral open-source edge middleware unifying industrial southbound protocols (Modbus, OPC-UA, BACnet, BLE, MQTT) with northbound cloud APIs.

- **[Eclipse Leshan (`eclipse-leshan/leshan`)](https://github.com)**  
  EPL-2.0 open-source Java implementation of the OMA Lightweight M2M (LwM2M) client and server protocols engineered for constrained cellular NB-IoT / LTE-M device management.

- **[Eclipse Kapua (`eclipse-kapua/kapua`)](https://github.com)**  
  EPL-2.0 modular open-source IoT cloud platform providing device registry, broker connectivity, remote device configuration, and OSGi edge gateway management (Eclipse Kura).

- **[SWUpdate (`sbabic/swupdate`)](https://github.com)**  
  GPL-2.0 reliable Linux update agent built for embedded Yocto/Buildroot systems supporting atomic dual-copy updates, cryptographic image signing, and hawkBit/Suricatta cloud sync.

- **[Node-RED (`node-red/node-red`)](https://github.com)**  
  Apache-2.0 OpenJS low-code flow programming runtime widely deployed on IoT edge gateways to wire hardware GPIO, Modbus/MQTT sensors, and cloud APIs visually.

- **[ChirpStack (`chirpstack/chirpstack`)](https://github.com)**  
  MIT-licensed open-source LoRaWAN Network Server stack written in Rust providing a web device-management console, gateway management, and MQTT/gRPC/InfluxDB integrations.

- **[Home Assistant (`home-assistant/core`)](https://github.com)**  
  Apache-2.0 privacy-first, local-first smart building and IoT automation platform supporting 3,000+ Matter, Thread, Zigbee, Z-Wave, MQTT, and ESPHome device integrations.

- **[ESPHome (`esphome/esphome`)](https://github.com)**  
  MIT-licensed declarative YAML firmware builder and fleet dashboard managing thousands of ESP32/ESP8266 and RP2040 microcontrollers with native OTA updates.

### Additional Strong Open-Source Options

- **[Kaa IoT (`kaaproject/kaa`)](https://github.com)** for an Apache-2.0 microservice-based IoT platform supporting device telemetry, configuration management, and custom cloud integrations.
- **[SiteWhere (`sitewhere/sitewhere`)](https://github.com)** for an open-source multi-tenant IoT application enablement platform built on Kubernetes, Kafka, and microservices.
- **[InfluxDB (`influxdata/influxdb`)](https://github.com)** and **[TimescaleDB (`timescale/timescaledb`)](https://github.com)** for high-ingest time-series databases engineered for storing and downsampling IoT sensor telemetry.
- **[FUXA (`frangoteam/FUXA`)](https://github.com)** for an MIT-licensed web-based industrial SCADA/HMI visualization dashboard supporting Modbus, OPC-UA, S7, and MQTT.
- **[OpenZiti (`openziti/ziti`)](https://github.com)** for embedding zero-trust mTLS overlay networking directly into IoT gateways and edge devices without exposing public ports.
