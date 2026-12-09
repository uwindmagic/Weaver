**Weaver** embeds user-built tools in client applications and connects them through typed ports.

**English** · [简体中文](README.zh-CN.md) · [MIT License](LICENSE)

## Technology

![C++20](https://img.shields.io/badge/C%2B%2B-20-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![CMake 3.20+](https://img.shields.io/badge/CMake-3.20%2B-064F8C?style=flat-square&logo=cmake&logoColor=white)
![Python 3.12+](https://img.shields.io/badge/Python-3.12%2B-3776AB?style=flat-square&logo=python&logoColor=white)
![Unreal Engine 5.8](https://img.shields.io/badge/Unreal_Engine-5.8-263248?style=flat-square&logo=unrealengine&logoColor=white)

## In progress

- **Web tools first.** Run a local web tool in Unreal Engine and route its output to the host. The Win64 reference host has verified this with a character counter.
- **Community publishing.** Connect public HTTPS sites and versioned static releases to community boards. Product integration is in progress.
- **First milestone.** Run two connected tools and restore their workflow after restart.

The core and host prototypes are still in development ahead of their public release.

## Project highlights

- **Weaver Core** checks port types and routes values between connected tools.
- **WeaverHost** is a standalone Unreal Engine reference host for displaying and interacting with tools.
- **Web tool runner** serves a local project and exposes its declared outputs to the host.
- **Static publisher** creates immutable HTTPS releases for community boards.

## Contact

[GitHub Issues](https://github.com/uwindmagic/Weaver/issues) · [Pull requests](https://github.com/uwindmagic/Weaver/pulls) · [Documentation](https://github.com/uwindmagic/Weaver/wiki)
