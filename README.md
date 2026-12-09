# Weaver Engine

**English** · [简体中文](README.zh-CN.md)

Weaver is an embeddable engine that lets client applications run user-built tools and connect them into workflows. A tool can open on its own, or its outputs can feed other tools through typed ports. Unreal Engine is the first host integration target, and the C++ core is designed for Windows, macOS, and Linux.

## What you can build

- **Tool authors** bring their own code, interface, and build tools. A tool specifies an entry point and declares the data it can receive or send.
- **Client developers** embed Weaver and choose which tools, views, and native capabilities their client exposes.
- **Users** open tools individually or connect them into a workflow. For example, a character counter can send an integer to a native status panel in the host.

## How it works

Weaver Core registers tools as capabilities with named inputs and outputs, checks their types, and routes values between connected ports. Tool adapters handle startup and present the tool's interface. The host owns sessions, input focus, and access to native capabilities.

## Project status

The project is in early development. A C++ static library, a local web-tool runner, and an independent UE reference host are available in development. Win64 testing confirmed the character counter's integer event reached the native host. These prototypes have yet to reach the public default branch.

The first product milestone is to connect two user-created tools, observe data flowing between them in the client, and restore the saved workflow after restart.

## Documentation and contributions

Build instructions, SDK usage, and examples live in the [Weaver Wiki](https://github.com/uwindmagic/Weaver/wiki). To report a problem or propose a change, use [GitHub Issues](https://github.com/uwindmagic/Weaver/issues) or open a [pull request](https://github.com/uwindmagic/Weaver/pulls).

## License

Weaver is licensed under the [MIT License](LICENSE). Assets or examples with their own notices retain their stated terms.
