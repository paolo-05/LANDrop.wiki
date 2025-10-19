# Security

Understanding LANDrop's security model and how your files stay safe.

## 🔒 Security Overview

**Core Principle:** LANDrop is designed for **trusted local networks** only.

### What This Means

✅ **Safe on:** Home Wi-Fi, office networks with trusted colleagues
❌ **Avoid on:** Public Wi-Fi, coffee shop networks, untrusted environments

## Network Security

### Local Network Only

- **No internet required** - all transfers stay on your LAN
- Traffic never leaves your local network
- No data sent to external servers
- No accounts, no cloud storage, no tracking

### HTTP vs HTTPS

**LANDrop uses HTTP** (not HTTPS) because:

1. **Local traffic is already protected** by your Wi-Fi encryption
2. **No need for SSL certificates** on LAN
3. **Faster transfers** without encryption overhead
4. **Standard for LAN tools** (printer interfaces, router admin, etc.)

**Important:** Browsers show "Not Secure" warning - this is **safe to ignore** on your local network.

### Wi-Fi Protection

Your network security relies on:

- **WPA2/WPA3 encryption** on your router
- **Strong Wi-Fi password** - change default router password!
- **Network isolation** - keep untrusted devices off your network

## File Transfer Security

### WebRTC (Peer-to-Peer)

When possible, LANDrop uses **WebRTC** for direct device-to-device transfer:

- **End-to-end direct connection** between devices
- Files never stored on intermediate server
- **Encrypted in transit** by WebRTC protocol
- Faster than HTTP method

### HTTP Fallback

If WebRTC fails, LANDrop uses **HTTP server**:

- Files temporarily stored on recipient's computer
- **No permanent storage** - deleted after download
- Only accessible to devices on same network
- Server runs only while LANDrop is open

### What's Protected

✅ **Files are protected from:**

- Internet/external access
- Devices not on your network
- Unauthorized downloads (requires knowing URL)

❌ **Files are NOT protected from:**

- Others on the same Wi-Fi network (they can access if they know the URL)
- Malware on your own computer
- Physical access to your device

## Access Control

### No Authentication

LANDrop has **no login/password system** because:

- Designed for **trusted networks** only
- Assumes all devices on network are friendly
- Keeps interface simple and fast

### URL-Based Access

Security through obscurity:

- **Requires knowing** exact IP address and port
- Not listed in search engines
- No public directory of LANDrop instances
- **Still**, assume anyone on network can discover it

### Shared Folder Permissions

Download feature (bidirectional):

- Only shares **one folder** you explicitly choose
- **Cannot access** files outside shared folder
- Path traversal attacks are blocked
- Users can only download, not delete/modify

### Hidden Files

LANDrop automatically:

- **Filters out** `.DS_Store` (macOS metadata)
- **Doesn't show** hidden files (starting with `.`)
- **Protects** system files from accidental sharing

## Best Practices

### ✅ Safe Usage

1. **Use on trusted networks only** (home, office with trusted colleagues)
2. **Close LANDrop** when not actively transferring
3. **Don't share sensitive files** on public/untrusted networks
4. **Secure your Wi-Fi** with strong WPA2/WPA3 password
5. **Keep LANDrop updated** to latest version
6. **Review shared folder** - ensure nothing sensitive is included

### ❌ Avoid

1. **Public Wi-Fi** - coffee shops, airports, hotels
2. **Guest networks** - often have isolation anyway
3. **Leaving LANDrop running 24/7** - only run when needed
4. **Sharing system folders** - stick to Documents/Downloads
5. **Mixing work/personal** networks without IT approval

## Threat Model

### What LANDrop Protects Against

✅ **Internet attackers** - not accessible from outside LAN
✅ **Casual snooping** - requires technical knowledge to find
✅ **Accidental exposure** - only shares what you choose

### What LANDrop Doesn't Protect Against

❌ **Network-level attackers** - someone on your Wi-Fi can intercept
❌ **Malicious files** - LANDrop transfers whatever you send (no virus scan)
❌ **Compromised devices** - if sender's device has malware

### Your Responsibility

- **Vet your network** - know who's connected to your Wi-Fi
- **Scan files** - use antivirus on received files if unsure of source
- **Physical security** - lock your computer when away
- **Network security** - secure your Wi-Fi router properly

## Privacy

### No Tracking

LANDrop **never collects:**

- Your files or file names
- Transfer history
- IP addresses or device info
- Analytics or usage data
- Personal information

### Open Source

- **Full code transparency** - review on [GitHub](https://github.com/paolo-05/LANDrop)
- **Community audited** - anyone can verify security claims
- **No hidden features** - what you see is what you get

### Local Storage Only

- **All preferences stored locally** on your device
- **No cloud sync** - settings don't leave your computer
- **No telemetry** - no "phone home" functionality

## Technical Details

### Port Security

- **Default port 8080** - common but not privileged
- **Customizable** - change if concerned about port scanning
- **Firewall friendly** - can be blocked when not in use

### File System Security

- **Upload folder permissions** - respects OS file permissions
- **Shared folder isolation** - cannot escape directory
- **No execution** - LANDrop doesn't run transferred files

### Code Security

- **Written in Go** - memory-safe language
- **Minimal dependencies** - reduces attack surface
- **Regular updates** - security patches released promptly

## Compliance & Legal

### Data Residency

- **All data stays local** - never leaves your premises
- **GDPR friendly** - no data processing or storage externally
- **No third parties** - no data shared with anyone

### Use Cases

**Appropriate for:**

- Personal file sharing at home
- Office collaboration (approved by IT)
- Creative work file exchange
- Quick device-to-device transfers

**May not be appropriate for:**

- Highly sensitive documents (consider encrypted alternatives)
- Regulated industries without security audit
- Environments requiring audit trails
- Networks with strict compliance requirements

## Reporting Security Issues

Found a vulnerability?

**Please report responsibly:**

1. **Do NOT** open public GitHub issue
2. **Email** project maintainer privately
3. **Include** details to reproduce
4. **Allow time** for patch before disclosure

**We will:**

- Respond promptly
- Credit you in fix announcement (if desired)
- Release patch ASAP
- Notify users to update

---

## Summary

✅ **Safe when used on trusted networks**
✅ **No data leaves your LAN**
✅ **Privacy-respecting - no tracking**
✅ **Open source - fully auditable**

⚠️ **Not designed for untrusted/public networks**
⚠️ **No built-in authentication**
⚠️ **Assumes friendly network environment**

**Bottom line:** LANDrop is secure for its intended use case - quick file transfers on your home or trusted office network. For maximum security, use it only when needed, on trusted networks, with people you trust.

---

**Related:** [Common Issues](https://github.com/paolo-05/LANDrop/wiki/Common-Issues) | [FAQ](https://github.com/paolo-05/LANDrop/wiki/FAQ)
