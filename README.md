# TFShare — Offline Wi-Fi Direct File Sharing & HTTP Proxy Hotspot for Android

**TFShare** is a lightweight Android utility that turns your phone into both a **wireless local file server** and a **mobile internet HTTP proxy hotspot** over Wi-Fi Direct—no cables, external routers, or companion apps required on receiving devices.

[⬇️ **Download Latest APK (v3.0)**](https://github.com/Amarjeet22022/Tf-share/releases/latest)

---

## Key Features

- **Offline Browser-Based Web Drive (`http://192.168.49.1:8082`):** Share your phone's storage over local Wi-Fi. Any connected Android, Windows, iOS, or Linux device can open Chrome or any browser to browse, download, upload, rename, or delete files without installing an app.
- **One-Tap Read-Only Mode:** Protect your storage when sharing with guests—keep **Read-only mode** ON so others can only view and download files, or turn it OFF to allow full uploads, renaming, and deletion.
- **Share Mobile Data via Local HTTP Proxy (`192.168.49.1:8080`):** Broadcast a Wi-Fi Direct hotspot with a built-in HTTP proxy to share your cellular internet connection reliably across nearby devices.
- **Dual-Band Wi-Fi Direct Support (`2.4 GHz` & `5 GHz`):** Switch between `5 GHz` for maximum file transfer speed and `2.4 GHz` for wider compatibility with older phones and laptops.
- **Instant Connection with QR Code & One-Tap Copy:** Display a scannable QR code or copy your Web Drive URL in one tap for fast pairing.
- **Reliable Background Persistence:** Built-in shortcuts for **Allow background**, **Autostart**, and **Full storage** (`MANAGE_EXTERNAL_STORAGE`) keep transfers and proxy sessions active without OS interruption.

---

## How to Use TFShare

### 1. Share Files Offline (Host-Only Web Drive)
1. Open **TFShare** on your host Android phone and grant **Full storage** and **Allow background** permissions.
2. Start sharing and connect the receiving device (phone or PC) to your TFShare Wi-Fi Direct network (check **Wi-Fi Direct** settings if your device lists `DIRECT-` networks separately, or switch the band to `2.4 GHz`).
3. Choose your permission level:
   - **Read-only mode ON:** Receivers can browse and download files only.
   - **Read-only mode OFF:** Receivers can also upload, rename, and delete files.
4. On the receiving device, open **Chrome** (or any web browser) and go to:
   ```text
   http://192.168.49.1:8082
   ```

### 2. Share Mobile Internet Over Wi-Fi Proxy
1. Tap **Start Sharing** in TFShare to launch the Wi-Fi Direct group and local HTTP proxy.
2. Connect the second device to the displayed **Hotspot Name** and **Password**.
3. Open the Wi-Fi network settings on the connected device, set **Proxy** to **Manual**, and enter:
   - **Proxy hostname:** `192.168.49.1`
   - **Proxy port:** `8080`
4. Save the Wi-Fi settings and browse normally using the host phone's mobile data.

---

## Troubleshooting Connection Issues
- **Network not visible on the other phone:** Open TFShare settings (`Edit name, password, host, port, band`), switch **Band** from `5 GHz` to `2.4 GHz`, keep the other phone's Wi-Fi screen open, and rescan.
- **Some Android devices only show `DIRECT-` networks:** Open **Settings → Wi-Fi → Wi-Fi preferences / Wi-Fi Direct** on the receiving phone to connect directly.
- **Transfers stop when screen turns off:** Tap **Allow background** and **Autostart** inside the **Keep It Running** panel to prevent battery optimization from killing the local server.

---

## Tags & Topics
`android` `apk` `wifi-direct` `offline-file-sharing` `http-proxy` `file-server` `p2p-file-share` `browser-file-transfer` `tethering` `local-network`