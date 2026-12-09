**织网引擎**让客户端运行用户自制的工具，并通过类型化端口把工具连成工作流。

[English](README.md) · **简体中文** · [MIT 许可证](LICENSE)

## 技术栈

![C++20](https://img.shields.io/badge/C%2B%2B-20-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![CMake 3.20+](https://img.shields.io/badge/CMake-3.20%2B-064F8C?style=flat-square&logo=cmake&logoColor=white)
![Python 3.12+](https://img.shields.io/badge/Python-3.12%2B-3776AB?style=flat-square&logo=python&logoColor=white)
![Unreal Engine 5.8](https://img.shields.io/badge/Unreal_Engine-5.8-263248?style=flat-square&logo=unrealengine&logoColor=white)

## 正在做的事

- **网页工具优先。** 在 Unreal Engine 里打开本地网页工具，把输出交给宿主。Win64 参考宿主已通过字符计数器验证这条链路。
- **社区发布。** 将公共 HTTPS 网站和带版本的静态网页接入社区展板，正在进行产品联调。
- **首版目标。** 串联两个工具，并在重启客户端后恢复工作流。

核心库和宿主原型仍在开发，待公开发布。

## 代表模块

- **Weaver Core** 校验端口类型，在已连接的工具间投递数据。
- **WeaverHost** 是独立的 Unreal Engine 参考宿主，用于展示工具并接收用户操作。
- **网页工具启动器**提供本地网页入口，让宿主接收项目声明的输出。
- **静态发布器**为社区展板生成不可变的 HTTPS 网页版本。

## 联系

[GitHub Issues](https://github.com/uwindmagic/Weaver/issues) · [提交 PR](https://github.com/uwindmagic/Weaver/pulls) · [中文文档](https://github.com/uwindmagic/Weaver/wiki/Home%E2%80%90zh%E2%80%90CN)
