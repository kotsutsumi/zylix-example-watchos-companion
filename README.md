# watchOS Companion

watchOS companion app with Digital Crown and complications

## Overview

This is an official Zylix example demonstrating watchOS companion app with Digital Crown and complications.

## Requirements

- [Zig](https://ziglang.org/download/) 0.15.0 or later
- [Zylix](https://github.com/kotsutsumi/zylix) core library

## Quick Start

```bash
# Build the project
cd core
zig build

# Run tests
zig build test

# Build for WASM
zig build -Dtarget=wasm32-freestanding
```

## Project Structure

```
watchos-companion/
├── README.md           # This file
├── LICENSE             # MIT License
├── core/
│   ├── build.zig       # Build configuration
│   └── src/
│       ├── main.zig    # Entry point
│       └── app.zig     # Application logic
└── platforms/          # Platform-specific shells
```

## Related Examples

See the [Zylix Examples](https://github.com/kotsutsumi?tab=repositories&q=zylix-example) for more.

## License

MIT License - See [LICENSE](LICENSE) for details.
