# Irrigation Controller – Firmware Updates

## About the Project

The Irrigation Controller is a custom-designed, ESP32-based smart irrigation system with a dedicated Android companion application.

The project combines custom hardware, embedded firmware, and mobile software into a flexible and configurable solution for automated garden irrigation and water management.

The controller operates independently and supports local control through its integrated touchscreen, as well as wireless communication via Wi-Fi and Bluetooth.

## Main Features

- ESP32-based controller with custom-designed PCB
- Integrated TFT touchscreen
- Up to eight independently controlled irrigation zones
- Configurable automatic irrigation schedules
- Manual irrigation control
- Water tank level monitoring and automatic refilling
- Water pump control
- Rain sensor support
- Water flow monitoring
- Real-time clock (RTC)
- Supply voltage and temperature monitoring
- Persistent configuration storage
- Wi-Fi and Bluetooth connectivity
- Dedicated Android companion application
- System diagnostics and real-time status monitoring
- Over-the-air (OTA) firmware updates

## Android Application

The dedicated Android application provides a convenient interface for configuring, controlling, and monitoring the irrigation controller.

The application supports:

- Real-time controller status
- Irrigation schedule configuration
- Manual control
- Hardware configuration
- Wi-Fi and Bluetooth communication
- System information and diagnostics

The application is also prepared for extended logging, graphical data visualization, and future monitoring features.

## About This Repository

This repository serves as the official firmware distribution and OTA update channel for the Irrigation Controller.

It provides:

- Firmware binaries
- Update manifests
- Firmware version information
- Hardware compatibility information
- Release notes and changelogs

The controller retrieves firmware updates directly from GitHub Releases.

The complete hardware design, firmware source code, and Android application source code are not distributed through this repository.

## OTA Firmware Updates

Firmware updates can be initiated directly from the controller's integrated touchscreen.

Navigate to:

**System → OTA**

The OTA update mechanism includes:

- Firmware version checking
- Hardware compatibility verification
- HTTPS communication
- SHA-256 firmware integrity verification
- Dedicated maintenance mode
- User confirmation before downloading and installing updates
- Irrigation output blocking during the update process
- Startup health checks
- Firmware rollback support

The initial installation of OTA-compatible firmware requires flashing the controller via USB. Subsequent firmware updates can be performed wirelessly.

## Release Files

Each firmware release contains the following files:

| File | Description |
|---|---|
| `firmware.bin` | Compiled ESP32 firmware |
| `manifest.json` | Firmware version, compatibility and update metadata |

These files are intended for the controller's OTA update mechanism.

## Hardware Compatibility

Always check the hardware compatibility information provided in the corresponding release notes before installing a firmware update.

Firmware intended for a different hardware revision must not be installed.

## Project Status

This project is under active development.

New firmware releases may introduce additional functionality, hardware support, performance improvements, and bug fixes.

The OTA update mechanism is currently undergoing on-device validation.

## Firmware Releases

[View available firmware releases](https://github.com/bobobo007/IrrigationController-Updates/releases)

## Development

Designed and developed as an independent electronics and software engineering project, combining:

- Hardware engineering
- PCB design
- Embedded systems development
- Android application development
- Wireless communication
- Automation and control systems

---

**Custom hardware. Custom firmware. Smart irrigation.**

Designed and developed with a passion for electronics, engineering, and automation.
