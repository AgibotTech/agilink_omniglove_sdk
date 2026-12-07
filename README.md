[中文 README](README_CN.md)

# Omniglove SDK

The Omniglove SDK lets applications read motion and tactile data from OmniGlove gloves. The distribution includes public headers, native libraries, installation tools, and examples.

Download the SDK from **Assets** on the [latest release](https://github.com/AgibotTech/agilink_omniglove_sdk/releases/latest). The release notes identify the distribution archives. The extracted archive includes the platform installation guides and a `SHA256SUMS` file for verification. [Release history](https://github.com/AgibotTech/agilink_omniglove_sdk/releases)

| Platform | Architectures | Data modes |
| --- | --- | --- |
| Linux | x86_64, aarch64 | DIRECT, UDP |
| Windows | x86_64 | DIRECT |
| macOS 14+ | Apple Silicon (arm64) | DIRECT |
| Android API 23+ | arm64-v8a, armeabi-v7a, x86_64 | DIRECT, UDP |

## Documentation

- [Public C API](docs/en/PUBLIC_C_API.md)
- [Stream layouts](docs/en/STREAM_DATA_V1.md), [ROS 2 data](docs/en/ROS2_STREAM_DATA_V1.md), and [tactile data](docs/en/TACTILE_LAYOUT_V1.md)
- [PICO controller mount](docs/pico-controller-mount/README.md)

Omniglove-owned code and documentation are licensed under [MulanPSL-2.0](LICENSE). See the [third-party notices](THIRD_PARTY_NOTICES.md) for third-party licenses and corresponding libusb source.
