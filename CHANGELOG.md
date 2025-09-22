# Changelog

All notable changes to the ret-sync Ghidra plugin project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Initial release of ret-sync Ghidra plugin
- Real-time cursor synchronization between debugger and Ghidra
- Bidirectional comment sharing functionality
- Label synchronization support
- Multi-debugger support (WinDbg, x64dbg, GDB, IDA Pro)
- Address translation handling for different image bases
- Module-aware synchronization for multi-module debugging
- Enhanced highlighting for synchronized locations
- Cross-platform compatibility (Windows, Linux, macOS)
- JSON-based communication protocol over TCP
- Comprehensive documentation suite
- Configuration file support with INI format
- Network security considerations and firewall configuration
- Performance optimization features
- Troubleshooting guides and diagnostic tools

### Dependencies
- Java 21 or higher
- Ghidra 11.4.2 or later
- ini4j 0.5.4 for configuration file parsing
- JSON libraries for message processing

### Supported Debuggers
- WinDbg (Windows kernel and user-mode debugging)
- x64dbg/x32dbg (Windows reverse engineering)
- GDB (Linux/Unix debugging)
- IDA Pro (Cross-platform static analysis integration)

## [1.0.0] - 2025-09-21

### Initial Release
- First public release of ret-sync for Ghidra
- Complete synchronization framework
- Full documentation suite
- Build system and packaging
