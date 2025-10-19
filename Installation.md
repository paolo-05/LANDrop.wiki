# Installation

Download and install LANDrop on your device.

## 📥 Download

Get the latest version from the [GitHub Releases page](https://github.com/paolo-05/LANDrop/releases).

### Choose Your Version

**Windows:**

- `landrop-windows-x64-*.exe` - Intel/AMD 64-bit (most PCs)
- `landrop-windows-arm64-*.exe` - ARM64 (Surface Pro X, etc.)

**macOS:**

- `landrop-macos-*.dmg` or `.app` - Universal binary (Intel & Apple Silicon)

**Linux:**

- `landrop-linux-amd64` - Intel/AMD 64-bit
- `landrop-linux-arm64` - ARM 64-bit (Raspberry Pi 4, etc.)
- AppImage, deb, or rpm available

## Windows Installation

### Standard Installation

1. **Download** `landrop-windows-x64-*.exe`
2. **Double-click** the downloaded file
3. **Windows SmartScreen** may appear:
   - Click "More info"
   - Click "Run anyway"
4. **Follow installer** prompts (Next → Install → Finish)
5. **Launch** from Start Menu or Desktop shortcut

### Portable Version

- No installation required
- Just download and run the `.exe`
- Stores settings in same folder

### Firewall Setup

**Windows may ask for firewall permission:**

1. **Allow access** when prompted
2. **Check both** "Private networks" and "Public networks" (if you use both)
3. If blocked later:
   - Settings → Windows Security → Firewall
   - Allow app through firewall
   - Find LANDrop and enable

## macOS Installation

### From DMG

1. **Download** `landrop-macos-*.dmg`
2. **Open** the DMG file
3. **Drag** LANDrop icon to Applications folder
4. **Eject** the DMG
5. **Launch** from Applications folder or Spotlight

### First Launch

**macOS Gatekeeper warning:**

1. **Right-click** (or Ctrl+click) LANDrop icon
2. Click **"Open"**
3. Click **"Open"** again in dialog
4. Future launches will work normally

**Or via System Settings:**

- System Settings → Privacy & Security
- Scroll down to "Security" section
- Click "Open Anyway" next to LANDrop message

### Firewall Permission

If macOS firewall is enabled:

1. System Settings → Network → Firewall
2. Click "Options"
3. Find LANDrop
4. Set to "Allow incoming connections"

## Linux Installation

### AppImage (Easiest)

1. **Download** `landrop-linux-*.AppImage`
2. **Make executable:**

   ```bash
   chmod +x landrop-linux-*.AppImage
   ```

3. **Run:**

   ```bash
   ./landrop-linux-*.AppImage
   ```

**Optional - Add to menu:**

Install AppImageLauncher for automatic menu integration.

### Debian/Ubuntu (.deb)

```bash
sudo dpkg -i landrop-*.deb
sudo apt-get install -f  # Fix dependencies if needed
```

**Launch:**

```bash
landrop
```

Or find in Applications menu.

### Fedora/RHEL (.rpm)

```bash
sudo rpm -i landrop-*.rpm
```

Or:

```bash
sudo dnf install landrop-*.rpm
```

### Build from Source

**Requirements:**

- Go 1.21 or later
- Fyne dependencies

**Steps:**

```bash
git clone https://github.com/paolo-05/LANDrop.git
cd LANDrop
go build -o landrop .
./landrop
```

**Install dependencies (if needed):**

```bash
# Debian/Ubuntu
sudo apt-get install golang gcc libgl1-mesa-dev xorg-dev

# Fedora
sudo dnf install golang gcc libXcursor-devel libXrandr-devel mesa-libGL-devel libXi-devel libXinerama-devel libXxf86vm-devel

# Arch
sudo pacman -S go gcc libxcursor libxrandr libxinerama libxi libxfixes libxxf86vm mesa
```

## Verify Installation

After installation:

1. **Launch LANDrop**
2. You should see main window with QR code
3. **First-time setup wizard** will appear (or skip)
4. **Note the URL** shown in the window
5. **Test:** Open that URL in browser on same device

If you see the upload page, installation succeeded! ✅

## Update LANDrop

### Automatic Update Check

LANDrop checks for updates on startup (if enabled in settings).

**When update available:**

1. Notification appears
2. Click to view release page
3. Download and install new version
4. Overwrites old version

### Manual Update

1. Visit [Releases page](https://github.com/paolo-05/LANDrop/releases)
2. Download latest version
3. Install over existing version
4. Settings and preferences are preserved

## Uninstall

### Windows

**Standard method:**

1. Settings → Apps → Apps & features
2. Find "LANDrop"
3. Click → Uninstall

**Or via Control Panel:**

- Programs → Uninstall a program
- Select LANDrop → Uninstall

### macOS

1. Open Applications folder
2. Drag LANDrop to Trash
3. Empty Trash

**Remove preferences (optional):**

```bash
rm -rf ~/Library/Preferences/com.paolo.landrop.plist
```

### Linux

**DEB package:**

```bash
sudo apt-get remove landrop
```

**RPM package:**

```bash
sudo dnf remove landrop
# or
sudo rpm -e landrop
```

**AppImage:**

Just delete the `.AppImage` file.

**Remove preferences (optional):**

```bash
rm -rf ~/.config/landrop
```

## Troubleshooting Installation

### Windows: "Can't Install" or "Access Denied"

**Try:**

- Run installer as Administrator (right-click → "Run as administrator")
- Disable antivirus temporarily
- Check disk space (need ~50MB free)

### macOS: "App is Damaged" or "Can't Be Opened"

**Fix:**

```bash
xattr -cr /Applications/LANDrop.app
```

Or:

- Re-download (file may be corrupted)
- Use Safari instead of Chrome (better DMG support)

### Linux: "Permission Denied"

**Fix:**

```bash
chmod +x landrop-linux-*.AppImage
```

Or for binary:

```bash
chmod +x landrop
```

### Linux: Missing Dependencies

**Install Fyne dependencies:**

```bash
# Debian/Ubuntu
sudo apt-get install libgl1-mesa-dev xorg-dev

# Fedora
sudo dnf install libXcursor-devel libXrandr-devel libXinerama-devel libXi-devel mesa-libGL-devel

# Arch
sudo pacman -S libxcursor libxrandr libxinerama libxi mesa
```

### App Won't Launch

**Check:**

1. **System requirements** met (64-bit OS recommended)
2. **Graphics drivers** updated
3. **Run from terminal** to see error messages:
   - Windows: Open cmd → drag .exe into window → Enter
   - macOS/Linux: `./LANDrop` or `/Applications/LANDrop.app/Contents/MacOS/LANDrop`
4. **Antivirus** not blocking
5. **Previous instance** not already running

## System Requirements

### Minimum

- **OS:** Windows 10, macOS 10.13, Ubuntu 18.04 (or equivalent)
- **RAM:** 100MB
- **Disk:** 50MB free space
- **Network:** Wi-Fi or Ethernet connection

### Recommended

- **OS:** Latest version
- **RAM:** 200MB+ (for large file transfers)
- **Network:** 5GHz Wi-Fi or Gigabit Ethernet for best speeds

## Next Steps

After installing:

1. **Read:** [First-Time Setup](https://github.com/paolo-05/LANDrop/wiki/First-Time-Setup)
2. **Quick Start:** [Upload Files](https://github.com/paolo-05/LANDrop/wiki/Upload-Files)
3. **Enable downloads:** [Settings Guide](https://github.com/paolo-05/LANDrop/wiki/Settings-Guide)

---

**Need help?** Check [Common Issues](https://github.com/paolo-05/LANDrop/wiki/Common-Issues) or [FAQ](https://github.com/paolo-05/LANDrop/wiki/FAQ)
