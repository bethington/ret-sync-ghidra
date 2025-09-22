# Usage Guide

[![Usage Guide](https://img.shields.io/badge/Usage-Guide-blue.svg)](#usage-guide)
[![Skill Level](https://img.shields.io/badge/Skill%20Level-Beginner%20to%20Advanced-yellow.svg)](#skill-levels)

This comprehensive guide walks you through using the ret-sync plugin to synchronize debugging sessions with Ghidra, from basic setup to advanced workflows.

## Table of Contents

- [Quick Start](#quick-start)
- [Basic Workflow](#basic-workflow)
- [Synchronization Features](#synchronization-features)
- [Advanced Usage](#advanced-usage)
- [Practical Examples](#practical-examples)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)

## Quick Start

### Prerequisites Checklist

- [ ] ✅ ret-sync plugin installed and enabled in Ghidra
- [ ] ✅ Target binary loaded and analyzed in Ghidra
- [ ] ✅ Compatible debugger with ret-sync client support
- [ ] ✅ Network connectivity (default: localhost:9100)

### 5-Minute Setup

1. **Load Program:** Open your target binary in Ghidra
2. **Start Server:** Tools → ret-sync → "Enable sync"
3. **Connect Debugger:** Load ret-sync client in your debugger
4. **Verify:** Look for "New client connected" in Ghidra console
5. **Test:** Step in debugger, see highlighting in Ghidra

## Basic Workflow

### Step 1: Prepare Ghidra Environment

#### Load and Analyze Target

```
1. File → Import File → Select your binary
2. Analyze → Auto Analyze → [✓] → Analyze
3. Wait for analysis completion (check bottom-right status)
4. Note: Program name and image base address
```

#### Verify Program Information

| Information | Location | Purpose |
|-------------|----------|---------|
| **Program Name** | Program tree panel | Used for module mapping |
| **Image Base** | Memory map view | Address translation reference |
| **Architecture** | Program info | Debugger compatibility check |

### Step 2: Configure ret-sync

#### Basic Configuration (Optional)

Create `~/.sync` configuration file:

```ini
[INTERFACE]
host=localhost
port=9100

[ALIASES]
# Map debugger module names to Ghidra program names
your_program=your_program.exe
ntdll=ntdll.dll
kernel32=kernel32.dll
```

#### Start ret-sync Server

1. **Access ret-sync Interface:**
   - **Method A:** Tools → ret-sync (menu bar)
   - **Method B:** Look for ret-sync panel in interface

2. **Enable Synchronization:**
   - Click **"Enable sync"** button
   - Status changes to: "listening on localhost:9100"
   - Console output: `[*] Starting listener thread on localhost:9100`

### Step 3: Connect Debugger

#### Supported Debuggers & Commands

| Debugger | Platform | Connection Command |
|----------|----------|-------------------|
| **WinDbg** | Windows | `.load ret_sync_windbg` → `!sync` |
| **x64dbg/x32dbg** | Windows | Plugins → ret-sync → Connect |
| **GDB** | Linux/Unix | `source ret_sync.py` → `sync` |
| **IDA Pro** | Cross-platform | `import ret_sync` → `ret_sync.sync()` |

#### Connection Examples

**WinDbg:**
```
0:000> .load C:\path\to\ret_sync_windbg.dll
0:000> !sync
[ret-sync] Connecting to localhost:9100
[ret-sync] Connected successfully
```

**x64dbg:**
```
1. Plugins → ret-sync → Enable
2. ret-sync → Connect to localhost:9100
3. Status: "Connected" appears in ret-sync panel
```

**GDB:**
```bash
(gdb) source /path/to/ret_sync.py
(gdb) sync
[ret-sync] Connecting to Ghidra at localhost:9100
[ret-sync] Connection established
```

### Step 4: Verify Connection

#### Success Indicators

**In Ghidra Console:**
```
[*] New client connected from 127.0.0.1
[*] Module sync enabled
[*] Client ready for synchronization
```

**In Debugger:**
- Connection status shows "Connected" or "Online"
- ret-sync commands available and responsive
- No error messages in debugger output

## Synchronization Features

### Cursor Synchronization

#### Debugger → Ghidra Sync

**How it works:**
- Step through code in debugger (F7, F8, F9, F10, F11)
- Current instruction automatically highlighted in Ghidra
- Ghidra's listing view scrolls to show current location
- Cross-module synchronization supported

**Debugger Actions that Trigger Sync:**
- ✅ Step Into (F7/F11)
- ✅ Step Over (F8/F10) 
- ✅ Run to breakpoint
- ✅ Manual address navigation
- ✅ Function calls and returns

#### Ghidra → Debugger Sync

**How it works:**
- Double-click instructions in Ghidra
- Right-click → "Sync to debugger"
- Debugger jumps to corresponding address
- Works across different modules and address spaces

**Ghidra Actions that Trigger Sync:**
- ✅ Double-click on instruction
- ✅ Context menu sync commands
- ✅ Address bar navigation
- ✅ Function navigation (Go To)

### Comment Synchronization

#### Ghidra → Debugger Comments

**Adding Synchronized Comments:**
1. Right-click instruction in Ghidra
2. Select **"Set Comment"** → **"EOL Comment"**
3. Add comment with `;` prefix: `; This calls malloc()`
4. Comment appears in debugger at same address

**Comment Format:**
```
; Synchronized comment (appears in debugger)
Regular comment (stays in Ghidra only)
```

#### Debugger → Ghidra Comments

**From Debugger:**
- Add comments using debugger's native comment system
- Comments automatically sync to Ghidra as EOL comments
- Supports multi-line comments (platform dependent)

### Label Synchronization

#### Function Names

**Ghidra → Debugger:**
```
1. Right-click function in Ghidra
2. Rename Function → Enter descriptive name
3. Name appears in debugger disassembly
4. Updates function calls and references
```

**Debugger → Ghidra:**
- Function names added in debugger sync to Ghidra
- Appears in Functions window and symbol table
- Updates cross-references automatically

#### Custom Labels

**Label Management:**
- Add labels at any address in either tool
- Labels synchronize bidirectionally
- Supports address labels and memory labels
- Automatic conflict resolution

### Breakpoint Synchronization

#### Synchronized Breakpoint Operations

| Action | Ghidra → Debugger | Debugger → Ghidra |
|--------|------------------|-------------------|
| **Set Breakpoint** | ✅ Supported | ✅ Supported |
| **Clear Breakpoint** | ✅ Supported | ✅ Supported |
| **Enable/Disable** | ✅ Supported | ✅ Supported |
| **Conditional BP** | ⚠️ Limited | ✅ Full Support |

## Advanced Usage

### Multi-Module Debugging

#### Configuration for Multiple Modules

```ini
[ALIASES]
# Main application
myapp=MyApplication.exe
main=MyApplication.exe

# Dynamic libraries  
core_lib=CoreLibrary.dll
ui_lib=UILibrary.dll
plugin1=Plugin1.dll
plugin2=Plugin2.dll

# System libraries
ntdll=ntdll.dll
kernel32=kernel32.dll
```

#### Workflow for Multi-Module Analysis

1. **Import all modules** into Ghidra as separate programs
2. **Configure aliases** for each module in `.sync` file
3. **Start debugging** main executable
4. **Module switching** happens automatically as debugger execution moves between modules
5. **Cross-module analysis** - comments and labels sync across module boundaries

### Address Translation

#### Understanding Address Spaces

**Static Analysis (Ghidra):**
- Image base: `0x400000` (typical)
- Virtual addresses based on PE/ELF headers
- Fixed address space for analysis

**Dynamic Analysis (Debugger):**
- ASLR-randomized base: `0x7FF123450000` (example)
- Runtime-determined addresses
- May differ between runs

#### How ret-sync Handles Translation

```
Debugger Address: 0x7FF123451234
Ghidra Address:   0x401234
Offset:           0x1234 (same within module)
```

**Translation Process:**
1. ret-sync detects module base addresses
2. Calculates offset from base
3. Maps offset to corresponding Ghidra address
4. Maintains mapping table for multiple modules

### Remote Debugging

#### Network Configuration

**Ghidra Side:**
```ini
[INTERFACE]
host=0.0.0.0    # Accept connections from any IP
port=9100       # Default port
```

**Security Setup:**
```bash
# Use SSH tunnel for secure connection
ssh -L 9100:localhost:9100 user@ghidra-host

# Then connect debugger to localhost:9100
```

#### Remote Debugging Workflow

1. **Configure Ghidra** to accept remote connections
2. **Set up secure tunnel** (SSH/VPN) if needed
3. **Connect remote debugger** to Ghidra host:port
4. **Monitor latency** - remote sync may have delays
5. **Use compression** for large comment/label transfers

## Practical Examples

### Example 1: Windows Malware Analysis

**Scenario:** Analyzing a Windows executable with anti-debugging techniques

**Setup:**
```ini
# Configuration for malware analysis
[INTERFACE]
host=localhost
port=9100

[OPTIONS]
auto_sync=true
debug_mode=true
use_raw_addresses=true

[ALIASES]
# Common malware targets
ntdll=ntdll.dll
kernel32=kernel32.dll
user32=user32.dll
wininet=wininet.dll
ws2_32=ws2_32.dll
```

**Workflow:**
1. Load malware sample in Ghidra (isolated environment)
2. Start ret-sync server
3. Launch x64dbg with anti-anti-debugging plugins
4. Connect ret-sync
5. Set breakpoints on API calls in both tools
6. Trace execution with synchronized analysis

### Example 2: Linux Application Debugging

**Scenario:** Debugging a multi-threaded Linux application

**Setup:**
```bash
# Install GDB ret-sync client
git clone https://github.com/bootleg/ret-sync
cp ret-sync/ext_gdb/sync.py ~/.gdbinit.d/

# Start debugging session
gdb ./my_application
```

**Workflow:**
```bash
(gdb) source ~/.gdbinit.d/sync.py
(gdb) sync
(gdb) break main
(gdb) run
# Synchronization active - step through with Ghidra analysis
```

### Example 3: Embedded Systems Analysis

**Scenario:** ARM firmware analysis with OpenOCD + GDB

**Setup:**
```bash
# OpenOCD connection to target
openocd -f interface/stlink.cfg -f target/stm32f4x.cfg

# GDB connection to OpenOCD
arm-none-eabi-gdb firmware.elf
```

**ret-sync Integration:**
```bash
(gdb) target remote localhost:3333
(gdb) source ret_sync.py
(gdb) sync
# Now synchronized with Ghidra's ARM analysis
```

## Best Practices

### Setup Recommendations

#### Pre-Analysis Preparation

1. ✅ **Complete Ghidra analysis** before starting ret-sync
2. ✅ **Configure module aliases** for all expected modules
3. ✅ **Test connectivity** with simple telnet/nc before debugging
4. ✅ **Create project backup** before extensive synchronized analysis

#### Configuration Best Practices

```ini
# Recommended production configuration
[INTERFACE]
host=localhost              # Security: local only
port=9100                   # Standard port

[OPTIONS]
auto_sync=true             # Convenience
debug_mode=false           # Performance
use_raw_addresses=false    # Compatibility

[ALIASES]
# Always include system libraries
ntdll=ntdll.dll
kernel32=kernel32.dll
# Add application-specific modules
```

### Workflow Optimization

#### Efficient Synchronization

1. **Start with breakpoints** at key functions
2. **Use step-over** for library calls (unless analyzing the library)
3. **Add comments incrementally** during analysis
4. **Save Ghidra project frequently** to preserve synchronized analysis
5. **Use labels liberally** for important addresses

#### Performance Tips

- ✅ **Limit debug output** for better performance
- ✅ **Close unused debugger windows** to reduce update overhead
- ✅ **Use local connections** when possible (lower latency)
- ✅ **Batch comment updates** rather than one-by-one
- ❌ **Avoid excessive stepping** in tight loops

### Collaborative Analysis

#### Team Synchronization

1. **Share configuration files** (`.sync`) across team
2. **Use consistent module aliases** for compatibility
3. **Document analysis methodology** in synchronized comments
4. **Export findings** regularly from both tools
5. **Maintain analysis journals** with timestamped progress

## Troubleshooting

### Quick Diagnostics

#### Connection Issues

**Problem:** "Connection refused" or "Cannot connect"

**Quick Fixes:**
```bash
# Test if ret-sync server is running
telnet localhost 9100

# Check if port is available
netstat -an | grep 9100      # Linux/macOS
netstat -an | findstr 9100   # Windows

# Verify firewall settings
# Windows: Allow port 9100 in Windows Firewall
# Linux: sudo ufw allow 9100/tcp
```

#### Synchronization Not Working

**Problem:** Debugger steps but Ghidra doesn't update

**Quick Fixes:**
1. **Check module mapping:** Verify aliases in `.sync` file
2. **Enable debug mode:** Set `debug_mode=true` and check console
3. **Verify address translation:** Check if image bases are detected correctly
4. **Test manual sync:** Try double-clicking in Ghidra to test reverse sync

#### Performance Issues

**Problem:** Slow synchronization or UI lag

**Solutions:**
1. **Reduce update frequency:** Use step-over instead of step-into for library code
2. **Optimize configuration:** Disable debug mode, use localhost connection
3. **Close unnecessary panels:** Reduce UI update overhead in both tools
4. **Restart sync connection:** Disable and re-enable synchronization

### Common Error Messages

| Error Message | Cause | Solution |
|---------------|-------|----------|
| "Module not found" | Missing alias configuration | Add module to [ALIASES] section |
| "Address translation failed" | Image base mismatch | Check debugger and Ghidra base addresses |
| "Connection timeout" | Network/firewall issue | Verify connectivity and firewall rules |
| "Sync protocol error" | Version incompatibility | Update ret-sync clients to matching versions |

---

**🎯 Next Steps:** Once you're comfortable with basic synchronization, explore the [Configuration Guide](CONFIGURATION.md) for advanced settings and the [Troubleshooting Guide](TROUBLESHOOTING.md) for detailed problem resolution.
