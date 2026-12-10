---
title: "Aceleron Hardware Services — Battery Gateway"
excerpt: "Edge IoT gateway running on Raspberry Pi to collect, decode, and forward battery telemetry data from CAN bus, Serial, and MQTT sources to AWS."
header:
  teaser: /assets/images/projects/aceleron-hardware-services.png
tags:
  - Python
  - IoT
  - MQTT
  - CANBUS
  - Raspberry Pi
  - AWS
  - Edge Computing
  - Embedded Systems
order: 2
---

## Overview

The Battery Gateway is an edge IoT solution deployed on Raspberry Pi devices that integrates multiple hardware data sources — CAN bus, Serial (RS232/RS485), and MQTT — to collect telemetry from Aceleron's battery systems and forward it to AWS. It is the embedded counterpart to the Aceleron Cloud Services backend, forming the device-to-cloud data pipeline.

## Architecture

The gateway follows a **microservices-inspired connector architecture**: each protocol is implemented as a standalone service that reads its own configuration from a central `data-collection.yaml` file, decodes incoming data against a protocol sheet, and publishes decoded messages to a local MQTT broker.

```
[CAN Bus devices]  ──┐
[Serial devices]   ──┼──► [MQTT Broker] ──► [HTTP Logger] ──► [AWS Cloud]
[MQTT clients]     ──┘
```

### Connectors

| Connector | Protocol | Description |
|---|---|---|
| **CAN** | CAN bus | Supports standard and extended identifiers |
| **Serial** | RS232 / RS485 | Serial device integration |
| **MQTT** | MQTT | Subscribes to external MQTT clients and republishes |
| **Logger** | HTTP | Aggregates buffered data and forwards to AWS |

Each connector provides:
- One or more supported protocol formats
- Message formatting functions per protocol sheet
- A buffer/queue for decoded data, providing resilience against connectivity loss
- Send/receive and decode capabilities

### Resilience

The gateway implements a **store-and-forward mechanism** to handle intermittent internet connectivity — data is buffered locally and flushed to AWS when the connection is restored, ensuring no telemetry is lost during network outages.

## Tech Stack

- **Language:** Python, Bash
- **Protocols:** MQTT, CAN bus, RS232/RS485, HTTP
- **Hardware:** Raspberry Pi
- **Cloud target:** AWS IoT / Cloud Services
- **Remote access:** SSH tunnels, AnyDesk
- **Configuration:** YAML-based (`data-collection.yaml`)
- **Type checking:** mypy
- **Release management:** Commitizen, conventional commits

## System Logging

Two categories of logs are maintained on the device:

- **Cron job logs** (`.out` files) — capture date and cron execution status
- **Service logs** (`.log` files) — capture Python runtime output per connector

All logs are written to `/home/pi/Desktop/iot-gateway-logs` and reset on reboot.

## Role & Contributions

I designed and implemented the connector architecture, configuration system, and store-and-forward buffering logic. I also established the remote access and logging infrastructure, enabling the team to diagnose issues on deployed field devices without requiring physical access.
