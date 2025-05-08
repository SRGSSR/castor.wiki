# Google Cast Demo Setup

This guide walks you through setting up a demo environment to stream and record Google Cast sessions, featuring a Cast receiver alongside Android and Apple sender devices.

## 📦 Required Hardware

- **Google Cast receiver** (Chromecast, Cast-enabled display, etc.) and an **HDMI cable**.
- **Video capture device** (e.g., an HDMI to USB-C video capture dongle).
- **Apple device** (iPhone/iPad) connected via **USB cable**.
- **Android device** (preferably with a USB cable for stability).

## 💾 Required Software

- **[OBS Studio](https://obsproject.com/)** — free and open-source software for video recording and live streaming.

  - Install and enable [**Virtual Camera** support](https://obsproject.com/kb/virtual-camera-guide).
- **[Vysor](https://www.vysor.io/)** — screen mirroring software for Android devices.

  - Requires a license for advanced features like high-quality mirroring.
  - Install its [camera plugin for OBS integration](https://github.com/koush/vysor.io/wiki/Vysor-and-Video-Broadcasting-(Open-Broadcast-Studio)).

## 🔌 Hardware Setup

1. Connect the **Google Cast receiver** to your **video capture device** via HDMI and the **video capture** device to your computer.
2. Connect the **Apple device** to your computer with a **USB cable**.
3. Connect the **Android device** to your computer (preferably via **USB**) for a stable connection.

## 🎛️ OBS Scene Configuration

1. Add a **Video Capture Device** source to display the **Google Cast receiver's video feed**.
2. Add another **Video Capture Device** source for the **Apple device screen**.
3. Add the **Android device** to your OBS scene using a [dedicated Media Source](https://github.com/koush/vysor.io/wiki/Vysor-and-Video-Broadcasting-(Open-Broadcast-Studio)) that connects to the Vysor camera plugin.

## ✅ Notes

- Adjust the streaming and recording resolution in OBS settings to optimize performance and maintain visual clarity.
- Ensure OBS Virtual Camera is running if you're sending the combined scene to other apps (like Zoom, Teams, or Meet).
- Test latency and alignment between capture devices for the best demo experience.
- Vysor and OBS plugins may require permissions or driver installations on first use.
