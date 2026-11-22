# Security Considerations

Understanding the security model of Wi-Fi Router.

## Encryption

### WAN Encryption

**What is encrypted:**
- Messages sent between routers over WAN connections
- Domain registration announcements
- IP assignments and DHCP information

**Encryption method:**
- **Algorithm:** AES-256-GCM (Advanced Encryption Standard, 256-bit key, Galois/Counter Mode)
- **Key:** Randomly generated per server session and stored in-memory only
- **Authentication:** Messages are authenticated and cannot be forged

**What happens after server restart:**
- A new random key is generated
- Old packets (even if captured) cannot be decrypted
- Routers automatically synchronize with the new key

### LAN Encryption

**Wireless LAN traffic is NOT encrypted:**
- Messages between wireless clients and routers are sent in plaintext
- An observer with a wireless modem can see:
  - LAN IP addresses
  - Domain names
  - Approximate message size
  - Message frequency/timing

**Wired LAN traffic is also NOT encrypted:**
- Rednet cables transmit messages in plaintext
- Modular modems transmit messages in plaintext

**Recommendation:** If you need privacy for LAN messages, use an external encryption scheme in your Lua code.

## Authentication

### WAN Link Proof
- Routers exchange a proof-of-WAN-connectivity message
- The proof uses a **publicly known algorithm** and is **not cryptographically secure**
- It's designed to prevent accidental loops, not malicious spoofing
- A skilled player could forge WAN links

### No User Authentication
- Wi-Fi Router does NOT provide user authentication
- Any computer with a wireless modem in range can discover routers
- Any computer can attempt to connect if it knows the SSID and password
- Passwords are **single-word shared secrets**, not cryptographic credentials

## Privacy

### What's Visible

An observer (player/admin) can see:

1. **Wireless range:** Discovers SSID, signal strength, client count
2. **LAN traffic:** Domain names, IP assignments, message timing
3. **WAN traffic:** Domain announcements (from router discovery and advertising)
4. **Configuration:** Which routers are linked, dimensions they're in

An observer **cannot** see (without sniffing packet content):
- Actual message data (on WAN)
- Passwords (not transmitted, only used for client auth check)
- Internal router state/routing tables

### Server Admin Visibility

Server admins can:
- Enable debug logging to see all network events
- Enable message logging to record all message content
- Access `/wifi` admin commands (if enabled in config)
- Monitor performance and statistics

**Privacy note:** Admins should inform players that message logging is enabled if it is.

## Threat Model

### Threat: Unauthorized Message Access

**On WAN:**
- ✅ **Protected** by AES-256-GCM encryption
- ✅ **Protected** by in-memory key rotation on server restart

**On LAN (Wireless):**
- ❌ **NOT protected** by Wi-Fi Router
- Use external encryption if needed (e.g., encrypt message table before sending)

**On LAN (Wired):**
- ❌ **NOT protected** by Wi-Fi Router
- Rednet/modular modem cables are not encrypted

### Threat: Unauthorized Network Access

**Protection:**
- ✅ SSID and password required to connect
- ✅ Passwords are verified before allowing client connection
- ❌ Passwords are **not cryptographic secrets**—they are plaintext shared secrets

**Risk:** A determined attacker with access to your computer can:
- Read the SSID from router discovery
- Brute-force passwords
- Spoof WAN link proofs

### Threat: Router Impersonation

**On LAN:**
- ❌ **NOT protected** - Wireless modems cannot authenticate routers
- An attacker with a wireless modem could broadcast a fake router with the same SSID
- Clients might connect to the fake router instead (depending on signal strength)

**On WAN:**
- ✅ **Partially protected** - Routers exchange proof-of-connectivity
- Proof is not cryptographically secure but prevents accidental loops

### Threat: Domain Hijacking

- ❌ **NOT protected** - No domain authentication
- If two computers register the same domain on linked routers, behavior is undefined
- Messages may be delivered to the wrong computer
- Recommendation: Use unique domain names and document which computers use which domains

## Security Best Practices

### For Single-Player / Trusted Networks
- Use simple passwords (security is optional)
- Wireless LAN traffic is acceptable (you're the only observer)
- Domain hijacking unlikely (only you manage computers)

### For Multiplayer / Untrusted Networks

1. **Use strong SSID/password pairs**
   - Change defaults from the installation
   - Use unique SSIDs per router (makes brute-forcing harder)

2. **Encrypt sensitive LAN messages in Lua:**
   ```lua
   local wifi = require("wifi")
   local function send_encrypted(target, plaintext)
     -- Use an external encryption library like CBCB or similar
     local ciphertext = encrypt(plaintext, shared_key)
     return wifi.send(target, { encrypted = ciphertext })
   end
   ```

3. **Document domain registrations**
   - Keep a central list of which computers own which domains
   - Prevent accidental conflicts and hijacking
   - Train players not to register others' domains

4. **Monitor WAN links**
   - Admins should periodically verify which routers are linked
   - Use `/wifi status` or logs to detect unexpected links
   - Isolate routers if unauthorized WAN connections appear

5. **Rotate server keys frequently**
   - Set `encryption_key_rotation_interval` to a low value (e.g., 1 hour)
   - Limits exposure if WAN traffic is somehow captured
   - Restart the server or change the config key to trigger rotation

6. **Enable admin logging**
   - Set `log_all_messages = true` in server config
   - Regularly audit logs for suspicious activity
   - WARNING: Logs will contain all message content and can be very large

7. **Limit router discovery range**
   - Set `nearby_router_discovery_range` to the minimum needed
   - Prevents routers from discovering unintended peer routers

## Known Limitations

1. **No cryptographic authentication** - Passwords are shared secrets, not credentials
2. **No user accounts** - Computers cannot authenticate users
3. **LAN messages are cleartext** - Wireless and wired LAN traffic is unencrypted
4. **WAN proof is weak** - Not resistant to determined attackers
5. **Domain records are broadcast** - Domain names and IPs are visible during discovery
6. **No message integrity checks on LAN** - Messages can be tampered with (on wired connections)

## Security Roadmap

Future versions may add:
- Asymmetric encryption for domain registration
- Per-domain access controls
- Cryptographic authentication for WAN links
- LAN encryption options (opt-in)
- Message signing for integrity verification

## Questions?

If you find a security issue, please report it privately to the mod author before disclosing it publicly.

For more information, see the [Configuration](Configuration) guide for encryption and logging options.
