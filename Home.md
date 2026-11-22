# Wi-Fi Router Wiki

Welcome to the **Wi-Fi Router** wiki! This is a NeoForge mod for Minecraft 26.3 that adds configurable Wi-Fi-style networking to ComputerCraft worlds.

## 📚 Table of Contents

- [Home](Home) (this page)
- [Installation](Installation)
- [Quick Start Guide](Quick-Start)
- [API Reference](API-Reference)
- [Configuration](Configuration)
- [Security Considerations](Security)
- [Examples & Tutorials](Examples)
- [Troubleshooting](Troubleshooting)

## 🎯 Overview

The Wi-Fi Router mod allows you to create in-game networks with the following features:

- **Routers** create separate LANs with DHCP-assigned IP addresses
- **Domain names** map to individual computers for easy addressing
- **WAN routing** connects routers across dimensions using `dimension.x.y.z` addresses
- **Message passing** between connected computers via the `wifi` Lua module
- **Wireless and wired connections** using CC:Tweaked modems
- **Automatic encryption** for WAN data (AES-256-GCM)

## 🚀 Getting Started

1. **Install** the mod and CC:Tweaked (see [Installation](Installation))
2. **Craft a Router** and place it in your world
3. **Attach a bridge computer** to configure the router
4. **Connect wireless clients** using CC:Tweaked modems
5. **Use the `wifi` module** to interact with the network (see [Quick Start](Quick-Start))

## 📋 Requirements

| Component | Version |
|-----------|---------|
| Minecraft | 26.3 |
| NeoForge | 26.3.0.115+ |
| CC:Tweaked | 1.121.0+ |
| Java | 25+ |

## 🔗 Core Concepts

### Router
A craftable block that acts as a network access point. Each router has its own LAN and can bridge to other routers via WAN.

### Bridge Computer
A computer attached to a router that runs `wifi.run()` to enable wireless client connections and WAN links.

### LAN (Local Area Network)
Computers connected directly to the same router. They receive DHCP-assigned IP addresses and can communicate via the domain system.

### WAN (Wide Area Network)
Connections between routers across the world, allowing routers to discover each other and bridge their domain records.

### Domain
A named address that maps to a specific computer. Used for targeting messages without knowing the IP address.

## 📖 Documentation Structure

- **[Installation](Installation)** - How to install and set up the mod
- **[Quick Start](Quick-Start)** - 5-minute tutorial to get your first network running
- **[API Reference](API-Reference)** - Complete `wifi` module function documentation
- **[Configuration](Configuration)** - Server config options and customization
- **[Security](Security)** - Encryption, privacy, and security model details
- **[Examples](Examples)** - Code examples and use cases
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions

## 💡 Tips

- Routers must have a bridge computer attached for wireless clients to connect
- Use unique domain names across linked routers to avoid conflicts
- WAN encryption uses a random in-memory key that changes on server restart
- Wireless modems are required for air connections; no GPS network needed

## 🤝 Contributing

Found a bug? Have a feature request? Visit the [GitHub repository](https://github.com/Zero-Creates-Devlopment/CC-Tweaked-Wifi) to report issues or contribute.

## 📝 Version

Current version: **2.0.1**  
Minecraft: **26.3**  
NeoForge: **26.3.0.115+**
