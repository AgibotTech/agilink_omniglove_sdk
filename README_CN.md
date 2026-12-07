[English README](README.md)

# Omniglove SDK

Omniglove SDK 用于在应用中读取 OmniGlove 手套的运动和触觉数据。发行包包含公开头文件、原生库、安装工具和接入示例。

从[最新版本](https://github.com/AgibotTech/agilink_omniglove_sdk/releases/latest)的 **Assets** 下载 SDK，发行说明会标明对应的压缩包。解压后可查看平台安装指南，并用 SHA256SUMS 校验文件。[版本历史](https://github.com/AgibotTech/agilink_omniglove_sdk/releases)

| 平台 | 架构 | 数据模式 |
| --- | --- | --- |
| Linux | x86_64、aarch64 | DIRECT、UDP |
| Windows | x86_64 | DIRECT |
| macOS 14+ | Apple Silicon（arm64） | DIRECT |
| Android API 23+ | arm64-v8a、armeabi-v7a、x86_64 | DIRECT、UDP |

## 文档

- [公开 C API](docs/cn/PUBLIC_C_API.md)
- [数据流布局](docs/cn/STREAM_DATA_V1.md)、[ROS 2 数据](docs/cn/ROS2_STREAM_DATA_V1.md)及[触觉数据](docs/cn/TACTILE_LAYOUT_V1.md)
- [PICO 手柄转接支架](docs/pico-controller-mount/README_CN.md)

Omniglove 自有代码和文档采用[木兰宽松许可证，第 2 版（MulanPSL-2.0）](LICENSE)。第三方许可证及配套的 libusb 源码见[第三方许可说明](THIRD_PARTY_NOTICES_CN.md)。
