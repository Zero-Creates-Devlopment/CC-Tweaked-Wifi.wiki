# Quick Start Guide

Get your first Wi-Fi network running in 5 minutes!

## Step 1: Craft a Router

The router is a craftable block. Recipe:
- **9 Copper Ingots** arranged in a 3×3 square

Place the router anywhere in your world.

## Step 2: Configure the Router

Attach a **Computer** (not a Turtle) directly to the side of the router and open a terminal:

```lua
local wifi = require("wifi")
assert(wifi.configureWifi("MyNetwork", "password123"))
print("Router configured!")
```

This sets the SSID to `MyNetwork` and password to `password123`. Change these to whatever you want.

## Step 3: Set Up a Bridge Computer

A bridge computer must remain attached to the router to enable wireless connections and WAN links. It runs the `wifi.run()` function:

```lua
local wifi = require("wifi")
print("Bridge starting...")
wifi.run()
```

This runs indefinitely. If the computer is rebooted or breaks, wireless clients will disconnect.

**Important:** Use a **separate computer** for the bridge—don't use the same computer you used to configure the router.

## Step 4: Connect a Wireless Client

Place a **Computer with a Wireless Modem** anywhere within range (default: 60+ blocks, depending on CC:Tweaked modem range).

```lua
local wifi = require("wifi")

-- List nearby routers
local routers = wifi.listNearbyRouters()
print("Found " .. #routers .. " router(s)")
for i, router in ipairs(routers) do
  print("  " .. i .. ": SSID=" .. router.ssid)
end

-- Connect to the network
local connected, reason = wifi.connect("MyNetwork", "password123")
if not connected then
  error("Connection failed: " .. reason)
end

print("Connected! IP: " .. wifi.getIP())
```

## Step 5: Register a Domain (Optional)

Domains let you send messages by name instead of IP. Register one on your client:

```lua
local wifi = require("wifi")
local ok, reason = wifi.registerDomain("storage")
if ok then
  print("Domain 'storage' registered!")
else
  error("Failed to register domain: " .. reason)
end
```

## Step 6: Send a Message

From another connected computer, send a message to your domain:

```lua
local wifi = require("wifi")
local ok, reason = wifi.send("storage", { message = "Hello!" })
if ok then
  print("Message sent!")
else
  print("Failed: " .. reason)
end
```

## Step 7: Receive a Message

On the first computer, listen for incoming messages:

```lua
local wifi = require("wifi")

local packet, reason = wifi.receive(5)  -- Wait up to 5 seconds
if packet then
  print("Got message:", packet.message)
  print("From:", packet.from)
else
  print("No message: " .. (reason or "timeout"))
end
```

## Common Tasks

### Check Your Network Status
```lua
local wifi = require("wifi")
local status = wifi.getStatus()
print("IP: " .. status.ip)
print("SSID: " .. status.ssid)
print("Connected: " .. tostring(status.connected))
```

### List All Known Domains
```lua
local wifi = require("wifi")
local records = wifi.getDomainRecords()
for domain, ip in pairs(records) do
  print(domain .. " -> " .. ip)
end
```

### Change Router Credentials
Attach a computer to the router (breaking the bridge connection temporarily):

```lua
local wifi = require("wifi")
assert(wifi.configureWifi("NewSSID", "newpassword"))
```

**Note:** This disconnects all LAN clients. They must reconnect with the new password.

### Disconnect from the Network
```lua
local wifi = require("wifi")
wifi.disconnect()
```

## Troubleshooting

### "wifi module not found"
- Make sure CC:Tweaked is installed
- Make sure the computer has a wireless modem
- Restart the game and try again

### "Cannot connect to router"
- Check the SSID and password are correct
- Verify the bridge computer is still attached to the router
- Check if you're within range (default: 60+ blocks)
- Look at the bridge computer terminal—there may be an error message

### "Domain already registered"
- Domain names must be unique across all linked routers
- Choose a different domain name, or link fewer routers together

### No nearby routers found
- Make sure the router has a bridge computer attached
- Check the router's discovery range in the [Configuration](Configuration)
- Restart the bridge computer (`wifi.run()`)

## Next Steps

- Read the [API Reference](API-Reference) for all available functions
- Check the [Examples](Examples) page for more complex use cases
- Configure server settings in [Configuration](Configuration)
- Learn about [Security](Security) and encryption

Happy networking! 🚀
