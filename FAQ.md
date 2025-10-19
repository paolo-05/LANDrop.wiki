# FAQ - Frequently Asked Questions

## General Questions

### What is LANDrop?

LANDrop is a cross-platform file transfer tool that works entirely on your local network. Transfer files between your computer and any device with a web browser - no internet required.

### Do I need internet to use LANDrop?

No! LANDrop works on your local network (LAN). Both devices just need to be connected to the same Wi-Fi network.

### Is LANDrop free?

Yes, LANDrop is completely free and open source.

### What platforms does LANDrop support?

- **Desktop:** Windows, macOS, Linux
- **Mobile/Tablets:** Any device with a modern web browser
- **No app installation required** on receiving devices

## Connection Questions

### Both devices are on the same network but can't connect?

Try these steps:

1. Check firewall settings - ensure port 8080 (or your configured port) is allowed
2. Restart LANDrop application
3. Refresh the web browser
4. Try entering the IP address manually instead of scanning QR code
5. See [Common Issues](https://github.com/paolo-05/LANDrop/wiki/Common-Issues) for detailed troubleshooting

### Which port should I use?

The default port 8080 works for most users. Change it only if:

- You get a "port in use" error
- Your network administrator requires specific ports

Common alternatives: 8081, 8082, 8888, 9000

### Can I use LANDrop over the internet?

LANDrop is designed for local networks only. For internet file transfers, consider port forwarding (advanced) or use dedicated file sharing services.

## File Transfer Questions

### Is there a file size limit?

No! LANDrop supports files of any size. Large files are handled efficiently using WebRTC peer-to-peer transfer.

### How fast is LANDrop?

Transfer speed depends on your Wi-Fi:

- **Typical speeds:** 10-50 MB/s on modern Wi-Fi
- **WebRTC mode:** Near maximum Wi-Fi speed
- **HTTP mode:** Slightly slower but still fast

### Can I transfer folders?

Not directly. Select all files within a folder to transfer them. They'll arrive as individual files in the upload folder.

### Why do my uploads fail partway through?

Common causes:

- Device went to sleep
- Wi-Fi connection dropped
- Browser tab closed
- LANDrop app closed on computer

Keep both devices active and connected during transfer.

## Security Questions

### Is LANDrop secure?

Yes! Your files:

- Never leave your local network
- Aren't sent to any external servers
- Aren't uploaded to the cloud
- Stay completely private on your LAN

### Can others access my files?

Only if:

1. They're on your same Wi-Fi network
2. They know your server URL
3. You have downloads enabled (for shared folder only)

Your entire computer is NOT accessible - only the configured shared folder.

### Should I use LANDrop on public Wi-Fi?

Not recommended. Public Wi-Fi networks may allow others to see your LANDrop server. Use on trusted, private networks only.

## Feature Questions

### What's the difference between Upload and Shared folders?

- **Upload Folder:** Where files sent TO you are saved
- **Shared Folder:** Files FROM your computer that others can download

Think of it as "inbox" vs "outbox".

### How do I add files for others to download?

Two methods:

1. In desktop app: Click **"Select Files to Share"** button
2. Manually: Copy files into your Shared Folder

### Why can't I see the "Browse & Download" tab?

You need to enable bidirectional transfers:

1. Open **Settings**
2. Enable **"Enable bidirectional transfers (downloads)"**
3. Click **Save**
4. Refresh your browser

### Do I need to keep LANDrop running?

Yes, LANDrop must be running on your computer for others to connect and transfer files.

## Technical Questions

### What's WebRTC?

WebRTC is a peer-to-peer connection technology that:

- Connects devices directly (computer ↔ phone)
- Bypasses the server for faster transfers
- Works automatically when possible

You don't need to configure anything - it just works!

### Where are my files stored?

Files are stored in your configured folders:

- **Uploads:** Default is `./uploads` in LANDrop directory
- **Shared:** Default is `./shared` in LANDrop directory

Change these in [Settings](https://github.com/paolo-05/LANDrop/wiki/Settings-Guide).

### Can I run multiple instances?

Not on the same port. If you need multiple instances, each must use a different port number.

### Does LANDrop work on mobile data/hotspot?

Yes! If you create a hotspot from your phone, your computer can connect to it and run LANDrop. Other devices then connect to the same hotspot.

## Troubleshooting Questions

### My QR code won't scan?

- Ensure good lighting on the QR code
- Hold camera steady
- Try entering URL manually instead
- Check if camera app has QR scanner enabled

### I see "Connection refused" error?

This means:

- LANDrop isn't running on the computer
- Firewall is blocking the connection
- Wrong IP address or port
- Devices aren't on same network

See [Common Issues](https://github.com/paolo-05/LANDrop/wiki/Common-Issues) for solutions.

### Files upload but don't appear?

Check:

- **Upload folder location** in Settings
- Click **"Open Uploads Folder"** to verify location
- Check if files were renamed due to conflicts

### Browser says "Not secure"?

This is normal! LANDrop uses `http://` (not `https://`) on local network. Since traffic stays on your LAN, this is safe. Browsers show a warning for all HTTP sites.

## Updates Questions

### How do I update LANDrop?

1. Enable **"Check for updates automatically"** in Settings (recommended)
2. Or manually: Click **"Check for Updates"** button
3. Follow prompts to download and install new version

### Will updating reset my settings?

No, your settings are preserved across updates.

## Still Have Questions?

- Check [Common Issues](https://github.com/paolo-05/LANDrop/wiki/Common-Issues) for troubleshooting
- Visit the [official website](https://landrop.bianchessipaolo.works)
- Report bugs on [GitHub](https://github.com/paolo-05/LANDrop/issues)
- Review other wiki pages for detailed guides

---

**Related:** [Quick Start Guide](https://github.com/paolo-05/LANDrop/wiki/Quick-Start-Guide) | [Common Issues](https://github.com/paolo-05/LANDrop/wiki/Common-Issues) | [Security](https://github.com/paolo-05/LANDrop/wiki/Security)
