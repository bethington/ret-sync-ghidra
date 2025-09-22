# Troubleshooting Guide

[![Troubleshooting](https://img.shields.io/badge/Troubleshooting-Guide-red.svg)](#troubleshooting-guide)
[![Support Level](https://img.shields.io/badge/Support-Community-brightgreen.svg)](#community-support)

This comprehensive troubleshooting guide helps you diagnose and resolve common issues with the ret-sync Ghidra plugin, from installation problems to advanced synchronization challenges.

## Table of Contents

- [Quick Diagnostics](#quick-diagnostics)
- [Installation Issues](#installation-issues)
- [Connection Problems](#connection-problems)
- [Synchronization Issues](#synchronization-issues)
- [Performance Problems](#performance-problems)
- [Platform-Specific Issues](#platform-specific-issues)
- [Advanced Debugging](#advanced-debugging)
- [Getting Help](#getting-help)

## Quick Diagnostics

### 30-Second Health Check

Run these quick tests to identify the most common issues:

```bash
# 1. Test Ghidra plugin status
# Open Ghidra → Tools menu → Look for "ret-sync"

# 2. Test network connectivity
telnet localhost 9100        # Should connect when sync enabled
nc -v localhost 9100         # Linux alternative

# 3. Check configuration file
cat ~/.sync                  # Linux/macOS
type %USERPROFILE%\.sync     # Windows

# 4. Verify Java version
java -version                # Should show 21.0.x or higher
```

### Common Error Patterns

| Error Pattern | Quick Fix | Details |
|---------------|-----------|---------|
| **"Plugin not found"** | Enable in plugin manager | [Installation Issues](#installation-issues) |
| **"Connection refused"** | Check firewall/port | [Connection Problems](#connection-problems) |
| **"Module not found"** | Fix alias configuration | [Synchronization Issues](#synchronization-issues) |
| **"Address translation failed"** | Check image bases | [Synchronization Issues](#synchronization-issues) |

## Installation Issues

### Extension Won't Install

#### Symptoms
- Ghidra shows error when selecting ZIP file
- "Invalid extension" or "Incompatible extension" messages
- Extension appears corrupted or incomplete

#### Diagnostic Steps
```bash
# 1. Verify ZIP file integrity
unzip -t ghidra_*_retsync.zip

# 2. Check file contents
unzip -l ghidra_*_retsync.zip

# Expected contents:
# - extension.properties
# - lib/retsync.jar
# - Module.manifest
# - data/ (optional)
# - ghidra_scripts/ (optional)
```

#### Solutions

**Version Compatibility Issues:**
```
Problem: Extension built for different Ghidra version
Solution: 
1. Check extension filename for version: ghidra_11.4.2_*
2. Verify your Ghidra version: Help → About Ghidra
3. Download/build compatible extension version
```

**Corrupted Download:**
```
Problem: ZIP file corrupted during download/transfer
Solution:
1. Re-download the extension file
2. Verify file size matches expected size
3. Check MD5/SHA checksums if available
```

**Permission Issues:**
```
Problem: Insufficient permissions to install extension
Solution:
1. Run Ghidra as administrator (Windows)
2. Check write permissions to Ghidra directory
3. Temporarily disable antivirus during installation
```

### Plugin Won't Load After Installation

#### Symptoms
- Extension installed successfully but plugin missing from Tools menu
- Plugin appears in extension list but won't enable
- Error messages in Ghidra console during startup

#### Diagnostic Steps
```
1. File → Configure → Plugins
2. Search for "ret-sync" or "RetSync"
3. Check if plugin is listed but unchecked
4. Look for error icons or status messages
```

#### Solutions

**Plugin Not Enabled:**
```
Problem: Plugin installed but not activated
Solution:
1. File → Configure → Configure Plugins
2. Search "ret-sync"
3. Check box next to "RetSyncPlugin"
4. Click OK and restart if prompted
```

**Dependency Issues:**
```
Problem: Missing required JAR files or Java version mismatch
Solution:
1. Verify Java 21+ installation
2. Check lib/ directory contains:
   - ini4j-0.5.4.jar
   - json-20190722.jar
   - json-simple-1.1.1.jar
3. Reinstall extension if JARs missing
```

**Class Loading Errors:**
```bash
# Check Ghidra console for errors like:
# "ClassNotFoundException" or "NoClassDefFoundError"

# Solution: Clean installation
1. Uninstall ret-sync extension completely
2. Restart Ghidra
3. Clear Ghidra cache: Delete ~/.ghidra/.ghidra_*/cache
4. Reinstall extension
```

## Connection Problems

### ret-sync Server Won't Start

#### Symptoms
- "Enable sync" button has no effect
- Status remains "Disabled" or shows error
- No "listening" message in console

#### Diagnostic Steps
```bash
# 1. Check port availability
netstat -an | grep :9100        # Linux/macOS
netstat -an | findstr :9100     # Windows

# 2. Test manual port binding
python3 -c "import socket; s=socket.socket(); s.bind(('localhost', 9100)); print('Port available')"

# 3. Check firewall status
# Windows: Windows Security → Firewall & network protection
# Linux: sudo ufw status
```

#### Solutions

**Port Already in Use:**
```ini
Problem: Another application using port 9100
Solution: Change port in configuration

[INTERFACE]
host=localhost
port=9101    # Use alternative port

# Then restart ret-sync server
```

**Firewall Blocking:**
```bash
# Windows Solution:
netsh advfirewall firewall add rule name="ret-sync" dir=in action=allow protocol=TCP localport=9100

# Linux Solution (UFW):
sudo ufw allow 9100/tcp

# Linux Solution (iptables):
sudo iptables -A INPUT -p tcp --dport 9100 -j ACCEPT
```

**Permission Issues:**
```
Problem: Insufficient privileges to bind to port
Solution:
1. Run Ghidra as administrator (Windows)
2. Use port > 1024 (avoid privileged ports)
3. Check user permissions for network binding
```

### Debugger Can't Connect to Ghidra

#### Symptoms
- ret-sync server running but debugger fails to connect
- "Connection refused" or "Connection timeout" in debugger
- Network connectivity appears fine

#### Diagnostic Steps
```bash
# 1. Test basic connectivity
telnet localhost 9100
# Should show: "Connected to localhost" or similar

# 2. Check if Ghidra is actually listening
netstat -tuln | grep :9100
# Should show: tcp 0.0.0.0:9100 LISTEN

# 3. Test from debugger host (if remote)
telnet ghidra-host 9100
```

#### Solutions

**Network Configuration Issues:**
```ini
Problem: Server only listening on localhost, remote debugger can't connect
Solution: Configure for network access

[INTERFACE]
host=0.0.0.0    # Listen on all interfaces
port=9100

# Security: Use firewall rules to limit access
```

**Client Version Mismatch:**
```
Problem: Debugger ret-sync client incompatible with Ghidra plugin
Solution:
1. Update ret-sync client to latest version
2. Check client-server protocol compatibility
3. Verify client installation in debugger
```

**Authentication/Protocol Issues:**
```
Problem: Connection established but protocol handshake fails
Solution:
1. Check debugger ret-sync client logs
2. Enable debug mode in Ghidra: debug_mode=true
3. Monitor both sides for protocol errors
```

## Synchronization Issues

### Cursor Synchronization Not Working

#### Symptoms
- Debugger steps but Ghidra cursor doesn't move
- Ghidra navigation doesn't affect debugger
- Partial synchronization (one direction works, other doesn't)

#### Diagnostic Steps
```ini
# 1. Enable debug output
[OPTIONS]
debug_mode=true

# 2. Check console for sync messages
# Should see: "[*] sync request from client"
# Should see: "[*] syncing to address 0x..."

# 3. Verify module mapping
# Should see: "[*] module mapped: name -> program"
```

#### Solutions

**Module Mapping Issues:**
```ini
Problem: Debugger module names don't match Ghidra program names
Solution: Configure proper aliases

[ALIASES]
# Map debugger names to Ghidra names
main=MyApplication.exe
ntdll=ntdll.dll
kernel32=kernel32.dll

# Check debugger module list and add all modules
```

**Address Translation Problems:**
```
Problem: Address spaces don't align between tools
Solution:
1. Check image base addresses match
2. Verify ASLR handling is correct
3. Enable raw address mode if needed:

[OPTIONS]
use_raw_addresses=true
```

**Protocol Communication Issues:**
```bash
# Problem: Messages not reaching destination
# Debug steps:
1. Enable network packet capture (Wireshark)
2. Monitor JSON message exchange
3. Check for malformed messages
4. Verify message parsing in both tools
```

### Comments Not Synchronizing

#### Symptoms
- Comments added in Ghidra don't appear in debugger
- Debugger comments don't sync to Ghidra
- Partial comment synchronization

#### Solutions

**Comment Format Issues:**
```
Problem: Comments not in synchronizable format
Solution:
1. In Ghidra: Use EOL comments with ; prefix
   Example: "; This function allocates memory"
2. Verify comment placement at instruction addresses
3. Check comment length limits
```

**Permission Issues:**
```
Problem: Target tool doesn't allow comment modifications
Solution:
1. Check debugger write permissions
2. Verify Ghidra program is not read-only
3. Ensure sufficient privileges in both tools
```

**Character Encoding:**
```
Problem: Special characters corrupted during sync
Solution:
1. Use ASCII characters only for synchronized comments
2. Check UTF-8 encoding support in debugger
3. Avoid problematic characters: quotes, backslashes
```

## Performance Problems

### Slow Synchronization Response

#### Symptoms
- Noticeable delay between debugger action and Ghidra update
- UI lag during stepping or navigation
- High CPU usage during synchronization

#### Diagnostic Steps
```bash
# 1. Measure sync latency
time telnet localhost 9100    # Should connect quickly

# 2. Monitor resource usage
top -p $(pgrep ghidra)        # Linux
tasklist /fi "imagename eq ghidra*"  # Windows

# 3. Check network latency (remote debugging)
ping ghidra-host
```

#### Solutions

**Network Optimization:**
```ini
Problem: High network latency
Solution:
[INTERFACE]
host=localhost    # Use local connections when possible

[OPTIONS]
connection_timeout=10    # Reduce timeout for faster failure detection
```

**Resource Optimization:**
```
Problem: Ghidra performance bottlenecks
Solution:
1. Close unused programs in Ghidra
2. Increase JVM heap size:
   Edit ghidraRun: -Xmx4G (or higher)
3. Disable unnecessary analysis features
4. Use SSD storage for Ghidra projects
```

**Synchronization Frequency:**
```ini
Problem: Too many sync updates overwhelming system
Solution:
[OPTIONS]
auto_sync=false    # Manual sync control

# Use step-over instead of step-into for library code
# Batch operations when possible
```

### High Memory Usage

#### Symptoms
- Ghidra or debugger consuming excessive memory
- System becomes unresponsive during analysis
- Out-of-memory errors

#### Solutions

**Memory Leak Detection:**
```bash
# Monitor memory growth over time
while true; do
    ps aux | grep ghidra | awk '{print $6}'  # Linux
    sleep 10
done
```

**Resource Management:**
```
Problem: Memory not released properly
Solution:
1. Restart ret-sync connection periodically
2. Close unused debugger connections
3. Limit number of concurrent sync clients
4. Clear Ghidra analysis cache regularly
```

## Platform-Specific Issues

### Windows Issues

#### Common Problems

**Antivirus Interference:**
```
Problem: Antivirus blocking ret-sync network connections
Solution:
1. Add Ghidra to antivirus whitelist
2. Exclude ret-sync ports from scanning
3. Temporarily disable real-time protection during analysis
```

**Windows Defender SmartScreen:**
```
Problem: ret-sync extension blocked as unknown publisher
Solution:
1. Right-click ZIP → Properties → Unblock
2. Add exception in Windows Security
3. Use "Run anyway" when prompted
```

**Path Issues with Spaces:**
```bash
# Problem: Paths with spaces cause build/install issues
# Solution: Use quotes
set GHIDRA_INSTALL_DIR="C:\Program Files\Ghidra"
```

### Linux Issues

#### Permission Problems
```bash
# Problem: Permission denied accessing ports or files
# Solution: Check user permissions
sudo usermod -a -G dialout $USER    # For serial debugging
sudo setcap cap_net_bind_service=+ep ghidraRun  # Bind low ports
```

#### Library Dependencies
```bash
# Problem: Missing system libraries
# Solution: Install development packages
sudo apt-get install openjdk-21-jdk build-essential  # Ubuntu
sudo dnf install java-21-openjdk-devel gcc  # Fedora
```

### macOS Issues

#### Gatekeeper Issues
```bash
# Problem: macOS blocks unsigned extensions
# Solution: Bypass Gatekeeper for development
sudo spctl --master-disable  # Temporarily disable
# Or: System Preferences → Security → Allow apps from anywhere
```

#### Apple Silicon Compatibility
```
Problem: Java/Ghidra architecture mismatch
Solution:
1. Use native ARM64 Java distribution
2. Or use x86_64 Java with Rosetta 2
3. Ensure consistent architecture across tools
```

## Advanced Debugging

### Enable Comprehensive Logging

#### Ghidra-Side Debugging
```ini
# Maximum debug configuration
[OPTIONS]
debug_mode=true

# Also edit RetSyncPlugin.java constants:
DEBUG_CALLBACK = true;
DEBUG_MODULES = true;
```

#### Network Protocol Debugging
```bash
# Capture ret-sync traffic with tcpdump
sudo tcpdump -i lo -A port 9100

# Or use Wireshark for GUI analysis
# Filter: tcp.port == 9100
```

#### Java Debug Options
```bash
# Enable JVM debugging for Ghidra
export JAVA_OPTS="-Xdebug -Xrunjdwp:transport=dt_socket,server=y,suspend=n,address=5005"
./ghidraRun

# Connect with Java debugger on port 5005
```

### Log File Analysis

#### Ghidra Log Locations
```bash
# Ghidra application logs
~/.ghidra/.ghidra_11.4.2_PUBLIC/application.log

# System-specific logs
# Windows: %APPDATA%\ghidra\
# Linux: ~/.ghidra/
# macOS: ~/Library/Application Support/ghidra/
```

#### Common Log Patterns
```
# Look for these patterns in logs:
ERROR.*ret.*sync     # ret-sync specific errors
Exception.*Socket    # Network issues
ClassNotFoundException.*retsync  # Loading issues
```

### Build and Development Issues

#### Clean Development Environment
```bash
# Complete clean rebuild
./gradlew clean
rm -rf build/ dist/ .gradle/
./gradlew buildExtension

# Reset Ghidra plugin cache
rm -rf ~/.ghidra/.ghidra_*/plugins/
```

#### Extension Development Debug
```bash
# Build with maximum verbosity
./gradlew buildExtension --debug --info --stacktrace

# Check build reports
cat build/reports/problems/problems-report.html
```

## Getting Help

### Before Reporting Issues

#### Information to Collect

**System Environment:**
```bash
# Collect system information
uname -a                    # Linux/macOS
systeminfo                 # Windows
java -version
./gradlew --version
```

**Ghidra Information:**
```
1. Ghidra version: Help → About Ghidra
2. Plugin status: File → Configure → Plugins
3. Extension info: File → Install Extensions
4. Console output during error reproduction
```

**Network Diagnostics:**
```bash
# Network connectivity tests
netstat -tuln | grep 9100
telnet localhost 9100
ping localhost
```

#### Reproduction Steps

**Create Minimal Test Case:**
1. Use simple test binary (e.g., Hello World)
2. Document exact steps to reproduce issue
3. Include configuration files used
4. Provide error messages and logs

**Debug Configuration:**
```ini
# Use this configuration for bug reports
[INTERFACE]
host=localhost
port=9100

[OPTIONS]
debug_mode=true

[ALIASES]
# Minimal aliases for test case
test=test.exe
```

### Community Support

#### Support Channels

- 📋 **Issue Tracker:** Report bugs and feature requests
- 🗨️ **Discussion Forums:** Community Q&A and tips
- 📚 **Documentation:** This guide and related documents
- 🔗 **ret-sync Project:** Main project for debugger clients

#### Effective Issue Reports

**Good Issue Report Template:**
```markdown
## Problem Description
Brief description of the issue

## Environment
- OS: Windows 10/Linux Ubuntu 20.04/macOS 12.0
- Ghidra: 11.4.2 PUBLIC
- Java: 21.0.1
- Debugger: WinDbg/GDB/x64dbg version

## Steps to Reproduce
1. Step one
2. Step two
3. Step three

## Expected Behavior
What should happen

## Actual Behavior
What actually happens

## Additional Context
- Configuration files
- Error messages
- Screenshots if relevant
```

### Self-Help Resources

#### Documentation Review Order

1. 📖 **[Installation Guide](INSTALL.md)** - Setup and basic installation
2. 📖 **[Configuration Guide](CONFIGURATION.md)** - Detailed configuration options
3. 📖 **[Usage Guide](USAGE.md)** - Practical usage examples
4. 📖 **[API Documentation](API.md)** - Technical details for developers

#### Troubleshooting Checklist

**Pre-Support Checklist:**
- [ ] ✅ Read relevant documentation sections
- [ ] ✅ Tried clean installation/rebuild
- [ ] ✅ Tested with minimal configuration
- [ ] ✅ Checked network connectivity
- [ ] ✅ Verified system requirements
- [ ] ✅ Reviewed error logs and console output
- [ ] ✅ Searched existing issues and discussions
- [ ] ✅ Tested with different target binary/debugger

**Most Issues Are Resolved By:**
1. **Configuration problems** (60%) - Check aliases and network settings
2. **Installation issues** (20%) - Clean reinstall with correct versions
3. **Network connectivity** (15%) - Firewall and port configuration
4. **User error** (5%) - Following documentation carefully

---

**💡 Remember:** Most ret-sync issues are configuration-related. Systematic troubleshooting following this guide resolves the majority of problems. When in doubt, start with a clean installation and minimal configuration.
