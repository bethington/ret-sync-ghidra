# ret-sync for Ghidra

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)
[![Ghidra](https://img.shields.io/badge/Ghidra-11.4.2-green.svg)](https://ghidra-sre.org/)

A Ghidra plugin that provides real-time synchronization between dynamic analysis tools (debuggers) and Ghidra's static analysis interface, enabling seamless cursor tracking, comment sharing, and collaborative reverse engineering workflows.

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Quick Start](#quick-start)
- [Documentation](#documentation)
- [Architecture](#architecture)
- [Development](#development)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)
- [Authors](#authors)

## Overview

ret-sync enables bidirectional synchronization between your debugging session and Ghidra's static analysis environment. By connecting debuggers (WinDbg, x64dbg, GDB, etc.) to Ghidra through a network socket, you can:

- Step through code in your debugger and see the corresponding location highlighted in Ghidra
- Click on addresses in Ghidra to navigate to the same location in your debugger
- Share analysis artifacts (comments, labels, functions) between both tools in real-time

## Features

- ✅ **Real-time cursor synchronization** between debugger and Ghidra
- ✅ **Bidirectional comment sharing** - comments added in either tool appear in both
- ✅ **Label synchronization** - function names and labels are shared between tools
- ✅ **Multi-debugger support** - works with various debuggers through ret-sync clients
- ✅ **Address translation** - handles different image base addresses between static and dynamic analysis
- ✅ **Module-aware synchronization** - supports multi-module debugging scenarios
- ✅ **Enhanced highlighting** - provides visual feedback for synchronized locations
- ✅ **Cross-platform compatibility** - Windows, Linux, and macOS support

## Quick Start

### Prerequisites

- Ghidra 11.4.2 or later
- Java 21 or higher
- A compatible debugger with ret-sync client support

### Installation

1. **Download** the latest extension from the `dist/` directory: `ghidra_*_PUBLIC_*_retsync.zip`
2. **Install** in Ghidra:
   - Open Ghidra → **File → Install Extensions...**
   - Click **+** and select the ZIP file
   - Restart Ghidra
3. **Enable** the plugin:
   - **File → Configure → Plugins** → Search for "ret-sync" and check the box

📖 **For detailed installation instructions, see [Installation Guide](docs/INSTALL.md)**

### Basic Usage

1. **Prepare Ghidra:**
   - Open your target binary in Ghidra
   - Complete initial analysis
2. **Start ret-sync:**
   - Go to **Tools → ret-sync** 
   - Click **Enable sync**
   - Verify status shows "listening on localhost:9100"
3. **Connect debugger:**
   - Load ret-sync client in your debugger
   - Connect to Ghidra (typically `!sync` in WinDbg or similar command)

📖 **For complete usage guide and examples, see [Usage Guide](docs/USAGE.md)**

## Documentation

This project includes comprehensive documentation to help you get started and make the most of ret-sync:

### 📚 Complete Documentation Suite

| Document | Description |
|----------|-------------|
| **[Installation Guide](docs/INSTALL.md)** | Detailed setup instructions for all platforms |
| **[Configuration Reference](docs/CONFIGURATION.md)** | Complete configuration options and examples |
| **[Usage Guide](docs/USAGE.md)** | Step-by-step tutorials and practical examples |
| **[API Documentation](docs/API.md)** | Technical reference for developers |
| **[Troubleshooting Guide](docs/TROUBLESHOOTING.md)** | Solutions for common issues |

### 🚀 Getting Started Path

New users should follow this documentation sequence:

1. **[Installation Guide](docs/INSTALL.md)** → Get ret-sync installed and running
2. **[Configuration Reference](docs/CONFIGURATION.md)** → Set up your environment  
3. **[Usage Guide](docs/USAGE.md)** → Learn to use all features effectively

### 🔧 Advanced Resources

For power users and developers:

- **[API Documentation](docs/API.md)** → Plugin architecture and communication protocol
- **[Troubleshooting Guide](docs/TROUBLESHOOTING.md)** → Debug and resolve complex issues

## Quick Reference

### Building the Extension

```bash
# Set Ghidra installation directory
export GHIDRA_INSTALL_DIR=/path/to/ghidra

# Build extension (Linux/macOS)
./gradlew buildExtension

# Build extension (Windows)
gradlew.bat buildExtension
```

### Basic Configuration

Create `~/.sync` configuration file:

```ini
[INTERFACE]
host=localhost
port=9100

[ALIASES]
ntdll=ntdll.dll
kernel32=kernel32.dll
```

### Supported Debuggers

| Debugger | Platform | Use Case |
|----------|----------|----------|
| **WinDbg** | Windows | Kernel and user-mode debugging |
| **x64dbg/x32dbg** | Windows | Reverse engineering and malware analysis |
| **GDB** | Linux/Unix | Native application debugging |
| **IDA Pro** | Cross-platform | Static analysis integration (via ret-sync IDA plugin) |

## Architecture

### Core Components

| Component | Responsibility |
|-----------|----------------|
| **RetSyncPlugin** | Main plugin class managing synchronization lifecycle |
| **RetSyncComponent** | UI component providing the ret-sync control panel |
| **ListenerBackground** | Network server accepting debugger connections |
| **RequestHandler** | Processes synchronization requests from clients |
| **ClientHandler** | Manages individual client connections and state |
| **LocalColorizerService** | Provides enhanced highlighting for synchronized locations |

### Communication Protocol

ret-sync uses a JSON-based protocol over TCP sockets with these message types:

| Message Type | Purpose |
|--------------|---------|
| `sync` | Synchronize cursor position |
| `cmt` | Add/update comments |
| `rcmt` | Remove comments |
| `lbl` | Add/update labels |
| `bc` | Set breakpoints |

📖 **For complete protocol specification, see [API Documentation](docs/API.md)**

## Development

### Project Structure

```
ret-sync-ghidra/
├── src/main/java/retsync/          # Java source code
├── src/main/help/                  # Help documentation  
├── src/main/resources/             # Resources (images, etc.)
├── lib/                            # External JAR dependencies
├── data/                           # Data files and language definitions
├── ghidra_scripts/                 # Ghidra scripts
├── docs/                           # Documentation files
├── build.gradle                    # Gradle build configuration
├── extension.properties            # Extension metadata
└── README.md                       # This file
```

### Build Configuration

#### Development Build
```bash
# Configure for development build
# In GHIDRA_INSTALL_DIR/Ghidra/application.properties
application.release.name=DEV

./gradlew buildExtension
# Output: ghidra_*_DEV_*_retsync.zip
```

#### Production Build  
```bash
# Configure for public release
# In GHIDRA_INSTALL_DIR/Ghidra/application.properties
application.release.name=PUBLIC

./gradlew buildExtension
# Output: ghidra_*_PUBLIC_*_retsync.zip
```

📖 **For complete development setup, see [Installation Guide](docs/INSTALL.md)**

### Dependencies

| Library | Version | Purpose |
|---------|---------|---------|
| **ini4j** | 0.5.4 | INI configuration file parsing |
| **json** | 20190722 | JSON message processing |
| **json-simple** | 1.1.1 | Lightweight JSON handling |

## Troubleshooting

### Common Issues & Quick Fixes

| Issue | Quick Fix |
|-------|-----------|
| **Plugin not loading** | Check Ghidra version compatibility and verify installation |
| **Connection refused** | Verify firewall settings and port availability (default: 9100) |
| **Sync not working** | Check module aliases and address translation settings |
| **Performance issues** | Ensure Ghidra analysis is complete before enabling sync |

🔧 **For comprehensive troubleshooting, see [Troubleshooting Guide](docs/TROUBLESHOOTING.md)**

## Contributing

We welcome contributions! Please:

1. **Fork** the repository
2. **Create** a feature branch (`git checkout -b feature/amazing-feature`)
3. **Commit** your changes (`git commit -m 'Add amazing feature'`)
4. **Push** to the branch (`git push origin feature/amazing-feature`)
5. **Open** a Pull Request

📖 **For development guidelines, see [API Documentation](docs/API.md)**

## License

This project is licensed under the **GNU General Public License v3.0** - see the [LICENSE](LICENSE) file for details.

## Related Projects

- 🔗 **[ret-sync](https://github.com/bootleg/ret-sync)** - Main ret-sync project with debugger clients
- 🔗 **[ret-sync IDA Plugin](https://github.com/bootleg/ret-sync)** - IDA Pro integration for ret-sync

## Authors

- **Alexandre Gazet** ([@bootleg](https://github.com/bootleg)) - *Original author and maintainer*
- **Contributors** - See the [ret-sync project](https://github.com/bootleg/ret-sync) for additional contributors

---

⭐ **If you find this project useful, please consider giving it a star!** ⭐
