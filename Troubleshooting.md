# Troubleshooting Guide

Solutions for common Wi-Fi Router issues.

## Connection Issues

### "wifi module not found" Error

**Problem:** `lua: wifi: not found`

**Solutions:**
1. Verify CC:Tweaked is installed
   - Check mod list in-game
   - Verify `cc-tweaked-*.jar` is in the `mods` folder

2. Restart the game and launcher
   - Game cache might be stale
   - Close launcher completely and reopen

3. Verify the mod file is not corrupted
   - Re-download the mod file
   - Check file size is > 40KB

4. Use `help` in a Lua terminal to verify ComputerCraft is loaded
   - `help` should display CC:Tweaked help text
   - If not, CC:Tweaked is not loaded

### No Nearby Routers Found

**Problem:** `wifi.listNearbyRouters()` returns empty table

**Solutions:**
1. Verify the router has a bridge computer attached
   - Bridge computer must run `wifi.run()`
   - Check the router's terminal for the bridge status

2. Verify you're in range
   - Default discovery range: 60 blocks
   - Check [Configuration](Configuration) for the range setting
   - Move closer to the router

3. Verify the client has a wireless modem
   - Attach a wireless modem to your computer
   - Or use a Turtle with an integrated modem

4. Restart the bridge computer
   - Stop the bridge (`Ctrl+T` on the bridge terminal)
   - Run `wifi.run()` again on the bridge

5. Check server logs for errors
   - Look in console for `wifi` or `WifiRouter` messages
   - May indicate the mod failed to load or crashed

### Cannot Connect to Router

**Problem:** `wifi.connect("SSID", "password")` returns `false, reason`

**Common reasons:**

#### `"Router not found"`
- Router's SSID is not in range or not discovered
- Verify the SSID is correct (case-sensitive)
- Check the router's discovery range (see [Configuration](Configuration))

#### `"Wrong password"`
- Password is incorrect
- SSID and password are case-sensitive
- Ask the router admin for the correct credentials

#### `"Router full"`
- Maximum clients connected to this router
- Ask the router admin to increase `max_lan_clients` in config
- Or connect to a different router

#### `"Already connected"`
- Computer is already connected to a router
- Run `wifi.disconnect()` first, then reconnect

### Wireless Client Keeps Disconnecting

**Problem:** Client connects but loses connection after a while

**Solutions:**
1. Verify the bridge computer is still running
   - Check the bridge terminal—it should be running `wifi.run()`
   - If it crashed or stopped, restart it

2. Verify the bridge computer has power
   - Red/orange icon = no power
   - Attach a generator or battery

3. Verify the wireless modem has line-of-sight to the router
   - Move the wireless modem closer to the router
   - Check for obstacles (walls, water, etc.)
   - Increase modem range (CC:Tweaked config)

4. Check if the router is still powered
   - Router blocks that lose power may disconnect clients
   - Restart the router's power supply

5. Verify server stability
   - Check server logs for crashes or lag spikes
   - Look for "WifiRouter" error messages
   - Restart the server if necessary

## Domain Issues

### "Domain already registered" Error

**Problem:** `wifi.registerDomain()` fails with "already registered"

**Solutions:**
1. Check if another computer has this domain
   - Ask other players if they registered it
   - Use `wifi.getDomainRecords()` to see all registered domains

2. Use a different domain name
   - Domains must be unique across all linked routers
   - Try `"storage.yourname"` instead of just `"storage"`

3. If you own the domain and it won't re-register
   - Restart the computer and retry
   - Restart the router and retry
   - Check if the domain expired (see [Configuration](Configuration) for `domain_ttl_ticks`)

### Cannot Send Message to Domain

**Problem:** `wifi.send(domain, message)` fails with "Target not found"

**Solutions:**
1. Verify the domain exists
   - Use `wifi.getDomainRecords()` to check
   - Ask the target computer to re-register their domain

2. Verify target is on a linked router
   - Target must be on the same router or a WAN-connected router
   - Use `wifi.send("192.168.1.5", message)` with IP address if domain fails

3. Verify routers are still linked
   - Restart the bridge computers
   - Check router discovery status

4. Verify target is still connected
   - Target computer may have crashed or disconnected
   - Ask target to reconnect

### Message Delivery Fails

**Problem:** Message is sent but receiver never gets it

**Solutions:**
1. Verify receiver is listening
   - Receiver must call `wifi.receive()` within timeout
   - If receiver is not waiting, messages expire and are lost

2. Check inbox capacity
   - Receiver's inbox may be full
   - Ask admin to increase `message_inbox_capacity` in config
   - Try sending again in a few seconds

3. Verify network connectivity
   - Try sending to the same computer first (self-test)
   - Try sending to an IP address instead of domain

4. Check server logs for errors
   - Look for dropped messages or routing errors
   - May indicate a network stability issue

## Performance Issues

### High Latency or Lag

**Problem:** Game is slow when routers are running

**Solutions:**
1. Reduce discovery frequency
   - In config: increase `nearby_router_discovery_interval`
   - Default is 100 ticks; try 200 or 300

2. Reduce discovery range
   - In config: decrease `nearby_router_discovery_range`
   - Smaller range = fewer routers to scan

3. Reduce number of computers connected
   - Limit `max_lan_clients` in config
   - Have some computers disconnect temporarily

4. Enable fewer WAN links
   - Routers should not link to every other router
   - Manually configure WAN links instead of auto-discovery

5. Check server resources
   - Look at CPU usage in server console
   - Increase allocated RAM if running low (`-Xmx2G` or higher)

### Bridge Computer Crashes

**Problem:** Bridge computer running `wifi.run()` crashes or freezes

**Solutions:**
1. Check for Lua errors
   - Terminal should show error messages
   - Take a screenshot and report the error

2. Verify bridge computer has enough resources
   - Increase computer RAM (if using a mod)
   - Check if other programs are running on the bridge

3. Try a different computer
   - Some computer mods have compatibility issues
   - Use a standard ComputerCraft computer instead

4. Check server logs
   - Look for `java.lang.OutOfMemoryError` or stack traces
   - May indicate a Java-side bug in the mod

5. Report the issue
   - If crash persists, report it on GitHub with the full error message

## Configuration Issues

### "Failed to load config" Error

**Problem:** Mod doesn't load; config file has errors

**Solutions:**
1. Check config file syntax
   - Open `world/serverconfig/wifi-common.toml` in a text editor
   - Look for syntax errors (missing quotes, brackets, etc.)
   - TOML format is strict—must follow exact syntax

2. Reset config to defaults
   - Delete `world/serverconfig/wifi-*.toml` files
   - Restart server—new default configs will be generated

3. Verify file encoding
   - Save as UTF-8 (not UTF-16 or ASCII)
   - Use a proper text editor (not Word)

4. Check for conflicting settings
   - Values must be within valid ranges
   - E.g., `max_lan_clients` must be > 0

5. Restart the server after editing
   - Config is only read at startup
   - Changes require a server restart

## Advanced Troubleshooting

### Enable Debug Logging

In `world/serverconfig/wifi-common.toml`, add:
```toml
debug_logging = true
```

Then restart the server. Debug output will appear in the console.

### Check Router Status with `/wifi` Command

If admin commands are enabled, use:
```
/wifi status              # List all routers and their status
/wifi domain list         # List all registered domains
/wifi debug on            # Enable debug output
```

### Collect Information for Bug Reports

If you need to report a bug:
1. Enable debug logging (see above)
2. Reproduce the issue
3. Save the server log
4. Take screenshots of error messages
5. Note the mod versions (Minecraft, NeoForge, Wi-Fi Router, CC:Tweaked)
6. Report on [GitHub Issues](https://github.com/Zero-Creates-Devlopment/CC-Tweaked-Wifi/issues)

## Still Stuck?

1. Check the [API Reference](API-Reference) for function details
2. Review [Quick Start](Quick-Start) examples
3. Read [Security](Security) if the issue involves encryption/authentication
4. Search closed GitHub issues for similar problems
5. Open a new GitHub issue with detailed information

Remember: Include error messages, mod versions, and steps to reproduce the issue!
