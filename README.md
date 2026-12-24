![Awesome IoT Platform & Device Management](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🌐 Awesome-IOT-Platform-Device-Management

## 🚀 Top IoT Platform & Device Management Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on IoT Device Provisioning & Twins, MQTT/CoAP/LwM2M Brokers, Over-the-Air (OTA) Firmware Updates, Edge Gateways & Industrial Telemetry*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **IoT Platform & Device Management**. These systems onboard, authenticate, monitor, and control connected sensors, gateways, industrial PLCs, and edge Linux/MCU fleets—handling bidirectional MQTT/CoAP/LwM2M messaging, digital twin state synchronization, fleet-wide Over-the-Air (OTA) firmware/container updates, real-time rule engines, and time-series telemetry dashboards.



**Examples** include Oracle Internet of Things (IoT) Cloud, AWS IoT Core, Azure IoT Hub, Particle, Samsara, Losant, ThingsBoard Cloud, BalenaCloud, ClearBlade, and PTC ThingWorx (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for full-stack IoT device & dashboard platforms (`ThingsBoard Community Edition`, `Mainflux / Magistrala`, `Kaa IoT`, `Eclipse Ditto`, `Eclipse Kapua`, `SiteWhere`), OTA firmware & edge fleet managers (`Mender`, `Eclipse hawkBit`, `OpenBalena`, `SWUpdate`), high-concurrency MQTT/LwM2M brokers (`EMQX`, `Mosquitto`, `NanoMQ`, `Eclipse Leshan`), and edge industrial frameworks (`EdgeX Foundry`, `Node-RED`, `Home Assistant`) — ideal for IoT architects, embedded engineers, IIoT builders, and DevOps teams.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The global **IoT Device Management** market is valued at approximately **$8.8B–$10.6B** in 2026 (~21% CAGR), while the broader **IoT Platform** market (including analytics and application enablement) reaches **$44B–$67B**. The sector is **moderately fragmented** at the ecosystem level—with hundreds of specialized vertical and open-source providers—yet **medium-concentrated** at the enterprise tier as hyperscalers (AWS, Microsoft Azure, Oracle) and industrial giants consolidate multi-vendor fleets.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Starting Price | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[AWS IoT Core & Device Management](https://amazon.com)** | Managed serverless MQTT/HTTPS/LoRaWAN cloud broker and device fleet service supporting X.509 mutual TLS auth, Device Shadows, Jobs OTA updates, and rule routing. | $0.08 / 1M connection mins & $1.00 / 1M messages (5 KB) | 12-month Free Tier: 2.25M connection mins/mo, 500K messages/mo, 225K shadow/registry ops/mo, 250K rules/actions/mo | ~$716.92B FY2025 revenue (~$797.5B TTM) |
| **[Microsoft Azure IoT Hub & IoT Central](https://microsoft.com)** | Cloud-hosted bidirectional IoT messaging hub and SaaS application platform offering Device Twins, Azure IoT Edge orchestration, and automated device provisioning (DPS). | $10/mo (Basic B1, 400K msgs/day) or $25/mo (Standard S1, 400K msgs/day) | Forever Free (F1): 1 hub/subscription, up to 500 devices, 8,000 messages/day (0.5 KB chunks) | ~$331.84B FY2026 revenue ($281.7B FY2025) |
| **[Oracle Internet of Things (IoT) Cloud](https://oracle.com)** | Enterprise IoT and digital twin cloud platform connecting industrial assets, fleets, and smart manufacturing equipment directly into Oracle ERP and Supply Chain apps. | ~$0.37 / ECPU-hour (2 ECPUs min dev / 4 ECPUs min prod) + storage | 30-day OCI Free Trial with $300 in cloud credits (no permanent Always Free tier for OCI IoT Platform) | ~$67.36B FY2026 revenue ($57.4B FY2025) |
| **[PTC ThingWorx](https://ptc.com)** | Industrial IoT (IIoT) and digital twin platform engineered for smart manufacturing, predictive maintenance, shop-floor connectivity, and AR-assisted operations. | ~$50,000–$150,000+/yr (Foundation base) + $50–$200/device/yr | 30-day non-production developer/evaluation trial (capped devices, throughput & seats; no permanent free tier) | ~$2.73B FY2026 revenue ($2.74B FY2025) |
| **[Samsara](https://samsara.com)** | Connected Operations Cloud combining industrial IoT gateways, GPS fleet telematics, AI dashcams, and real-time equipment diagnostics. | ~$27–$33 / vehicle / month (36-mo contract + $99–$148+ hardware) | 30-day hardware & software evaluation trial (all hardware must be returned or auto-invoiced; no permanent free tier) | ~$1.62B FY2026 revenue ($1.25B FY2025) |
| **[BalenaCloud](https://balena.io)** | Container-based IoT fleet management platform enabling developers to build, deploy, and atomically update Docker workloads across fleets of embedded Linux edge devices. | $159/mo (Prototype plan, includes 30 devices) | Forever Free: up to 10 devices, unlimited team members, community support | ~$101M total VC funding (Series C) |
| **[Particle](https://particle.io)** | Integrated edge-to-cloud IoT platform unifying cellular/Wi-Fi hardware modules, Device OS, cloud device management, and OTA firmware rollouts. | $299/mo per block (100 devices, 720K data ops/mo, 540 MB cellular) | Forever Free: up to 100 devices, 100K data ops/mo, 100 MB cellular data/mo | ~$20M ARR ($50M acquisition valuation) |
| **[Losant](https://losant.com)** | Enterprise low-code IoT application enablement platform featuring a visual workflow engine, edge compute agents, digital twins, and customizable end-user dashboards. | $250/mo (Launch plan, 100K payloads/mo) | Forever Free Developer Sandbox: up to 10 devices, 30-day data retention, payload caps | ~$25M–$31M total VC funding (acquired by SUSE) |
| **[ThingsBoard Cloud](https://thingsboard.io)** | Fully managed SaaS edition of the open-source ThingsBoard IoT platform providing multi-tenant device management, rule chains, alarms, and white-label telemetry dashboards. | $49/mo (Prototype plan: 50 devices, 10M data points/mo) | Forever Free: up to 5 devices, 5 dashboards, 1M data points/mo, 512 MB OTA storage | ~$9M est. annual revenue |
| **[ClearBlade](https://clearblade.com)** | Enterprise IoT and Intelligent Assets platform offering edge-to-cloud synchronization, digital twins, real-time streaming analytics, and industrial asset tracking. | $0.0045/MB (250 MB–250 GB/mo; 1 KB min message size) | Forever Free (IoT Core): 250 MB data/mo, unlimited device CRUD ops (1 KB min message size) | ~$6M–$7.2M est. annual revenue |



## 🛠️ Open-Source GitHub Projects

- **[Home Assistant (`home-assistant/core`)](https://github.com/home-assistant/core)** [![GitHub_Stars](https://img.shields.io/github/stars/home-assistant/core?style=social&color=white)](https://github.com/home-assistant/core/stargazers)  
  Python-based open-source home and edge automation platform supporting thousands of local IoT integrations, device state management, and automations.

- **[Node-RED (`node-red/node-red`)](https://github.com/node-red/node-red)** [![GitHub_Stars](https://img.shields.io/github/stars/node-red/node-red?style=social&color=white)](https://github.com/node-red/node-red/stargazers)  
  Low-code, flow-based programming tool for wiring together IoT hardware devices, MQTT/HTTP APIs, and edge gateways.

- **[ThingsBoard Community Edition (`thingsboard/thingsboard`)](https://github.com/thingsboard/thingsboard)** [![GitHub_Stars](https://img.shields.io/github/stars/thingsboard/thingsboard?style=social&color=white)](https://github.com/thingsboard/thingsboard/stargazers)  
  Apache-2.0 full-featured open-source IoT platform supporting MQTT, CoAP, HTTP, and LwM2M device connectivity, visual rule engines, RPC device control, and real-time dashboards.

- **[EMQX (`emqx/emqx`)](https://github.com/emqx/emqx)** [![GitHub_Stars](https://img.shields.io/github/stars/emqx/emqx?style=social&color=white)](https://github.com/emqx/emqx/stargazers)  
  Apache-2.0 massively scalable, distributed MQTT 5.0 / 3.1.1 broker written in Erlang/OTP capable of handling 100M+ concurrent IoT device connections with SQL-based rule routing.

- **[Eclipse Mosquitto (`eclipse-mosquitto/mosquitto`)](https://github.com/eclipse-mosquitto/mosquitto)** [![GitHub_Stars](https://img.shields.io/github/stars/eclipse-mosquitto/mosquitto?style=social&color=white)](https://github.com/eclipse-mosquitto/mosquitto/stargazers)  
  EPL-2.0 lightweight, ultra-fast open-source MQTT broker written in C ideal for embedded edge gateways, Raspberry Pi nodes, and low-footprint IoT messaging.

- **[NanoMQ (`nanomq/nanomq`)](https://github.com/nanomq/nanomq)** [![GitHub_Stars](https://img.shields.io/github/stars/nanomq/nanomq?style=social&color=white)](https://github.com/nanomq/nanomq/stargazers)  
  MIT-licensed ultra-lightweight, multi-threaded MQTT broker and messaging bus built on NNG for resource-constrained IoT edge computing platforms.

- **[Magistrala / Mainflux (`absmach/magistrala`)](https://github.com/absmach/magistrala)** [![GitHub_Stars](https://img.shields.io/github/stars/absmach/magistrala?style=social&color=white)](https://github.com/absmach/magistrala/stargazers)  
  Apache-2.0 cloud-native, microservice-based open-source IoT middleware written in Go supporting MQTT, HTTP, WebSocket, CoAP, fine-grained RBAC, and multi-tenant messaging.

- **[SWUpdate (`sbabic/swupdate`)](https://github.com/sbabic/swupdate)** [![GitHub_Stars](https://img.shields.io/github/stars/sbabic/swupdate?style=social&color=white)](https://github.com/sbabic/swupdate/stargazers)  
  GPL-2.0 reliable Linux update agent for embedded systems supporting local and OTA updates, A/B partitioning, and cryptographic image verification.

- **[EdgeX Foundry (`edgexfoundry/edgex-go`)](https://github.com/edgexfoundry/edgex-go)** [![GitHub_Stars](https://img.shields.io/github/stars/edgexfoundry/edgex-go?style=social&color=white)](https://github.com/edgexfoundry/edgex-go/stargazers)  
  Apache-2.0 vendor-neutral open-source edge computing framework for industrial IoT (IIoT) providing device services (Modbus, OPC-UA, MQTT) and edge-to-cloud orchestration.

- **[openBalena (`balena-io/open-balena`)](https://github.com/balena-io/open-balena)** [![GitHub_Stars](https://img.shields.io/github/stars/balena-io/open-balena?style=social&color=white)](https://github.com/balena-io/open-balena/stargazers)  
  AGPL-3.0 self-hosted open-source server infrastructure for managing fleets of balenaOS edge devices, pushing Docker container releases, and configuring fleet variables.

- **[Mender (`mendersoftware/mender`)](https://github.com/mendersoftware/mender)** [![GitHub_Stars](https://img.shields.io/github/stars/mendersoftware/mender?style=social&color=white)](https://github.com/mendersoftware/mender/stargazers)  
  Apache-2.0 robust Over-the-Air (OTA) software and firmware update manager for embedded Linux devices featuring atomic dual-rootfs A/B rollbacks, phased rollouts, and remote terminal access.

- **[Eclipse Ditto (`eclipse-ditto/ditto`)](https://github.com/eclipse-ditto/ditto)** [![GitHub_Stars](https://img.shields.io/github/stars/eclipse-ditto/ditto?style=social&color=white)](https://github.com/eclipse-ditto/ditto/stargazers)  
  EPL-2.0 open-source framework for building Digital Twins of IoT devices, offering state synchronization, access control, and protocol-agnostic APIs.

- **[Eclipse Leshan (`eclipse-leshan/leshan`)](https://github.com/eclipse-leshan/leshan)** [![GitHub_Stars](https://img.shields.io/github/stars/eclipse-leshan/leshan?style=social&color=white)](https://github.com/eclipse-leshan/leshan/stargazers)  
  EPL-2.0 Java-based OMA Lightweight M2M (LwM2M) client and server implementation for constrained cellular and LPWAN IoT devices.

- **[Eclipse hawkBit (`eclipse-hawkbit/hawkbit`)](https://github.com/eclipse-hawkbit/hawkbit)** [![GitHub_Stars](https://img.shields.io/github/stars/eclipse-hawkbit/hawkbit?style=social&color=white)](https://github.com/eclipse-hawkbit/hawkbit/stargazers)  
  EPL-2.0 domain-independent back-end framework for rolling out software updates to constrained edge controllers and IoT gateways over HTTP/DDI APIs.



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


## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-IOT-Platform-Device-Management&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-IOT-Platform-Device-Management&type=date&legend=top-left)

## 💖 Support

Thank you for exploring this curated list! If you find this repository helpful, please consider:
- ⭐ **Starring** the repository on GitHub
- 🍴 **Forking** and contributing new IoT platforms or open-source tools
- 📢 **Sharing** it with your team and the IoT/IIoT community
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

## Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-IOT-Platform-Device-Management&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-IOT-Platform-Device-Management_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-IOT-Platform-Device-Management_growth.svg">
  </picture>
</a>
