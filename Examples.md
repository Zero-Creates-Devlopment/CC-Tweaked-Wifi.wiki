# Examples & Tutorials

Code examples and common use cases for Wi-Fi Router.

## Basic Examples

### Simple Chat System

Create a multi-computer chat using domains:

**Server (Chat Hub):**
```lua
local wifi = require("wifi")

-- Connect to network
wifi.connect("MyNetwork", "password123")
print("Connected. IP: " .. wifi.getIP())
assert(wifi.registerDomain("chat.hub"))

-- Message handler
while true do
  local packet = wifi.receive(1)
  if packet then
    local name = packet.message.name
    local text = packet.message.text
    print("[" .. name .. "] " .. text)
    
    -- Broadcast to all listeners
    local records = wifi.getDomainRecords()
    for domain in pairs(records) do
      if domain ~= "chat.hub" then
        wifi.send(domain, {
          type = "chat",
          name = name,
          text = text
        })
      end
    end
  end
end
```

**Client (Chat Participant):**
```lua
local wifi = require("wifi")
local name = arg[1] or "Player"

-- Connect and register
wifi.connect("MyNetwork", "password123")
print("Connected. IP: " .. wifi.getIP())
assert(wifi.registerDomain("client." .. name))

-- Send and receive loop
local function send_message(text)
  wifi.send("chat.hub", {
    name = name,
    text = text
  })
end

while true do
  print("> ", "")
  local input = read()
  if input:sub(1, 1) ~= "/" then
    send_message(input)
  else
    print("Command: " .. input)
  end
  
  -- Check for incoming messages
  while wifi.hasMessage() do
    local packet = wifi.receive(0)
    if packet.message.type == "chat" then
      print("[" .. packet.message.name .. "] " .. packet.message.text)
    end
  end
end
```

---

### Remote Control System

Control distant computers over the network:

**Control Center:**
```lua
local wifi = require("wifi")

wifi.connect("MyNetwork", "password123")
print("Connected to network")
assert(wifi.registerDomain("control.center"))

local devices = {}

-- Discover connected devices
function discover_devices()
  print("Discovering devices...")
  local routers = wifi.listNearbyRouters()
  for _, router in ipairs(routers) do
    wifi.send("192.168.1.2", { command = "ping" })
  end
end

-- Send command to device
function send_command(device_id, command)
  print("Sending " .. command .. " to device " .. device_id)
  wifi.send("device." .. device_id, {
    command = command,
    timestamp = os.time()
  })
end

-- Wait for responses
while true do
  local packet = wifi.receive(1)
  if packet then
    print("Response from " .. packet.from .. ": " .. textutils.serialize(packet.message))
  end
end
```

**Remote Device:**
```lua
local wifi = require("wifi")
local device_id = "miner_1"

wifi.connect("MyNetwork", "password123")
print("Device " .. device_id .. " online. IP: " .. wifi.getIP())
assert(wifi.registerDomain("device." .. device_id))

-- Command handler
while true do
  local packet = wifi.receive(1)
  if packet then
    local cmd = packet.message.command
    
    if cmd == "start" then
      print("Starting work...")
      -- Do actual work here
      
    elseif cmd == "stop" then
      print("Stopping...")
      
    elseif cmd == "status" then
      wifi.send(packet.from, {
        status = "running",
        progress = 42
      })
    end
  end
end
```

---

## Intermediate Examples

### Storage Network with Inventory Sync

Manage multiple storage systems on a network:

```lua
local wifi = require("wifi")

-- Connect
wifi.connect("MyNetwork", "password123")
local id = "storage.main"
assert(wifi.registerDomain(id))

local inventory = {}

-- Scan connected chests
function scan_inventory()
  for name in pairs(peripheral.getNames()) do
    local side = name
    if peripheral.getType(side) == "chest" then
      local chest = peripheral.wrap(side)
      local chest_id = side
      
      inventory[chest_id] = {}
      for slot = 1, chest.size() do
        local item = chest.getItemDetail(slot)
        if item then
          inventory[chest_id][slot] = {
            name = item.name,
            count = item.count
          }
        end
      end
    end
  end
  
  print("Inventory scanned: " .. textutils.serialize(inventory))
end

-- Handle queries
function handle_query(packet)
  if packet.message.query == "list" then
    return { inventory = inventory }
    
  elseif packet.message.query == "find" then
    local item_name = packet.message.item
    for chest_id, items in pairs(inventory) do
      for slot, item in pairs(items) do
        if item.name == item_name then
          return {
            found = true,
            chest = chest_id,
            slot = slot,
            count = item.count
          }
        end
      end
    end
    return { found = false }
    
  end
end

-- Main loop
while true do
  scan_inventory()
  
  local packet = wifi.receive(5)
  if packet then
    local response = handle_query(packet)
    wifi.send(packet.from, response)
  end
end
```

---

## Advanced Examples

### Mesh Network with Automatic Routing

Create a network that routes messages automatically:

```lua
local wifi = require("wifi")

-- Connect
wifi.connect("MyNetwork", "password123")
local node_id = "mesh." .. tostring(os.computerID())
assert(wifi.registerDomain(node_id))

local routing_table = {}
local message_cache = {}

-- Build routing table from domain records
function update_routing()
  routing_table = {}
  local records = wifi.getDomainRecords()
  
  for domain, ip in pairs(records) do
    if domain ~= node_id then
      routing_table[domain] = ip
    end
  end
  
  print("Routing table: " .. textutils.serialize(routing_table))
end

-- Send message with retry logic
function send_with_retry(target, message, retries)
  retries = retries or 3
  
  for attempt = 1, retries do
    local ok = wifi.send(target, message)
    if ok then
      return true
    end
    
    print("Send failed, retrying (" .. attempt .. "/" .. retries .. ")")
    sleep(1)
  end
  
  return false
end

-- Main router loop
while true do
  update_routing()
  
  -- Process incoming messages
  while wifi.hasMessage() do
    local packet = wifi.receive(0)
    local msg = packet.message
    
    if msg.destination == node_id then
      -- Message for us
      print("Message from " .. packet.from .. ": " .. textutils.serialize(msg.payload))
      
    else
      -- Forward the message
      print("Forwarding message to " .. msg.destination)
      if routing_table[msg.destination] then
        send_with_retry(msg.destination, msg)
      end
    end
  end
  
  sleep(0.1)
end
```

---

### Persistent Configuration Server

Store and retrieve configs across the network:

```lua
local wifi = require("wifi")

wifi.connect("MyNetwork", "password123")
assert(wifi.registerDomain("config.server"))

-- Load configs from disk
local configs = {}
local config_file = "/config_data"

function load_configs()
  if fs.exists(config_file) then
    local file = fs.open(config_file, "r")
    local data = file.readAll()
    file.close()
    configs = textutils.unserialize(data)
  end
end

function save_configs()
  local file = fs.open(config_file, "w")
  file.write(textutils.serialize(configs))
  file.close()
end

function handle_request(packet)
  local req = packet.message
  
  if req.action == "get" then
    return { value = configs[req.key] or nil }
    
  elseif req.action == "set" then
    configs[req.key] = req.value
    save_configs()
    return { success = true }
    
  elseif req.action == "delete" then
    configs[req.key] = nil
    save_configs()
    return { success = true }
    
  elseif req.action == "list" then
    local keys = {}
    for k in pairs(configs) do table.insert(keys, k) end
    return { keys = keys }
  end
end

-- Main loop
load_configs()

while true do
  local packet = wifi.receive(5)
  if packet then
    local response = handle_request(packet)
    wifi.send(packet.from, response)
  end
end
```

---

## Performance Tips

### Message Batching

Instead of sending one message per update, batch multiple updates:

```lua
-- Bad: Sends 10 messages per second
for i = 1, 10 do
  local sensor_value = readSensor()
  wifi.send("hub", { value = sensor_value })
  sleep(0.1)
end

-- Good: Sends 1 message per second
local values = {}
for i = 1, 10 do
  table.insert(values, readSensor())
  sleep(0.1)
end
wifi.send("hub", { values = values })
```

### Domain Caching

Cache domain-to-IP mappings to reduce lookups:

```lua
local domain_cache = {}

function send_to_domain(domain, message)
  if not domain_cache[domain] then
    local records = wifi.getDomainRecords()
    domain_cache[domain] = records[domain]
  end
  
  if domain_cache[domain] then
    return wifi.send(domain_cache[domain], message)
  else
    return wifi.send(domain, message)  -- Fallback
  end
end
```

### Non-Blocking Receive

Check for messages without blocking:

```lua
function process_messages()
  local count = 0
  while wifi.hasMessage() and count < 10 do
    local packet = wifi.receive(0)
    -- Handle packet...
    count = count + 1
  end
  return count
end

-- In main loop
while true do
  process_messages()
  
  -- Do other work
  updateGUI()
  checkSensors()
  
  sleep(0.05)  -- Don't waste CPU
end
```

---

## Debugging

### Network Monitor

Watch all network traffic (useful for debugging):

```lua
local wifi = require("wifi")

wifi.connect("MyNetwork", "password123")

print("Monitoring network traffic...")

while true do
  if wifi.hasMessage() then
    local packet = wifi.receive(0)
    print("[" .. os.time() .. "] From: " .. packet.from)
    print("  Message: " .. textutils.serialize(packet.message))
    print()
  end
  sleep(0.1)
end
```

### Connection Tester

Test network connectivity:

```lua
local wifi = require("wifi")

-- Try to connect
local ok, err = wifi.connect("MyNetwork", "password123")
if not ok then
  error("Connection failed: " .. err)
end

print("Connected! IP: " .. wifi.getIP())

-- Ping nearby routers
local routers = wifi.listNearbyRouters()
print("Found " .. #routers .. " routers:")
for i, router in ipairs(routers) do
  print("  " .. i .. ": " .. router.ssid .. " (signal: " .. router.signal .. "%)")
end

-- Register domain
local ok, err = wifi.registerDomain("test")
print("Domain registration: " .. (ok and "OK" or err))

-- Send test message
local ok, err = wifi.send("test", { test = "hello" })
print("Test message: " .. (ok and "OK" or err))
```

---

For more information, see the [API Reference](API-Reference) and [Quick Start](Quick-Start).
