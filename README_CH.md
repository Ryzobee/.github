# RYZO / RootMaker 开发资源中心

**中文** | [English](./README.md)

> 本仓库是 **RYZO RootMaker** 及其 **Yoke 模块系列** 的核心开发资源索引与汇总中心。
> 这里不直接存放主要的源代码，而是为您指引所有官方支持的开发库、固件及项目示例，助您快速开始创造。

[![Website](https://img.shields.io/badge/Official_Website-ryzobee.com-2ea44f?style=for-the-badge)](https://www.ryzobee.com/)

## 🎯 仓库目的

RYZO 生态系统包含主控制器 **RootMaker** 和丰富的扩展功能模块 **Yoke Series**。为了便于开发者在不同开发框架下使用，我们将官方支持的库、驱动、示例代码及固件按项目分库管理。

本仓库作为**总入口**，旨在：
1.  **集中索引**：列出所有官方维护的软件开发资源。
2.  **快速指引**：让开发者根据硬件模块和开发平台，迅速找到对应的库。
3.  **生态展示**：呈现完整的 RYZO 产品软件开发生态图景。

## 🛠️ 产品与模块概览

### 核心控制器
*   **RootMaker**：基于 ESP32-S3 的智能硬件开发核心，集成 Wi-Fi、BLE、USB-C、电池管理、显示屏与触摸，设计初衷是让创客、3D打印爱好者实现"即插即用"，快速将创意转化为可交互的项目。

#### RootMaker 硬件规格

| 项目 | 规格 |
| :--- | :--- |
| SOC | ESP32-S3 (Xtensa Dual-core, 240MHz) |
| Memory | Flash: 8MB, PSRAM: 2MB |
| USB | USB Serial (CH343) |
| Wireless | Wi-Fi 2.4G / BLE5 |
| Power | USB-C 5V / 外部5V供电 |
| Battery | 兼容4.2V锂电池接口，支持充电（电池不含） |
| Display | 1.54" @ 240×240 IPS LCD |
| Touch | CTP G+F 电容触摸 |
| Interface | USB-C / RS-Port ×4 / F-BUS ×2 / S-BUS ×1 |

### Yoke 扩展模块系列
专为 3D 打印创作设计的高性能功能模块，可轻松与 RootMaker 搭配，为模型增添动态效果与智能交互。

| 模块名称 | 关键功能 | 理想应用场景 |
| :--- | :--- | :--- |
| **Yoke-RGBW** | RGBW 全彩照明（独立白光通道） | 模型灯光、氛围照明、家居灯光 |
| **Yoke-Radar** | 同时追踪最多 3 个目标坐标 | 人体感应、互动装置、安全监测 |
| **Yoke-LCD1D54** | 1.54英寸 IPS 触摸显示屏 | 用户界面、状态显示、交互控制 |
| **Yoke-AISPK** | 扬声器、麦克风、本地语音识别 | 语音控制、智能对话、音频反馈 |
| **Yoke-Thermal5K** | 80×62 像素热成像 | 3D打印故障排查、电子维修、热泄漏检测 |
| **Yoke-Touchx4** | 4通道电容触摸感应 | 为打印件添加触摸交互 |
| **Yoke-Motor** | 电机驱动与控制 | 让模型部件运动起来 |

## 📚 官方资源库索引

以下是我们为不同开发平台维护的核心资源库，请根据您的需求点击进入。

### 对于 Arduino 开发框架

| 库名称 | 仓库链接 | 描述 |
| :--- | :--- | :--- |
| **Ryzobee_arduino_esp32** | [`Ryzobee/Ryzobee_arduino_esp32`](https://github.com/Ryzobee/Ryzobee_arduino_esp32) | 使 RootMaker 在 Arduino IDE 中可用的开发板支持包。 |
| **rootmaker_arduino** | [`Ryzobee/rootmaker_arduino`](https://github.com/Ryzobee/rootmaker_arduino) | RootMaker 的 Arduino 核心库。 |

### 工具与资源

| 资源名称 | 链接 | 描述 |
| :--- | :--- | :--- |
| **产品官网** | [ryzobee.com](https://www.ryzobee.com/) | 获取最新产品动态、购买信息和完整介绍。 |
| **GitHub** | [Ryzobee](https://github.com/Ryzobee) | 所有官方开源项目。 |

## 🤝 贡献与反馈

我们欢迎并感谢各种形式的贡献！

*   **报告问题**：如果您在使用任何库时遇到 Bug 或有功能建议，请在对应仓库的 [Issues](https://docs.github.com/en/issues) 页面提出。
*   **提交代码**：欢迎提交 Pull Request 来修复问题或增加新功能。请先阅读各仓库的贡献指南。
*   **分享作品**：用 RYZO 产品做出了酷炫的项目？别忘了在社区分享！

## 📄 许可证

除非另有说明，本索引仓库及引用的各官方资源库通常采用 **MIT License**。具体请查阅每个子仓库的 `LICENSE` 文件。

---

**让创造更简单** – RYZO Team
