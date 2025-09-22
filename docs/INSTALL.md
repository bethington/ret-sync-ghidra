# Installation Guide

[![Installation](https://img.shields.io/badge/Installation-Guide-green.svg)](#installation-guide)
[![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20macOS-lightgrey.svg)](#platform-support)

This guide provides step-by-step instructions for installing the ret-sync Ghidra plugin across all supported platforms.

## Table of Contents

- [Prerequisites](#prerequisites)
- [Quick Installation](#quick-installation)
- [Build from Source](#build-from-source)
- [Platform-Specific Instructions](#platform-specific-instructions)
- [Verification](#verification)
- [Troubleshooting](#troubleshooting)
- [Uninstallation](#uninstallation)

## Prerequisites

### System Requirements

| Requirement | Version | Download Link |
|-------------|---------|---------------|
| **Ghidra** | 11.4.2+ | [NSA Ghidra Releases](https://github.com/NationalSecurityAgency/ghidra/releases) |
| **Java JDK** | 21+ | [Eclipse Adoptium](https://adoptium.net/) |
| **Gradle** | 8.5+ | Included (gradlew) |

### Platform Support

- ✅ **Windows 10/11** (x64)
- ✅ **Linux** (Ubuntu 20.04+, CentOS 8+, Fedora 35+)
- ✅ **macOS** (10.15+, both Intel and Apple Silicon)

### Verify Prerequisites

**Check Ghidra Installation:**
```bash
# Navigate to Ghidra directory and test
cd /path/to/ghidra
./ghidraRun                    # Linux/macOS
ghidraRun.bat                  # Windows
```

**Check Java Version:**
```bash
java -version
javac -version
```

**Expected Output:**
```
java version "21.0.x" or higher
javac 21.0.x or higher
```

## Quick Installation

### Option 1: Pre-built Extension (Recommended)

**For End Users - No Build Required**

1. **Download Extension**
   - Navigate to the project's `dist/` directory
   - Download: `ghidra_*_PUBLIC_*_retsync.zip`

2. **Install in Ghidra**
   ```
   Ghidra → File → Install Extensions... → [+] → Select ZIP → Restart
   ```

3. **Enable Plugin**
   ```
   File → Configure → Plugins → Search "ret-sync" → ☑ Enable → OK
   ```

4. **Verify Installation**
   - Look for **Tools → ret-sync** in the menu bar
   - Or find the ret-sync panel in the interface

### Option 2: Build from Source

**For Developers and Advanced Users**

#### Quick Build Commands

```bash
# Set environment variable
export GHIDRA_INSTALL_DIR=/path/to/ghidra    # Linux/macOS
set GHIDRA_INSTALL_DIR=C:\path\to\ghidra     # Windows CMD
$env:GHIDRA_INSTALL_DIR="C:\path\to\ghidra"  # Windows PowerShell

# Build extension
./gradlew buildExtension        # Linux/macOS
gradlew.bat buildExtension     # Windows

# Install the generated ZIP file (found in dist/ directory)
```

## Build from Source

### Step 1: Obtain Source Code

```bash
# Clone repository (if available via git)
git clone <repository-url>
cd ret-sync-ghidra

# Or extract from source archive
unzip ret-sync-ghidra-source.zip
cd ret-sync-ghidra
```

### Step 2: Configure Environment

#### Windows Configuration

**PowerShell (Recommended):**
```powershell
# Set environment variable for current session
$env:GHIDRA_INSTALL_DIR="C:\path\to\ghidra_11.4.2"

# Or set permanently via System Properties
# System Properties → Advanced → Environment Variables
# Add: GHIDRA_INSTALL_DIR = C:\path\to\ghidra_11.4.2
```

**Command Prompt:**
```cmd
set GHIDRA_INSTALL_DIR=C:\path\to\ghidra_11.4.2
```

#### Linux/macOS Configuration

**Temporary (Current Session):**
```bash
export GHIDRA_INSTALL_DIR=/opt/ghidra_11.4.2
```

**Permanent:**
```bash
# Add to shell profile (~/.bashrc, ~/.zshrc, etc.)
echo 'export GHIDRA_INSTALL_DIR=/opt/ghidra_11.4.2' >> ~/.bashrc
source ~/.bashrc
```

### Step 3: Build Extension

#### Development Build
```bash
# Configure for development (includes debug symbols)
# Edit: GHIDRA_INSTALL_DIR/Ghidra/application.properties
# Set: application.release.name=DEV

# Build
./gradlew buildExtension        # Linux/macOS
gradlew.bat buildExtension     # Windows

# Output: ghidra_11.4.2_DEV_YYYYMMDD_retsync.zip
```

#### Production Build
```bash
# Configure for production release
# Edit: GHIDRA_INSTALL_DIR/Ghidra/application.properties
# Set: application.release.name=PUBLIC

# Build
./gradlew buildExtension

# Output: ghidra_11.4.2_PUBLIC_YYYYMMDD_retsync.zip
```

#### Build Options

| Command | Purpose |
|---------|---------|
| `./gradlew buildExtension` | Standard build |
| `./gradlew clean buildExtension` | Clean build (recommended for issues) |
| `./gradlew buildExtension --debug` | Debug build output |
| `./gradlew buildExtension --info` | Verbose build information |

### Step 4: Install Built Extension

1. **Locate Built Extension**
   ```
   Built extension location: ./dist/ghidra_*_retsync.zip
   ```

2. **Install in Ghidra**
   - Open Ghidra
   - **File → Install Extensions...**
   - Click **+** (green plus button)
   - Navigate to `dist/` directory
   - Select the `.zip` file
   - Click **OK**

3. **Restart Ghidra**
   - Close Ghidra completely
   - Restart Ghidra

4. **Enable Plugin**
   - **File → Configure → Plugins...**
   - Search for "ret-sync"
   - Check the box next to "RetSyncPlugin"
   - Click **OK**

## Platform-Specific Instructions

### Windows Installation

#### Prerequisites Installation
```powershell
# Install Java 21 (using Chocolatey - optional)
choco install openjdk21

# Or download manually from Eclipse Adoptium
# https://adoptium.net/temurin/releases/
```

#### Build Process
```cmd
REM Set environment variable
set GHIDRA_INSTALL_DIR=C:\Program Files\ghidra_11.4.2

REM Build extension
gradlew.bat clean buildExtension

REM Check output
dir dist\*.zip
```

#### Common Windows Issues
- **Path with spaces:** Use quotes: `"C:\Program Files\Ghidra"`
- **Permission issues:** Run as Administrator if needed
- **Antivirus interference:** Temporarily disable during build

### Linux Installation

#### Prerequisites Installation
```bash
# Ubuntu/Debian
sudo apt update
sudo apt install openjdk-21-jdk

# CentOS/RHEL/Fedora
sudo dnf install java-21-openjdk-devel    # Fedora
sudo yum install java-21-openjdk-devel    # CentOS/RHEL
```

#### Build Process
```bash
# Set environment variable
export GHIDRA_INSTALL_DIR=/opt/ghidra_11.4.2

# Make gradlew executable (if needed)
chmod +x gradlew

# Build extension
./gradlew clean buildExtension

# Check output
ls -la dist/*.zip
```

### macOS Installation

#### Prerequisites Installation
```bash
# Using Homebrew
brew install openjdk@21

# Add to PATH if needed
echo 'export PATH="/opt/homebrew/opt/openjdk@21/bin:$PATH"' >> ~/.zshrc
```

#### Build Process
```bash
# Set environment variable
export GHIDRA_INSTALL_DIR=/Applications/ghidra_11.4.2

# Build extension
./gradlew clean buildExtension

# Check output
ls -la dist/*.zip
```

#### Apple Silicon Notes
- Ghidra runs natively on Apple Silicon
- Use appropriate Java distribution (ARM64 or x86_64)
- Rosetta 2 compatibility available if needed

## Verification

### Basic Verification

1. **Check Plugin List**
   ```
   File → Configure → Plugins → Search "ret-sync"
   Should show: RetSyncPlugin [✓]
   ```

2. **Check Tools Menu**
   ```
   Tools → ret-sync (should appear in menu)
   ```

3. **Test Plugin Interface**
   - Open any program in Ghidra
   - Access ret-sync via Tools menu or panel
   - Click "Enable sync"
   - Status should show: "listening on localhost:9100"

### Advanced Verification

```bash
# Test network connectivity
telnet localhost 9100        # Should connect when sync is enabled
netstat -an | grep 9100      # Should show listening socket
```

### Console Verification

Check Ghidra console for these messages:
```
[*] retsync init
[*] Starting listener thread on localhost:9100
```

## Troubleshooting

### Build Issues

| Issue | Solution |
|-------|----------|
| **GHIDRA_INSTALL_DIR not defined** | Set environment variable correctly |
| **Gradle version mismatch** | Use included `gradlew`/`gradlew.bat` |
| **Permission denied** | Check file permissions, run as admin if needed |
| **Java version error** | Install Java 21+, verify `JAVA_HOME` |

### Installation Issues

| Issue | Solution |
|-------|----------|
| **Extension won't install** | Check Ghidra version compatibility |
| **Plugin won't load** | Verify Java version, check error logs |
| **Missing dependencies** | Ensure all JARs in lib/ directory |

### Debug Build Issues

**Enable verbose output:**
```bash
./gradlew buildExtension --debug --stacktrace
```

**Check build logs:**
```bash
# Build output location
cat build/reports/problems/problems-report.html
```

**Clean build environment:**
```bash
./gradlew clean
rm -rf build/
./gradlew buildExtension
```

### Getting Help

**Before reporting issues:**

1. ✅ Verify all prerequisites are met
2. ✅ Try clean build: `./gradlew clean buildExtension`
3. ✅ Check Ghidra console for error messages
4. ✅ Test with minimal configuration
5. ✅ Review troubleshooting steps above

**Information to collect:**
- Operating system and version
- Ghidra version
- Java version (`java -version` output)
- Complete error messages
- Build log output

## Uninstallation

### Remove Plugin

1. **Disable Plugin**
   ```
   File → Configure → Plugins → Uncheck "RetSyncPlugin"
   ```

2. **Remove Extension**
   ```
   File → Install Extensions... → Select ret-sync → [-] (remove button)
   ```

3. **Restart Ghidra**
   - Complete restart required
   - Plugin and settings will be removed

### Clean Removal

**Remove configuration files:**
```bash
# Remove user configuration
rm ~/.sync                    # Linux/macOS
del %USERPROFILE%\.sync      # Windows
```

**Remove build artifacts (if built from source):**
```bash
./gradlew clean
rm -rf build/ dist/          # Linux/macOS
rmdir /s build dist         # Windows
```

---

**🎉 Success!** After installation, proceed to the [Configuration Guide](CONFIGURATION.md) to set up ret-sync for your debugging environment.
