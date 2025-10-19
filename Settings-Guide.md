# Settings Guide

Configure LANDrop to match your needs and workflow.

## Accessing Settings

1. Open LANDrop desktop application
2. Click the **⚙️ Settings** button
3. Modify any settings
4. Click **Save** to apply changes

## Server Configuration

### HTTP Port

**What it is:** The port number LANDrop's server listens on

**Default:** 8080

**When to change:**

- If port 8080 is already in use by another application
- If your network requires specific ports
- For security reasons (using non-standard ports)

**Valid range:** 1-65535 (ports 8000-9000 recommended for local servers)

**After changing:** The server URL will update immediately

## Upload Settings

### Upload Folder

**What it is:** Where files sent to your computer are saved

**Default:** `./uploads` (in LANDrop's installation directory)

**Recommended:** Choose an easy-to-find location like:

- `~/Downloads/LANDrop`
- `~/Documents/LANDrop Uploads`
- A dedicated external drive

**How to change:**

1. Click **"Choose Upload Folder"**
2. Select or create a folder
3. Click **Save**

## Download Settings

### Enable Bidirectional Transfers

**What it does:** Allows other devices to browse and download files from you

**Default:** Enabled

**When to disable:**

- If you only want to receive files
- For additional security
- To prevent accidental sharing

### Shared Folder

**What it is:** The folder other devices can browse and download from

**Default:** `./shared` (in LANDrop's installation directory)

**Important:** Only files in this specific folder are accessible to others

**Security note:** Never share folders containing sensitive documents

## Notifications

### Show Upload Notifications

**What it does:** Desktop notification when files are uploaded

**Default:** Enabled

**Shows:**

- Number of files received
- File names
- Link to open upload folder

**When to disable:** If notifications are distracting during presentations or focused work

### Automatically Open Uploaded Files

**What it does:** Opens received files immediately after upload

**Default:** Enabled

**Use case:** Convenient for images, documents you're waiting for

**Disable if:** You receive many files or want to review before opening

## Updates

### Check for Updates Automatically

**What it does:** Checks for new LANDrop versions on startup

**Default:** Enabled

**Benefits:**

- Stay current with latest features
- Get security updates
- Bug fixes automatically

**Manual check:** Click **"🔄 Check for Updates"** button anytime

## Help

### Restart Setup Wizard

**What it does:** Shows the initial setup wizard again

**Use cases:**

- Review all configuration options
- Reset to recommended settings
- Learn about features you haven't explored
- Troubleshooting configuration issues

**Your settings:** Current settings are used as defaults in the wizard

## Quick Settings Tips

💡 **Test after changes** - Transfer a file to ensure everything works  
💡 **Use absolute paths** - Avoid relative paths like `../folder`  
💡 **Backup settings** - Note your configuration before major changes  
💡 **Restart if needed** - Some changes require restarting LANDrop

## Recommended Configurations

### Basic User (Receive Only)

- Port: 8080
- Upload folder: `~/Downloads/LANDrop`
- Downloads: Disabled
- Notifications: Enabled

### Power User (Full Sharing)

- Port: 8080
- Upload folder: `~/LANDrop/Uploads`
- Shared folder: `~/LANDrop/Shared`
- Downloads: Enabled
- All notifications: Enabled

### Secure Setup

- Port: Non-standard (e.g., 8123)
- Upload folder: Dedicated location
- Downloads: Disabled or limited shared folder
- Review uploads before opening (Auto-open: Disabled)

## Troubleshooting Settings

**Port conflicts?**

- Try ports: 8081, 8082, 8888, 9000
- Check what's using your port: `lsof -i :8080` (macOS/Linux)

**Folder access errors?**

- Ensure LANDrop has permission to read/write
- Don't use system folders
- Avoid network drives (can be slow)

**Settings not saving?**

- Check file permissions
- Try running LANDrop as administrator (Windows)
- Restart the application

**Settings reset after update?**

- This shouldn't happen - report as a bug
- Use "Restart Setup Wizard" to reconfigure

## Advanced

### Configuration Storage

Settings are stored in your system's preference location:

- **macOS:** `~/Library/Preferences/com.paolo-05.LANDrop.plist`
- **Linux:** `~/.config/fyne/com.paolo-05.LANDrop.pref`
- **Windows:** `%APPDATA%\fyne\com.paolo-05.LANDrop.pref`

### Resetting All Settings

To start fresh:

1. Close LANDrop
2. Delete the preferences file (see above)
3. Restart LANDrop
4. Setup wizard will appear

---

**Related:** [First Time Setup](https://github.com/paolo-05/LANDrop/wiki/First-Time-Setup) | [Security](https://github.com/paolo-05/LANDrop/wiki/Security)
