# Upload Files

Send files from any device (phone, tablet, laptop) to your computer running LANDrop.

## How It Works

1. Open the LANDrop web interface in your browser
2. Stay on the **"Upload Files"** tab (default view)
3. Select or drag & drop files
4. Click **Upload** button
5. Files are transferred and saved to your configured upload folder

## Upload Methods

### Method 1: File Picker

1. Click **"Select files"** button
2. Choose one or multiple files
3. Selected files appear in the list
4. Click **"Upload"** to start transfer

### Method 2: Drag & Drop

1. Open your file explorer/finder
2. Drag files into the upload area
3. Drop them when the area highlights
4. Files are automatically added to the list
5. Click **"Upload"** to start transfer

## Transfer Technology

LANDrop uses **two methods** for transfers:

### WebRTC (Default)

- **Peer-to-peer** connection between devices
- **Faster** for large files
- **More efficient** - doesn't go through server
- Works automatically when possible

### HTTP Fallback

- Used when WebRTC isn't available
- Still fast on local networks
- More compatible with older browsers

## Upload Status

During upload, you'll see:

- Progress bar showing completion percentage
- File names being uploaded
- Transfer speed
- Success/error messages

## Where Files Go

Uploaded files are saved to your **Upload Folder**:

- Default location: `./uploads`
- Configurable in [Settings](https://github.com/paolo-05/LANDrop/wiki/Settings-Guide)
- Access by clicking **"Open Uploads Folder"** in the desktop app

## File Management

### Removing Files Before Upload

- Click the **×** button next to a file name
- This removes it from the upload queue
- The file is also deleted from the server if already transferred

### After Upload

- Files remain in your upload folder
- Manage them through your operating system
- Or use the **"Open Uploads Folder"** button

## Features

✅ **Multiple Files** - Upload many files at once  
✅ **Any Size** - No file size limits  
✅ **Any Type** - All file formats supported  
✅ **Background Transfer** - Files upload silently when selected  
✅ **Conflict Handling** - Duplicate files are renamed automatically

## Tips

💡 **Keep the browser tab open** during upload  
💡 **Stay on the same network** as the computer  
💡 **Large files?** WebRTC is automatically used for better performance

## Notifications

If enabled in settings:

- Desktop notification when upload completes
- Shows number of files received
- Option to automatically open uploaded files

## Troubleshooting

**Upload fails?**

- Ensure both devices are on the same network
- Check firewall isn't blocking the connection
- Try refreshing the web page
- See [Common Issues](https://github.com/paolo-05/LANDrop/wiki/Common-Issues) for more help

**Slow uploads?**

- WebRTC should activate automatically for speed
- Check your Wi-Fi signal strength
- Close other applications using network bandwidth

---

**Related:** [Download Files](https://github.com/paolo-05/LANDrop/wiki/Download-Files) | [Settings Guide](https://github.com/paolo-05/LANDrop/wiki/Settings-Guide)
