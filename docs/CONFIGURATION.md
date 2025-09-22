# Configuration Guide

[![Configuration](https://img.shields.io/badge/Configuration-Guide-orange.svg)](#configuration-guide)

This guide provides comprehensive information on configuring the ret-sync plugin for optimal performance and compatibility with your debugging environment.

## Table of Contents

- [Overview](#overview)
- [Configuration File](#configuration-file)
- [Configuration Sections](#configuration-sections)
- [Network Configuration](#network-configuration)
- [Advanced Configuration](#advanced-configuration)
- [Configuration Examples](#configuration-examples)
- [Troubleshooting Configuration](#troubleshooting-configuration)

## Overview

The ret-sync plugin uses an INI-format configuration file to customize its behavior, network settings, and module mappings. Proper configuration is essential for seamless synchronization between Ghidra and your debugging tools.

### Key Configuration Features

- ✅ **Network Settings** - Host, port, and connection parameters
- ✅ **Module Mapping** - Alias debugger modules to Ghidra programs
- ✅ **Behavior Control** - Auto-sync, address handling, and UI preferences
- ✅ **Debug Options** - Verbose logging and troubleshooting features

## Configuration File

### File Location

| Platform | Location | Example Path |
|----------|----------|--------------|
| **Windows** | `%USERPROFILE%\.sync` | `C:\Users\username\.sync` |
| **Linux** | `~/.sync` | `/home/username/.sync` |
| **macOS** | `~/.sync` | `/Users/username/.sync` |

### File Format

The configuration file uses standard **INI format** with sections and key-value pairs:

```ini
[SECTION_NAME]
key=value
another_key=another_value

; Comments start with semicolon
# Hash comments are also supported
```

## Configuration Sections

### [INTERFACE] Section

Controls network connectivity and user interface settings.

#### Network Settings

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `host` | String | `localhost` | IP address or hostname for the ret-sync server |
| `port` | Integer | `9100` | TCP port number for incoming connections |

#### UI Settings

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `enhanced_highlight` | Boolean | `true` | Enable enhanced visual highlighting |

#### Host Configuration Examples

```ini
[INTERFACE]
# Local debugging only (most secure)
host=localhost

# Accept connections from any interface (for remote debugging)
host=0.0.0.0

# Bind to specific network interface
host=192.168.1.100
```

#### Port Configuration

```ini
[INTERFACE]
# Default port
port=9100

# Custom port (avoid conflicts)
port=12345

# Alternative common ports
port=9101    # For secondary instance
port=9200    # Custom high port
```

**Port Selection Guidelines:**
- Use ports **1024-65535** (avoid well-known ports 0-1023)
- Ensure port is not used by other applications
- Consider firewall rules when selecting ports

### [ALIASES] Section

Maps module names between debugger and Ghidra programs. Critical for multi-module synchronization.

#### Why Module Aliases Matter

Debuggers and Ghidra may use different names for the same modules:
- Debugger: `ntdll` → Ghidra: `ntdll.dll`
- Debugger: `main` → Ghidra: `application.exe`

#### Common System Library Mappings

```ini
[ALIASES]
# Windows Core Libraries
ntdll=ntdll.dll
kernel32=kernel32.dll
kernelbase=kernelbase.dll
user32=user32.dll
gdi32=gdi32.dll
advapi32=advapi32.dll
shell32=shell32.dll
ole32=ole32.dll
oleaut32=oleaut32.dll
comctl32=comctl32.dll

# Visual C++ Runtime
msvcrt=msvcrt.dll
vcruntime140=vcruntime140.dll
msvcp140=msvcp140.dll
ucrtbase=ucrtbase.dll

# .NET Framework
mscorlib=mscorlib.dll
system=system.dll
system_core=system.core.dll
```

#### Application-Specific Mappings

```ini
[ALIASES]
# Map your application modules
myapp=myapplication.exe
main=application.exe
plugin1=myplugin.dll
helper=helpermodule.dll
lib=mylibrary.dll
```

### [OPTIONS] Section

Controls plugin behavior and advanced features.

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `auto_sync` | Boolean | `true` | Automatically enable sync when program loads |
| `use_raw_addresses` | Boolean | `false` | Use raw addresses instead of rebased addresses |
| `debug_mode` | Boolean | `false` | Enable verbose debug output |
| `sync_comments` | Boolean | `true` | Enable comment synchronization |
| `sync_labels` | Boolean | `true` | Enable label synchronization |
| `connection_timeout` | Integer | `30` | Connection timeout in seconds |

#### Options Examples

```ini
[OPTIONS]
# Enable automatic synchronization
auto_sync=true

# Use raw addresses for advanced debugging
use_raw_addresses=false

# Enable debug output for troubleshooting
debug_mode=false

# Customize synchronization features
sync_comments=true
sync_labels=true

# Network timeout configuration
connection_timeout=30
```

## Network Configuration

### Firewall Configuration

Ensure your firewall allows connections on the configured port:

#### Windows Firewall

```cmd
# Allow ret-sync through Windows Firewall
netsh advfirewall firewall add rule name="ret-sync" dir=in action=allow protocol=TCP localport=9100

# For custom port
netsh advfirewall firewall add rule name="ret-sync-custom" dir=in action=allow protocol=TCP localport=12345
```

#### Linux (UFW)

```bash
# Allow ret-sync port
sudo ufw allow 9100/tcp

# For custom port
sudo ufw allow 12345/tcp
```

#### Linux (iptables)

```bash
# Allow ret-sync port
sudo iptables -A INPUT -p tcp --dport 9100 -j ACCEPT

# Make persistent (varies by distribution)
sudo iptables-save > /etc/iptables/rules.v4
```

### Security Considerations

#### Local Development
```ini
[INTERFACE]
# Most secure: localhost only
host=localhost
port=9100
```

#### Network Debugging
```ini
[INTERFACE]
# Accept remote connections
host=0.0.0.0
port=9100
```

**Security Best Practices:**
- ✅ Use `localhost` for local debugging
- ✅ Use VPN or SSH tunnels for remote access
- ✅ Configure firewall rules appropriately
- ❌ Avoid exposing ret-sync to untrusted networks

## Advanced Configuration

### Multiple Debugger Instances

```ini
[INTERFACE]
# Primary instance
host=localhost
port=9100

# Configure additional instances manually:
# Instance 2: port=9101
# Instance 3: port=9102
```

### Dynamic Module Loading

For applications with runtime-loaded modules:

```ini
[ALIASES]
# Base application
myapp=myapp.exe

# Dynamic plugins (use wildcards conceptually)
plugin_auth=auth_plugin.dll
plugin_network=network_plugin.dll
plugin_ui=ui_plugin.dll

# Version-specific modules
mylib_v1=mylib.dll
mylib_v2=mylib.dll
mylib_latest=mylib.dll
```

### Performance Tuning

```ini
[OPTIONS]
# Optimize for performance
auto_sync=false          # Manual sync control
debug_mode=false         # Disable debug overhead
connection_timeout=10    # Faster timeout

[INTERFACE]
# Local connections for speed
host=localhost
```

## Configuration Examples

### Example 1: Local Development

```ini
# Minimal local development setup
[INTERFACE]
host=localhost
port=9100
enhanced_highlight=true

[OPTIONS]
auto_sync=true
debug_mode=true

[ALIASES]
# Essential system libraries only
ntdll=ntdll.dll
kernel32=kernel32.dll
```

### Example 2: Remote Debugging

```ini
# Remote debugging configuration
[INTERFACE]
host=0.0.0.0
port=9100
enhanced_highlight=true

[OPTIONS]
auto_sync=false
use_raw_addresses=false
debug_mode=false
connection_timeout=60

[ALIASES]
# Comprehensive system library mapping
ntdll=ntdll.dll
kernel32=kernel32.dll
user32=user32.dll
advapi32=advapi32.dll
msvcrt=msvcrt.dll
ws2_32=ws2_32.dll
```

### Example 3: Malware Analysis

```ini
# Malware analysis setup
[INTERFACE]
host=localhost
port=9100
enhanced_highlight=true

[OPTIONS]
auto_sync=true
use_raw_addresses=true
debug_mode=true
sync_comments=true
sync_labels=true

[ALIASES]
# Common malware target libraries
ntdll=ntdll.dll
kernel32=kernel32.dll
user32=user32.dll
wininet=wininet.dll
ws2_32=ws2_32.dll
crypt32=crypt32.dll
advapi32=advapi32.dll
```

### Example 4: Multi-Module Application

```ini
# Complex application with multiple modules
[INTERFACE]
host=localhost
port=9100

[OPTIONS]
auto_sync=true
debug_mode=false

[ALIASES]
# Main application
myapp=MyApplication.exe
main=MyApplication.exe

# Application modules
core=CoreModule.dll
ui=UIModule.dll
database=DatabaseModule.dll
network=NetworkModule.dll
crypto=CryptoModule.dll

# Third-party libraries
sqlite=sqlite3.dll
openssl=libeay32.dll
```

## Troubleshooting Configuration

### Common Configuration Issues

#### Configuration Not Loading

**Symptoms:** Default settings used despite custom configuration file

**Solutions:**
1. **Check file location:** Ensure `.sync` is in the correct directory
2. **Verify file permissions:** File must be readable by the user running Ghidra
3. **Validate syntax:** Check INI format is correct (no extra spaces, proper sections)

**Debug Steps:**
```bash
# Check if file exists and is readable
ls -la ~/.sync              # Linux/macOS
dir %USERPROFILE%\.sync     # Windows

# Validate INI syntax (basic check)
cat ~/.sync                 # Linux/macOS
type %USERPROFILE%\.sync    # Windows
```

#### Connection Issues

**Symptoms:** Debugger cannot connect to ret-sync server

**Solutions:**
1. **Port conflicts:** Check if another application uses the same port
2. **Firewall blocking:** Ensure firewall allows the configured port
3. **Address binding:** Try `host=0.0.0.0` if `localhost` doesn't work

**Debug Commands:**
```bash
# Check port availability
netstat -an | grep :9100        # Linux/macOS
netstat -an | findstr :9100     # Windows

# Test connection
telnet localhost 9100
nc -v localhost 9100            # Linux/macOS
```

#### Module Mapping Issues

**Symptoms:** Synchronization fails when switching between modules

**Solutions:**
1. **Case sensitivity:** Ensure alias names match exactly (case-sensitive on Linux)
2. **Missing aliases:** Add entries for all modules used by your target
3. **Debug output:** Enable `debug_mode=true` to see module mapping attempts

**Debug Configuration:**
```ini
[OPTIONS]
debug_mode=true
```

Then check Ghidra console for messages like:
```
[*] Module mapped: kernel32 -> kernel32.dll
[!] Module not found: unknown_module
```

### Validation Checklist

Before reporting configuration issues:

- [ ] ✅ Configuration file exists in correct location
- [ ] ✅ File has proper read permissions
- [ ] ✅ INI syntax is valid (sections, key=value pairs)
- [ ] ✅ Port is available and not blocked by firewall
- [ ] ✅ Module aliases cover all target modules
- [ ] ✅ Network connectivity works (test with telnet/nc)
- [ ] ✅ Debug mode enabled to see detailed output

### Default Configuration

If no configuration file exists, ret-sync uses these defaults:

```ini
[INTERFACE]
host=localhost
port=9100
enhanced_highlight=true

[OPTIONS]
auto_sync=true
use_raw_addresses=false
debug_mode=false
sync_comments=true
sync_labels=true
connection_timeout=30
```

---

**💡 Tip:** Start with a minimal configuration and gradually add settings as needed. This approach helps identify configuration issues more easily.
