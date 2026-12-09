# Weaver Engine

**English** · [简体中文](README.zh-CN.md)

Weaver is an embeddable runtime for connecting user-built tools, applications, and resources. A host can present each tool on its own or connect compatible inputs and outputs into a reusable workflow. Unreal Engine is the first host integration target. Windows, macOS, and Linux are design targets for the core library.

## Start here

| What you want to do | Where to start |
| --- | --- |
| Understand the runtime and its terminology | [Weaver Wiki](https://github.com/uwindmagic/Weaver/wiki) |
| Build a web tool or integrate the C++ SDK | [Wiki quick start](https://github.com/uwindmagic/Weaver/wiki/Home#quick-start) |
| Report a problem or propose a change | [GitHub Issues](https://github.com/uwindmagic/Weaver/issues) · [Pull requests](https://github.com/uwindmagic/Weaver/pulls) |

## How it fits together

- **Tools** contain the application logic and use the author's choice of language and build system.
- **Contracts** describe how to open tools, what inputs and outputs they provide, and which permissions they need.
- **Hosts** register capabilities, manage their lifecycle, and route values between compatible ports.
- **Workflows** are collections of tools and their connections. Saving and restoring a workflow across sessions is a first-release goal.

## Project status

The public repository is in early development. Local development has produced a C++ core library, a static web authoring workflow, and a reference UE host. These prototypes have yet to reach the public default branch. The first product milestone is to connect two user-created tools, observe data flowing between them in the host, and restore the saved workflow on restart.

## License

Weaver is licensed under the [MIT License](LICENSE). Assets or examples with their own notices retain their stated terms.
