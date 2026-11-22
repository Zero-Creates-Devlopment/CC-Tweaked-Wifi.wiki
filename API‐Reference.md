# API Reference

Complete documentation of the `wifi` Lua module.

## Loading the Module

```lua
local wifi = require("wifi")
```

## Configuration Functions

### `configureWifi(ssid, password)`

Configure the router's SSID and password. Must be called from a computer attached to the router.

**Parameters:**
- `ssid` (string): Network name (1-32 characters)
- `password` (string): Network password (1-32 characters)

**Returns:**
- `success` (boolean): `true` if configuration succeeded
- `reason` (string, optional): Error message if failed

**Example:**
```lua
local ok, err = wifi.configureWifi("Workshop", "secure-pass")
if not ok then
  print("Config failed: " .. err)
end
```

---

## Connection Functions

### `listNearbyRouters()`

Discover routers within range that have a bridge computer attached.

**Returns:**
- `routers` (table): Array of router info tables

**Router Info Table:**
```lua
{
  ssid = "NetworkName",
  signal = 90,           -- Signal strength (0-100)
  clients = 5,           -- Connected clients
  wanPeers = 2           -- Connected WAN peers
}
```

**Example:**
```lua
local routers = wifi.listNearbyRouters()
for i, router in ipairs(routers) do
  print(i .. ": " .. router.ssid .. " (signal: " .. router.signal .. "%)")
end
```

---

### `connect(ssid, password)`

Connect to a nearby router.

**Parameters:**
- `ssid` (string): Network SSID
- `password` (string): Network password

**Returns:**
- `connected` (boolean): `true` if connection succeeded
- `reason` (string, optional): Error message if failed

**Failure Reasons:**
- `"Router not found"` - No router with that SSID in range
- `"Wrong password"` - Password mismatch
- `"Router full"` - Maximum clients reached
- `"Already connected"` - Already connected to this router

**Example:**
```lua
local ok, err = wifi.connect("Workshop", "secure-pass")
assert(ok, "Connection failed: " .. err)
```

---

### `disconnect()`

Disconnect from the current router.

**Returns:**
- None

**Example:**
```lua
wifi.disconnect()
print("Disconnected from network")
```

---

## Network Information Functions

### `getStatus()`

Get information about the current connection.

**Returns:**
- `status` (table): Connection status table, or `nil` if not connected

**Status Table:**
```lua
{
  connected = true,
  ssid = "Workshop",
  ip = "192.168.1.5",
  gateway = "192.168.1.1",
  prefix = 24,
  mac = "00:1a:2b:3c:4d:5e"
}
```

**Example:**
```lua
local status = wifi.getStatus()
if status then
  print("IP: " .. status.ip)
  print("SSID: " .. status.ssid)
else
  print("Not connected")
end
```

---

### `getIP()`

Get your current LAN IP address (shorthand for `getStatus().ip`).

**Returns:**
- `ip` (string): IP address (e.g., "192.168.1.5"), or `nil` if not connected

**Example:**
```lua
print("Your IP is: " .. (wifi.getIP() or "not connected"))
```

---

### `getDomainRecords()`

List all known domain-to-IP mappings.

**Returns:**
- `records` (table): Map of domain names to IP addresses

**Example:**
```lua
local records = wifi.getDomainRecords()
for domain, ip in pairs(records) do
  print(domain .. " (" .. ip .. ")")
end
```

---

## Domain Functions

### `registerDomain(domain)`

Register a domain name that other computers can use to send messages to this computer.

**Parameters:**
- `domain` (string): Domain name (1-32 characters, lowercase)

**Returns:**
- `success` (boolean): `true` if registration succeeded
- `reason` (string, optional): Error message if failed

**Example:**
```lua
local ok, err = wifi.registerDomain("storage.main")
if ok then
  print("Registered as 'storage.main'")
else
  print("Registration failed: " .. err)
end
```

---

### `unregisterDomain(domain)`

Unregister a previously registered domain.

**Parameters:**
- `domain` (string): Domain name to unregister

**Returns:**
- `success` (boolean): `true` if unregistration succeeded

**Example:**
```lua
wifi.unregisterDomain("storage.main")
```

---

## Messaging Functions

### `send(target, message)`

Send a message to another computer by domain name or IP address.

**Parameters:**
- `target` (string): Destination domain name or IP address
- `message` (table): Message data (can contain any Lua tables, strings, numbers, booleans)

**Returns:**
- `sent` (boolean): `true` if message was sent
- `reason` (string, optional): Error message if failed

**Example:**
```lua
local ok, err = wifi.send("storage.main", {
  command = "store",
  item = "diamond",
  quantity = 64
})

if not ok then
  print("Send failed: " .. err)
end
```

---

### `receive(timeout)`

Wait for and receive an incoming message.

**Parameters:**
- `timeout` (number, optional): Maximum seconds to wait (default: infinity)

**Returns:**
- `packet` (table, optional): Received message, or `nil` if timeout
- `reason` (string, optional): Timeout reason if no message

**Packet Table:**
```lua
{
  from = "source.domain",     -- Sender's domain or IP
  message = { ... },          -- The sent message table
  timestamp = 1234567890      -- Server time when sent
}
```

**Example:**
```lua
local packet, reason = wifi.receive(5)  -- Wait 5 seconds
if packet then
  print("From: " .. packet.from)
  print("Message: " .. textutils.serialize(packet.message))
else
  print("No message received: " .. (reason or "timeout"))
end
```

---

### `hasMessage()`

Check if there are any pending messages without waiting.

**Returns:**
- `has_message` (boolean): `true` if at least one message is waiting

**Example:**
```lua
while wifi.hasMessage() do
  local packet = wifi.receive(0)
  print("Got message from: " .. packet.from)
end
```

---

## Utility Functions

### `run()`

Start the bridge mode that accepts LAN clients and routes WAN traffic.

**Returns:**
- Never (runs indefinitely or until an error occurs)

**Usage:**
- Must be called on a computer directly attached to a router
- Must have a CC:Tweaked wireless modem in inventory or attached
- Blocks further code execution

**Example:**
```lua
-- Bridge computer script
local wifi = require("wifi")
print("Starting bridge...")
wifi.run()
-- Code here never executes
```

---

## Common Patterns

### Try connecting with fallback
```lua
local wifi = require("wifi")
local routers = wifi.listNearbyRouters()

for _, router in ipairs(routers) do
  local ok = wifi.connect(router.ssid, "password")
  if ok then
    print("Connected to " .. router.ssid)
    break
  end
end
```

### Persistent connection monitor
```lua
local wifi = require("wifi")

while true do
  local status = wifi.getStatus()
  if not status then
    print("Disconnected, reconnecting...")
    wifi.connect("SSID", "password")
  end
  sleep(5)
end
```

### Message handler loop
```lua
local wifi = require("wifi")

while true do
  local packet, reason = wifi.receive(1)
  if packet then
    local cmd = packet.message.command
    if cmd == "ping" then
      wifi.send(packet.from, { pong = true })
    end
  end
end
```

For more examples, see [Examples & Tutorials](Examples).
