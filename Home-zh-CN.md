# OpenZilo 使用与开发文档

了解如何使用 OpenZilo 戒指，以及如何通过 Python SDK 开发应用。

[English](https://github.com/ziloai/OpenZilo/wiki) | [简体中文](https://github.com/ziloai/OpenZilo/wiki/Home-zh-CN)

## 快速开始

先阅读[安装与快速开始](https://github.com/ziloai/OpenZilo/blob/main/README.zh-CN.md#快速开始)，再运行[示例代码](https://github.com/ziloai/OpenZilo/tree/main/examples)，尝试扫描设备、查询信息、下载录音和接收 IMU 数据。

## 开发指南

| 文档 | 内容 |
| --- | --- |
| [Python SDK 使用手册](https://github.com/ziloai/OpenZilo/blob/main/docs/python-sdk.zh-CN.md) | 公开 API、参数、示例和命令行用法。 |
| [BLE 协议参考](https://github.com/ziloai/OpenZilo/blob/main/docs/protocol.zh-CN.md) | BLE 服务、封包格式、命令和错误码。 |
| [架构与数据流](https://github.com/ziloai/OpenZilo/blob/main/docs/architecture.zh-CN.md) | BLE 传输、录音下载与解码，以及 IMU 事件。 |

## 固件兼容性

现有技术手册基于 SDK **0.5.0**、协议 **v4** 和固件 **V2.000.0001.0015**。这是文档基线，不代表最新发布版本。使用涉及固件行为的说明前，请先核对戒指的固件版本，尤其是工作模式和设备端手势识别功能。

即将发布固件的兼容表正在整理中。

## 使用手册与固件升级

以下内容正在按照即将发布的固件整理：

- 首次使用、按键操作、录音／IMU 工作模式。
- 灯光说明、蓝牙连接、充电和低电量行为。
- 录音存储与文件管理。
- OTA 升级步骤、协议与失败恢复。

## 排障与支持

- [SDK 常见问题](https://github.com/ziloai/OpenZilo/blob/main/docs/python-sdk.zh-CN.md#常见问题)
- [提交问题](https://github.com/ziloai/OpenZilo/issues)
- [私下报告安全漏洞](https://github.com/ziloai/OpenZilo/blob/main/SECURITY.md)

反馈问题时，请提供硬件型号、固件和 SDK 版本、操作系统及复现步骤。公开反馈前请移除设备标识、私人录音和凭据。

## 项目链接

- [OpenZilo 仓库](https://github.com/ziloai/OpenZilo)
- [OpenZilo 官网](https://openzilo.com)
- [AI 编程工具接入指南](https://github.com/ziloai/OpenZilo/blob/main/docs/ai-tools.md)
- [面向编程智能体的文档索引](https://github.com/ziloai/OpenZilo/blob/main/llms.txt)
