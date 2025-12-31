
# Jessibuca Video Player Demo

A video player demo project based on Jessibuca, supporting multiple decoding methods, suitable for real-time video streaming scenarios.

---

## 📋 Table of Contents

- [Quick Start](#quick-start)
- [Main Features](#main-features)
- [Project Structure](#project-structure)
- [Usage Guide](#usage-guide)
- [Decoding Methods](#decoding-methods)
- [FAQ](#faq)

---

## 🚀 Quick Start

### Method 1: Using VSCode Live Server (Recommended)

1. **Install VSCode** and [Live Server Extension](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer)

2. **Open Project Folder**
   - VSCode → File → Open Folder → Select `dist` folder

3. **Start Live Server**
   - Open `demo.html` file
   - Click **"Go Live"** button in the bottom right corner

   ![Go Live Button](./GoLive.png)

4. **Access Project**
   - Browser will automatically open `http://127.0.0.1:5500/demo.html`

---

### Method 2: Using Python HTTP Server

1. **Open Terminal** and navigate to project directory
   ```bash
   cd /Users/mettax/Downloads/dist
   ```

2. **Start Server**
   ```bash
   python3 -m http.server 8000
   ```

3. **Access Project**
   - Open browser and visit `http://localhost:8000/demo.html`

4. **Stop Server**: Press `Ctrl + C`

---

## ✨ Main Features

| Feature | Description |
|---------|-------------|
| 🎬 **Video Playback** | Support H.264/H.265 video streams |
| 🔄 **Decoding Method Switch** | Wasm / MediaSource / WebCodecs |
| ⏯️ **Playback Control** | Play/Pause/Stop |
| 📊 **Performance Monitor** | Real-time display of network speed and performance info |
| 🖼️ **Screenshot** | One-click save current frame |
| 📺 **Fullscreen** | Support fullscreen mode |

---

## 📁 Project Structure

```
dist/
├── decoder.js          # JavaScript decoder
├── decoder.wasm        # WebAssembly decoder
├── demo.html           # Demo page (main entry)
├── jessibuca.js        # Jessibuca core library
├── jessibuca.d.ts      # TypeScript type definitions
└── README.md           # Project documentation
```

---

## 📖 Usage Guide

### Basic Operations

1. **Play Video**
   - Enter video stream URL in the input box
   - Click **"Play"** button

2. **Switch Decoding Method**
   - Click decoding method dropdown menu
   - Select Wasm / MediaSource / WebCodecs
   - System will automatically stop and recreate the player

3. **Stop Playback**
   - Click **"Destroy"** button

### Advanced Features

- **Screenshot**: Click screenshot button to save current frame
- **Fullscreen**: Click fullscreen button to enter fullscreen mode
- **Volume Control**: Use volume slider to adjust volume

---

## 🔧 Decoding Methods

| Decoding Method | Advantages | Disadvantages | Use Case |
|----------------|-----------|---------------|----------|
| **Wasm** | Good compatibility | Average performance | Older browsers |
| **MediaSource** | Good performance | Average compatibility | Modern browsers |
| **WebCodecs** | Best performance | Poor compatibility | Latest browsers |

### Selection Recommendations

- **Recommended: MediaSource** - Balanced performance and compatibility
- **Performance Priority**: Use WebCodecs (requires latest browser)
- **Compatibility Priority**: Use Wasm

---

## ❓ FAQ

### Q1: Video cannot play?

**Possible causes and solutions:**
- URL format error → Check if URL is correct
- Network issues → Check network connection
- Browser not supported → Use latest Chrome/Edge/Firefox

### Q2: Decoding method switch failed?

**Solutions:**
- Refresh page and retry
- Try other decoding methods

### Q3: Performance issues?

**Optimization suggestions:**
- Lower video resolution
- Use better performance decoding method (WebCodecs)
- Close other resource-intensive programs

### Q4: Live Server cannot start?

**Solutions:**
- Check if port is occupied
- Try using Python HTTP server
- Restart VSCode

### Q5: Python server port conflict?

**Solutions:**
- Use other port: `python3 -m http.server 8001`
- Stop program occupying port 8000

---

## 📊 Comparison of Two Startup Methods

| Feature | Live Server | Python HTTP |
|---------|-------------|-------------|
| **Installation** | VSCode + Extension | Python only |
| **Auto Refresh** | ✅ | ❌ |
| **Dev Experience** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ |
| **Use Case** | Development & Debugging | Quick Preview |

---

## 🔗 Related Links

- [Jessibuca Official Documentation](https://github.com/Nagisaww/jessibuca)
- [Live Server Extension](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer)
- [Python HTTP Documentation](https://docs.python.org/3/library/http.server.html)

---

## 💡 Tech Stack

- **Frontend**: HTML5, CSS3, JavaScript
- **Player**: Jessibuca
- **Decoding**: WebAssembly, MediaSource API, WebCodecs API

---

**Enjoy using!** 🎉
