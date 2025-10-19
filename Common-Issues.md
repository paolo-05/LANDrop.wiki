# Common Issues

Quick solutions to frequently encountered problems.

## Connection Issues

### "Unable to connect" / "Connection refused"

**Cause:** LANDrop isn't running or firewall is blocking

**Solutions:**

1. Ensure LANDrop desktop app is running
2. Check both devices are on the same Wi-Fi network
3. Disable firewall temporarily to test (macOS/Windows)
4. Allow port 8080 (or your configured port) through firewall
5. Try restarting LANDrop

### QR Code Won't Scan

**Solutions:**

1. Ensure good lighting on the QR code display
2. Hold camera steady and closer/farther
3. Use manual URL entry instead
4. Check camera permissions in phone settings
5. Try a different QR scanner app

### Connection Drops During Transfer

**Causes:** Device sleep, Wi-Fi issues

**Solutions:**

1. Keep devices from sleeping during transfer
2. Move closer to Wi-Fi router
3. Disable power saving modes temporarily
4. Close bandwidth-heavy apps
5. Restart your Wi-Fi router if problems persist

## Upload/Download Issues

### Upload Fails or Hangs

**Try this:**

1. Refresh the browser page
2. Check Wi-Fi connection stability
3. Try smaller files first to test
4. Disable VPN if active
5. Try a different browser
6. Check available disk space on computer

### Can't See Uploaded Files

**Check:**

1. Click **"Open Uploads Folder"** to see location
2. Verify upload folder path in Settings
3. Check if files were renamed (conflict resolution)
4. Look for notification that shows file location
5. Search computer for filename

### Downloads Don't Start

**Ensure:**

1. Bidirectional transfers are enabled in Settings
2. Files exist in shared folder
3. Browser allows downloads (check settings)
4. You have write permission in downloads folder
5. Try right-click → "Save As" if button doesn't work

### "Browse & Download" Tab Missing

**Fix:**

1. Open LANDrop Settings
2. Enable "Enable bidirectional transfers (downloads)"
3. Click Save
4. Refresh browser page
5. Restart LANDrop if still missing

## Performance Issues

### Slow Transfer Speeds

**Optimize:**

1. Move devices closer to Wi-Fi router
2. Close other apps using network
3. Use 5GHz Wi-Fi band if available (faster than 2.4GHz)
4. Pause other downloads/uploads
5. Check if WebRTC is connecting (should be automatic)
6. Restart Wi-Fi router

### LANDrop App Crashes

**Steps:**

1. Update to latest version
2. Restart your computer
3. Check system requirements
4. Free up disk space
5. Report bug on GitHub with crash logs

### High CPU/Memory Usage

**Normal when:**

- Large file transfers in progress
- Multiple simultaneous transfers

**If excessive:**

1. Close and restart LANDrop
2. Check for system malware
3. Update to latest version
4. Report issue if persistent

## Configuration Issues

### Port Already in Use

**Error:** "Address already in use" or "Port 8080 is busy"

**Solutions:**

1. Change port in Settings (try 8081, 8082, 8888, 9000)
2. Find what's using the port:
   - macOS/Linux: `lsof -i :8080`
   - Windows: `netstat -ano | findstr :8080`
3. Close the conflicting application
4. Restart LANDrop

### Can't Change Settings

**Try:**

1. Close all LANDrop windows
2. Restart LANDrop with admin/sudo privileges
3. Check folder permissions
4. Delete preferences file and reconfigure (see [Settings Guide](https://github.com/paolo-05/LANDrop/wiki/Settings-Guide))

### Settings Keep Resetting

**This shouldn't happen!**

1. Check preferences file permissions
2. Ensure LANDrop has write access
3. Report as bug with details
4. Temporary workaround: Note settings and reapply after restart

## Browser Issues

### "Not Secure" Warning

**This is normal!** LANDrop uses HTTP on local network, which is safe since traffic doesn't leave your LAN. You can safely ignore this warning.

**To proceed:**

- Chrome: Click "Advanced" → "Proceed"
- Safari: Click "Show Details" → "Visit this website"
- Firefox: Click "Advanced" → "Accept Risk"

### Web Interface Not Loading

**Check:**

1. URL is typed correctly (include `http://`)
2. IP address hasn't changed (check LANDrop for current URL)
3. LANDrop is running
4. Try different browser
5. Clear browser cache
6. Try private/incognito window

### JavaScript Errors in Console

**Usually fixable by:**

1. Refresh the page
2. Clear browser cache
3. Update browser to latest version
4. Try different browser
5. Restart LANDrop

## Network Issues

### IP Address Keeps Changing

**Why:** DHCP assigns new IPs after router restart or lease expiration

**Solutions:**

1. **Best:** Configure static IP in router settings for your computer
2. **Alternative:** Note new IP each time and use that
3. **Workaround:** Use mDNS/Bonjour if supported (`.local` addresses)

### Can't Connect from Specific Device

**Troubleshoot:**

1. Ensure device is on same Wi-Fi network (not guest network)
2. Check if device has network isolation enabled
3. Try from different device to isolate problem
4. Restart problematic device
5. Check if VPN is interfering

## Mobile-Specific Issues

### Files Download to Unknown Location

**Find them:**

- iOS: Files app → Downloads folder
- Android: Downloads folder or Files app
- Check browser's download settings

### Camera Permissions Denied

**Fix:**

1. Go to phone Settings → Apps → Browser → Permissions
2. Enable Camera permission
3. Refresh LANDrop page
4. Try scanning QR code again

## Still Having Issues?

### Get More Help

1. **Check logs:** Look for error messages in LANDrop window
2. **Test basics:** Try simplest scenario (one small file)
3. **Update:** Ensure latest LANDrop version
4. **Report:** [GitHub Issues](https://github.com/paolo-05/LANDrop/issues) with:
   - Operating system and version
   - Browser and version
   - LANDrop version
   - Exact error message
   - Steps to reproduce

### Emergency Workaround

If LANDrop isn't working, alternatives:

- USB cable transfer
- Email (for small files)
- Cloud services (Dropbox, Google Drive)
- Bluetooth file transfer

---

**Related:** [FAQ](https://github.com/paolo-05/LANDrop/wiki/FAQ) | [Settings Guide](https://github.com/paolo-05/LANDrop/wiki/Settings-Guide)
