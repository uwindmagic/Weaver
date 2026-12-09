# 织网引擎

[English](README.md) · **简体中文**

织网是一款可嵌入客户端的能力运行库，用来连接用户自制的工具、应用和资源。宿主可以单独展示某个工具，也可将兼容的输入和输出接成可复用的工作流。Unreal Engine 是首个宿主集成目标，核心库面向 Windows、macOS 和 Linux 设计。

## 从这里开始

| 你想做什么 | 从这里开始 |
| --- | --- |
| 了解引擎和主要概念 | [织网 Wiki · 中文](https://github.com/uwindmagic/Weaver/wiki/Home#中文) |
| 制作网页工具或接入 C++ SDK | [Wiki 快速入门](https://github.com/uwindmagic/Weaver/wiki/Home#快速入门) |
| 反馈问题或提出改动 | [GitHub Issues](https://github.com/uwindmagic/Weaver/issues) · [Pull Requests](https://github.com/uwindmagic/Weaver/pulls) |

## 织网如何工作

- **工具**包含应用逻辑，由作者选择语言和构建工具。
- **契约**声明工具的打开方式、输入输出和所需权限。
- **宿主**注册能力、管理生命周期，并在兼容端口之间投递数据。
- **工作流**由工具和连接组成。跨会话保存和恢复工作流是首版目标。

## 项目进度

开源仓库处于早期开发阶段。本机已实现 C++ 核心库、静态网页开发流程和独立 UE 参考宿主。这些原型尚未纳入公开默认分支。首个产品验收点是在宿主内连接两个用户工具，观察数据流转，并在重启后恢复已保存的工作流。

## 许可证

织网采用 [MIT 许可证](LICENSE)。具有单独许可声明的资产或样例沿用各自条款。
