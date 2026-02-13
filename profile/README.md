# RYZO / RootMaker Development Resource Center

**English** | [中文](./README_CH.md)

> This repository serves as the core development resource index and hub for **RYZO RootMaker** and its **Yoke Module Series**.
> Rather than hosting the main source code directly, it guides you to all officially supported development libraries, firmware, and project examples to help you start creating quickly.

[![Website](https://img.shields.io/badge/Official_Website-ryzobee.com-2ea44f?style=for-the-badge)](https://www.ryzobee.com/)

## 🎯 Repository Purpose

The RYZO ecosystem consists of the main controller **RootMaker** and a rich collection of expansion modules called the **Yoke Series**. To facilitate developers working across different development frameworks, we manage officially supported libraries, drivers, example code, and firmware in separate repositories.

This repository serves as the **main entry point**, aiming to:
1.  **Centralized Index**: List all officially maintained software development resources.
2.  **Quick Navigation**: Help developers quickly find the corresponding libraries based on hardware modules and development platforms.
3.  **Ecosystem Overview**: Present the complete RYZO product software development ecosystem.

## 🛠️ Products and Modules Overview

### Core Controller
*   **RootMaker**: An ESP32-S3-based smart hardware development core, integrating Wi-Fi, BLE, USB-C, battery management, display, and touch. Designed to enable makers and 3D printing enthusiasts to achieve "plug-and-play" functionality, quickly transforming ideas into interactive projects.

#### RootMaker Hardware Specifications

| Item | Specification |
| :--- | :--- |
| SOC | ESP32-S3 (Xtensa Dual-core, 240MHz) |
| Memory | Flash: 8MB, PSRAM: 2MB |
| USB | USB Serial (CH343) |
| Wireless | Wi-Fi 2.4G / BLE5 |
| Power | USB-C 5V / External 5V power supply |
| Battery | Compatible with 4.2V lithium battery interface, supports charging (battery not included) |
| Display | 1.54" @ 240×240 IPS LCD |
| Touch | CTP G+F Capacitive Touch |
| Interface | USB-C / RS-Port ×4 / F-BUS ×2 / S-BUS ×1 |

### Yoke Expansion Module Series
High-performance functional modules designed specifically for 3D printing creations, easily paired with RootMaker to add dynamic effects and smart interactions to your models.

| Module Name | Key Features | Ideal Applications |
| :--- | :--- | :--- |
| **Yoke-RGBW** | RGBW full-color lighting (independent white channel) | Model lighting, ambient lighting, home lighting |
| **Yoke-Radar** | Simultaneously track up to 3 target coordinates | Human presence detection, interactive installations, security monitoring |
| **Yoke-LCD1D54** | 1.54-inch IPS touch display | User interface, status display, interactive control |
| **Yoke-AISPK** | Speaker, microphone, local voice recognition | Voice control, smart conversations, audio feedback |
| **Yoke-Thermal5K** | 80×62 pixel thermal imaging | 3D printing troubleshooting, electronics repair, thermal leak detection |
| **Yoke-Touchx4** | 4-channel capacitive touch sensing | Add touch interaction to printed parts |
| **Yoke-Motor** | Motor drive and control | Bring model components to motion |

## 📚 Official Resource Library Index

Below are the core resource libraries we maintain for different development platforms. Please click to access based on your needs.

### For Arduino Development Framework

| Library Name | Repository Link | Description |
| :--- | :--- | :--- |
| **Ryzobee_arduino_esp32** | [`Ryzobee/Ryzobee_arduino_esp32`](https://github.com/Ryzobee/Ryzobee_arduino_esp32) | Board support package that enables RootMaker in Arduino IDE. |
| **rootmaker_arduino** | [`Ryzobee/rootmaker_arduino`](https://github.com/Ryzobee/rootmaker_arduino) | Arduino core library for RootMaker. |

### Tools and Resources

| Resource Name | Link | Description |
| :--- | :--- | :--- |
| **Official Website** | [ryzobee.com](https://www.ryzobee.com/) | Get the latest product updates, purchase information, and complete introductions. |
| **GitHub** | [Ryzobee](https://github.com/Ryzobee) | All official open-source projects. |

## 🤝 Contributing and Feedback

We welcome and appreciate contributions of all kinds!

*   **Report Issues**: If you encounter bugs or have feature suggestions while using any library, please submit them on the corresponding repository's [Issues](https://docs.github.com/en/issues) page.
*   **Submit Code**: Pull Requests to fix issues or add new features are welcome. Please read each repository's contribution guidelines first.
*   **Share Your Work**: Created a cool project with RYZO products? Don't forget to share it with the community!

## 📄 License

Unless otherwise stated, this index repository and the referenced official resource libraries typically use the **MIT License**. Please refer to the `LICENSE` file in each sub-repository for specifics.

---

**Making Creation Simpler** – RYZO Team

