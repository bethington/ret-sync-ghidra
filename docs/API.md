# API Documentation

[![API Reference](https://img.shields.io/badge/API-Reference-blue.svg)](#api-documentation)

This document provides technical reference documentation for the ret-sync Ghidra plugin API, including class definitions, method signatures, and communication protocols.

## Table of Contents

- [Core Classes](#core-classes)
- [Communication Protocol](#communication-protocol) 
- [Services](#services)
- [Configuration](#configuration)
- [Address Translation](#address-translation)
- [Examples](#examples)

## Core Classes

### RetSyncPlugin

The main plugin class that extends `ProgramPlugin` and manages the synchronization lifecycle between Ghidra and external debuggers.

#### Class Declaration
```java
@PluginInfo(
    status = PluginStatus.STABLE,
    packageName = CorePluginPackage.NAME,
    category = PluginCategoryNames.NAVIGATION,
    shortDescription = "Reverse-Engineering Tools synchronization, ret-sync.",
    description = "Synchronize a debugging session with Ghidra."
)
public class RetSyncPlugin extends ProgramPlugin
```

#### Key Methods

| Method | Description | Parameters | Returns |
|--------|-------------|------------|---------|
| `init()` | Initializes plugin services and loads configuration | None | `void` |
| `programActivated(Program program)` | Called when a program is activated in Ghidra | `Program activatedProgram` | `void` |
| `enableSync()` | Starts the ret-sync server and begins listening | None | `boolean` |
| `disableSync()` | Stops the ret-sync server and closes connections | None | `void` |
| `syncLoc(long offset, boolean useBase)` | Synchronizes cursor location between tools | `long offset`, `boolean useBase` | `void` |

#### Configuration Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `SYNC_HOST` | `String` | `"localhost"` | Server hostname for connections |
| `SYNC_PORT` | `int` | `9100` | TCP port for the ret-sync server |
| `syncEnabled` | `Boolean` | `false` | Whether synchronization is currently active |
| `syncModAuto` | `Boolean` | `true` | Whether automatic module synchronization is enabled |
| `bUseRawAddr` | `Boolean` | `false` | Whether to use raw addresses instead of rebased addresses |

### RetSyncComponent

UI component that provides the ret-sync control panel interface.

#### Key Methods

| Method | Description | Returns |
|--------|-------------|---------|
| `createComponent()` | Creates and configures the UI panel | `JComponent` |
| `updateStatus(String status)` | Updates the connection status display | `void` |
| `setConnectionCount(int count)` | Updates the client connection counter | `void` |

### ListenerBackground

Network server thread that accepts incoming debugger connections.

#### Constructor
```java
public ListenerBackground(RetSyncPlugin plugin, String host, int port)
```

#### Key Methods

| Method | Description | Returns |
|--------|-------------|---------|
| `run()` | Main server loop accepting connections | `void` |
| `stopServer()` | Gracefully stops the server | `void` |
| `isRunning()` | Checks if server is active | `boolean` |

## Communication Protocol

### Protocol Overview

ret-sync uses a **JSON-based protocol** over TCP sockets for communication between Ghidra and debugger clients.

#### Connection Flow
1. Debugger client connects to Ghidra's ret-sync server (default: localhost:9100)
2. Client sends JSON messages for synchronization events
3. Ghidra processes messages and updates interface accordingly
4. Ghidra can send responses back to clients

### Message Format

All messages must be valid JSON objects with the following structure:

```json
{
    "type": "message_type",
    "offset": "0xaddress",
    "msg": "optional_message_content"
}
```

### Message Types

#### Sync Message (`sync`)
Synchronizes cursor position between tools.

**Format:**
```json
{
    "type": "sync",
    "offset": "0x401000",
    "base": "0x400000"
}
```

**Parameters:**
- `offset` (required): Target address in hexadecimal format
- `base` (optional): Module base address for offset calculation

#### Comment Message (`cmt`)
Adds or updates a comment at a specific address.

**Format:**
```json
{
    "type": "cmt",
    "offset": "0x401000",
    "msg": "This is a comment"
}
```

**Parameters:**
- `offset` (required): Address where comment should be placed
- `msg` (required): Comment text content

#### Remove Comment Message (`rcmt`)
Removes a comment from a specific address.

**Format:**
```json
{
    "type": "rcmt",
    "offset": "0x401000"
}
```

**Parameters:**
- `offset` (required): Address where comment should be removed

#### Label Message (`lbl`)
Adds or updates a label at a specific address.

**Format:**
```json
{
    "type": "lbl",
    "offset": "0x401000",
    "msg": "function_name"
}
```

**Parameters:**
- `offset` (required): Address where label should be placed
- `msg` (required): Label name

#### Breakpoint Message (`bc`)
Sets a breakpoint at a specific address.

**Format:**
```json
{
    "type": "bc",
    "offset": "0x401000"
}
```

**Parameters:**
- `offset` (required): Address where breakpoint should be set

### Error Handling

When processing fails, ret-sync may send error responses:

```json
{
    "type": "error",
    "msg": "Error description",
    "code": 400
}
```

## Services

### LocalColorizerService

Provides enhanced highlighting for synchronized locations in the Ghidra interface.

#### Methods

| Method | Description | Parameters | Returns |
|--------|-------------|------------|---------|
| `setHighlight(Address addr)` | Highlights an address | `Address addr` | `void` |
| `clearHighlight()` | Clears all highlights | None | `void` |
| `updateHighlight(Address addr)` | Updates highlight to new address | `Address addr` | `void` |

### RequestHandler

Processes incoming synchronization requests from connected debugger clients.

#### Key Methods

| Method | Description | Parameters | Returns |
|--------|-------------|------------|---------|
| `processRequest(String json)` | Processes a JSON request | `String json` | `boolean` |
| `handleSync(JSONObject msg)` | Handles sync messages | `JSONObject msg` | `void` |
| `handleComment(JSONObject msg)` | Handles comment messages | `JSONObject msg` | `void` |

### ClientHandler

Manages individual client connections and message routing.

#### Constructor
```java
public ClientHandler(Socket clientSocket, RetSyncPlugin plugin)
```

#### Connection Management

| Method | Description | Returns |
|--------|-------------|---------|
| `run()` | Main client handling loop | `void` |
| `disconnect()` | Gracefully disconnects client | `void` |
| `isConnected()` | Checks connection status | `boolean` |

## Configuration

### Configuration Loading

Configuration is loaded from `~/.sync` file using INI format:

```java
public void loadConfiguration() {
    Path configPath = Paths.get(System.getProperty("user.home"), CONF_INI_FILE);
    if (Files.exists(configPath)) {
        Ini ini = new Ini(new FileInputStream(configPath.toFile()));
        // Process configuration sections
    }
}
```

### Configuration Sections

| Section | Purpose |
|---------|---------|
| `[INTERFACE]` | Network and UI settings |
| `[ALIASES]` | Module name mappings |
| `[OPTIONS]` | Behavior configuration |

## Address Translation

### Image Base Handling

ret-sync handles address translation between different address spaces:

#### Properties

| Property | Type | Description |
|----------|------|-------------|
| `imageBaseLocal` | `Address` | Base address in Ghidra |
| `imageBaseRemote` | `Address` | Base address in debugger |
| `moduleBaseRemote` | `Map<String, Long>` | Module base addresses from debugger |

#### Translation Methods

```java
// Convert debugger address to Ghidra address
Address translateAddress(long debuggerAddr, String moduleName) {
    // Implementation handles module mapping and base translation
}

// Convert Ghidra address to debugger address  
long translateToDebugger(Address ghidraAddr) {
    // Implementation handles reverse translation
}
```

### Module Mapping

Module aliases are used to map debugger module names to Ghidra program names:

```java
Map<String, String> aliases = new HashMap<>();
// Loaded from [ALIASES] section in configuration
```

## Examples

### Basic Plugin Usage

```java
// Initialize ret-sync plugin
RetSyncPlugin plugin = new RetSyncPlugin(tool);
plugin.init();

// Enable synchronization
plugin.enableSync();

// Sync to specific location
plugin.syncLoc(0x401000, false);
```

### Sending Custom Messages

```java
// Create sync message
JSONObject syncMsg = new JSONObject();
syncMsg.put("type", "sync");
syncMsg.put("offset", "0x401000");

// Send to request handler
requestHandler.processRequest(syncMsg.toString());
```

### Configuration Example

```java
// Load and process configuration
public void loadConfiguration() {
    try {
        Ini ini = new Ini(new FileInputStream(configFile));
        Section interfaceSection = ini.get("INTERFACE");
        
        if (interfaceSection != null) {
            SYNC_HOST = interfaceSection.get("host", SYNC_HOST_DEFAULT);
            SYNC_PORT = Integer.parseInt(interfaceSection.get("port", 
                String.valueOf(SYNC_PORT_DEFAULT)));
        }
        
        // Process aliases section
        Section aliasSection = ini.get("ALIASES");
        if (aliasSection != null) {
            for (String key : aliasSection.keySet()) {
                aliases.put(key, aliasSection.get(key));
            }
        }
    } catch (IOException e) {
        cs.println("[!] Error loading configuration: " + e.getMessage());
    }
}
```

## Error Codes

| Code | Message | Description |
|------|---------|-------------|
| 400 | Bad Request | Invalid JSON format or missing required fields |
| 404 | Not Found | Address or module not found |
| 500 | Internal Error | Plugin or Ghidra internal error |

## Thread Safety

ret-sync components are designed for concurrent access:

- **UI updates** are dispatched to the Swing Event Dispatch Thread
- **Network operations** run on background threads
- **Ghidra API calls** are synchronized appropriately

## Performance Considerations

- **Batch operations** when possible to reduce UI updates
- **Address caching** to avoid repeated translations
- **Connection pooling** for multiple debugger clients
- **Lazy loading** of configuration and resources

---

**Note:** This API is subject to change between versions. Always refer to the latest documentation and source code for the most current information.
