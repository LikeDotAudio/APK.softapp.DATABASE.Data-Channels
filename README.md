# Data Channels Router (`DATABASE.Data-Channels`)

> **Type**: `web` Softapp Launcher Manifest Entry  
> **Target App Route**: `APK:Softapps/Scanalyzer.Like.audio/Web_Front/dist/index.html?solo=1#/devices`

---

## 📌 Architectural Purpose & Role

This directory serves as a **Softapp Launcher & Manifest Declaration** for the APK.audio WebPortal launcher.

### Why this directory contains no standalone executable source code:
- **UI & Frontend Implementation**: Built directly within the consolidated Single-Page Application (SPA) frontend in [`Scanalyzer.Like.audio`](../Scanalyzer.Like.audio/Web_Front) and loaded via deep-link routes (e.g. `APK:Softapps/Scanalyzer.Like.audio/Web_Front/dist/index.html?solo=1#/devices`).
- **Backend / DSP Engine**: Feature extraction and data processing are handled by high-performance Rust WASM engines in `oaRustCore` or centralized Python MQTT storage services.
- **Manifest Definition**: This folder registers `Data Channels Router` on the WebPortal launch grid via `display.json`.

---

## ⚙️ Manifest Metadata

- **Description**: EXECUTION: DEVICE UNDER TEST — Inter-softapp data channel router and postMessage / MQTT topic pipeline bus.
- **Arrays In**: `['inbound_topic_messages', 'mqtt_payload_stream']`
- **Data Out**: `['outbound_topic_messages', 'hand_off_events']`
- **Data Channels**: `['APK.audio/Gui/Display/DataChannels', 'apkos/scanalyzer/channels']`
