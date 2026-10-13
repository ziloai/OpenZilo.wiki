# OpenZilo Documentation

Guides for using your OpenZilo ring and building with the Python SDK.

[English](https://github.com/ziloai/OpenZilo/wiki) | [简体中文](https://github.com/ziloai/OpenZilo/wiki/Home-zh-CN)

## Getting Started

Start with the [installation and quick start guide](https://github.com/ziloai/OpenZilo/blob/main/README.md#quick-start), then try the [examples](https://github.com/ziloai/OpenZilo/tree/main/examples) for scanning, device information, audio downloads, and IMU streaming.

## Developer Guide

The technical guides below are currently available in Simplified Chinese.

| Guide | What you will find |
| --- | --- |
| [Python SDK](https://github.com/ziloai/OpenZilo/blob/main/docs/python-sdk.zh-CN.md) | Public APIs, parameters, examples, and command-line usage. |
| [BLE Protocol](https://github.com/ziloai/OpenZilo/blob/main/docs/protocol.zh-CN.md) | BLE services, packet layouts, commands, and error codes. |
| [Architecture and Data Flow](https://github.com/ziloai/OpenZilo/blob/main/docs/architecture.zh-CN.md) | BLE transport, audio transfer and decoding, and IMU events. |

## Firmware Compatibility

The existing technical guides document SDK **0.5.0**, protocol **v4**, and firmware **V2.000.0001.0015**. This identifies their documentation baseline, not the latest firmware release. Check your ring's firmware version before following firmware-specific instructions, especially those concerning operating modes and onboard gesture recognition.

A compatibility table for the upcoming firmware is being prepared.

## User Guide and Firmware Updates

The following documentation is being prepared for the upcoming firmware:

- First-use setup, buttons, and recording / IMU modes.
- LED indicators, Bluetooth connections, charging, and low-battery behavior.
- Recording storage and file management.
- OTA update instructions, protocol, and recovery.

## Troubleshooting and Support

- [SDK troubleshooting (简体中文)](https://github.com/ziloai/OpenZilo/blob/main/docs/python-sdk.zh-CN.md#常见问题)
- [Report an issue](https://github.com/ziloai/OpenZilo/issues)
- [Report a security vulnerability privately](https://github.com/ziloai/OpenZilo/blob/main/SECURITY.md)

When reporting an issue, include your hardware model, firmware and SDK versions, operating system, and steps to reproduce it. Remove device identifiers, private recordings, and credentials from public reports.

## Project Links

- [OpenZilo repository](https://github.com/ziloai/OpenZilo)
- [OpenZilo website](https://openzilo.com)
- [Coding agent setup](https://github.com/ziloai/OpenZilo/blob/main/docs/ai-tools.md)
- [Documentation index for coding agents](https://github.com/ziloai/OpenZilo/blob/main/llms.txt)
