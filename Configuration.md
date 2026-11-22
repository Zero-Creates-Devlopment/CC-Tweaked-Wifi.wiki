# Configuration Guide

Configure Wi-Fi Router behavior via server config files.

## Configuration Files

### Single-Player Worlds
```
world/serverconfig/wifi-common.toml
world/serverconfig/wifi-server.toml
```

### Multi-Player Servers
```
world/serverconfig/wifi-common.toml
world/serverconfig/wifi-server.toml
```

Create these files if they don't exist. They are generated on first run.

## Common Config (wifi-common.toml)

This file contains settings that affect gameplay balance and features.

### Router Discovery Range

```toml
# How far (in blocks) a router scans for nearby routers
# Default: 60
nearby_router_discovery_range = 60

# How often (in ticks) routers scan for nearby routers
# Default: 100 (5 seconds at 20 ticks/sec)
# Higher values = less frequent scanning = better performance
nearby_router_discovery_interval = 100
```

### LAN Settings

```toml
# Maximum number of clients that can connect to a single router's LAN
# Default: 20
max_lan_clients = 20

# IP address range for DHCP assignment (must end in .0)
# Default: "192.168.1.0"
lan_subnet = "192.168.1.0"

# Number of addresses reserved for the router itself and broadcasts
# (IPs outside this range are assigned to clients)
# Default: 1
reserved_addresses = 1
```

### Message Inbox

```toml
# How many messages each client's inbox can hold
# Default: 100
message_inbox_capacity = 100

# Message expiration time (in ticks)
# Default: 6000 (5 minutes at 20 ticks/sec)
# Prevents inbox from filling with old messages
message_expiration_ticks = 6000
```

### Domain Registry

```toml
# Maximum number of domain registrations per router
# Default: 500
max_domain_registrations = 500

# Domain cache TTL (time to live) in ticks
# How long before a domain record expires if not updated
# Default: 24000 (20 minutes)
domain_ttl_ticks = 24000
```

### WAN Settings

```toml
# Maximum number of WAN peer connections per router
# Default: 10
max_wan_peers = 10

# WAN message routing timeout (ticks)
# How long to wait for a WAN message to reach its destination
# Default: 1200 (60 seconds)
wan_message_timeout_ticks = 1200

# Whether WAN messages should be encrypted
# Default: true
# SECURITY: Disabling this exposes all WAN traffic in plaintext
wan_encryption_enabled = true
```

### Performance

```toml
# Whether to log network events (may impact performance)
# Default: false
debug_logging = false

# Update frequency for network statistics
# Default: 200 (10 seconds)
stats_update_interval = 200
```

## Server Config (wifi-server.toml)

Server-specific settings for multi-player worlds.

### Bridge Settings

```toml
# How often bridge computers scan for LAN clients (ticks)
# Default: 100 (5 seconds)
bridge_scan_interval = 100

# Maximum number of bridge computers per router
# Default: 1
# Note: Multiple bridges may cause unpredictable behavior
max_bridges_per_router = 1
```

### WAN Routing

```toml
# Whether to allow WAN links between routers
# Default: true
wan_enabled = true

# Whether routers in different dimensions can link over WAN
# Default: true
cross_dimension_wwan_enabled = true

# Encryption key rotation interval (ticks)
# After this many ticks, a new encryption key is generated
# Default: 72000 (60 minutes)
# Note: Old packets cannot be decrypted after rotation
encryption_key_rotation_interval = 72000
```

### Admin Features

```toml
# Whether admins can use /wifi commands
# Default: true
admin_commands_enabled = true

# Whether to log all messages (admin logging)
# PRIVACY WARNING: Logs all message content
# Default: false
log_all_messages = false
```

## Advanced Configuration

### Tuning for Large Networks

If you have many routers and computers:

```toml
# Increase router discovery range
nearby_router_discovery_range = 128

# Increase client limit per router
max_lan_clients = 50

# Increase domain registry size
max_domain_registrations = 1000

# Reduce scanning frequency for performance
nearby_router_discovery_interval = 200
bridge_scan_interval = 200

# Increase inbox capacity for high-traffic scenarios
message_inbox_capacity = 500

# Increase WAN peer connections
max_wan_peers = 20
```

### Tuning for Low-Power Servers

If running on a performance-limited machine:

```toml
# Decrease router discovery range
nearby_router_discovery_range = 30

# Reduce client limit per router
max_lan_clients = 10

# Reduce domain registry size
max_domain_registrations = 100

# Increase scanning frequency for better performance
nearby_router_discovery_interval = 300
bridge_scan_interval = 300

# Reduce inbox capacity
message_inbox_capacity = 50

# Reduce WAN peer connections
max_wan_peers = 5

# Reduce message TTL to free memory sooner
message_expiration_ticks = 3000
```

### Security-Hardened Configuration

For high-security servers:

```toml
# Shorter expiration times
message_expiration_ticks = 1200  # 60 seconds
domain_ttl_ticks = 6000          # 5 minutes

# Smaller registries and inboxes (limit attack surface)
max_domain_registrations = 100
message_inbox_capacity = 50
max_lan_clients = 10

# Shorter key rotation (reduce exposure if key is compromised)
encryption_key_rotation_interval = 3600  # 3 minutes

# Keep admin logging enabled for auditing
log_all_messages = true
admin_commands_enabled = true
```

## Configuration Validation

After editing config files:

1. Restart the server or world
2. Check the console for any error messages
3. Verify routers are still discoverable
4. Test a message send/receive

Invalid config values will cause the mod to use defaults and log a warning.

## Resetting to Defaults

Delete the config files:
```bash
rm world/serverconfig/wifi-*.toml
```

Restart the server—new default configs will be generated.

## Per-World Configuration

Each Minecraft world has its own config in `[world]/serverconfig/`.

To use different settings for different worlds, adjust their individual config files.

## Tips & Tricks

- **Reduce latency:** Increase `nearby_router_discovery_range` and `max_wan_peers`
- **Save memory:** Reduce `message_inbox_capacity` and `max_domain_registrations`
- **Debug issues:** Enable `debug_logging` to see network events in the console
- **Test quickly:** Reduce discovery intervals during development

For more information, see [Security](Security) considerations.
