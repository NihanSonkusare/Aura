# Aura

Aura is a zero click, auto-starting spatial audio web application designed as a secondary aid for the visually impaired. It runs entirely in the browser using vanilla HTML/CSS/JS and leverages TensorFlow.js (COCO-SSD) to perform real time object detection, which is instantly translated into spatial auditory cues.

## Core Features
- **Zero-Click Initialization**: Overcomes modern browser autoplay restrictions via a single full-screen listening overlay on load, immediately activating the camera and audio engines.
- **Real-Time Object Detection**: Uses COCO-SSD via a CDN to detect and classify objects in real-time.
- **Precise Spatial Audio**: Utilizes the native Web Audio API (`StereoPannerNode` and `OscillatorNode`) to map object bounding boxes to acoustic space:
  - **Left/Right Panning**: Audio rigidly follows the object's horizontal visual location.
  - **Distance Attenuation**: Pitch and volume dynamically shift based on algorithmic depth estimations (larger bounding box = closer object = higher pitch & louder warning).
- **Confidence Filtering**: Employs a strict 55% model-confidence threshold to reject false positives (e.g. interpreting a ceiling fan as an airplane) ensuring crisp, reliable alerts.
- **Thermal Watchdog**: Automatically monitors device performance. If frame-rates drop below 15 FPS for 3 consecutive seconds (a sign of thermal throttling on mobile), Aura gracefully degrades to a 10 FPS low-power mode and plays a distinct alert tone.
- **100% Client-Side**: No backend servers, no hidden API keys. Once the CDN fetches the models, the processing happens completely offline on the edge device.

## Getting Started

Because the application relies on `navigator.mediaDevices.getUserMedia()`, browsers require it to be served over a secure context (`https://` or `localhost`).

1. Clone the repository.
2. Serve the directory using any basic HTTP server. For example, if you have Node.js installed:
   ```bash
   npx serve .
   ```
3. Navigate to `http://localhost:3000` (If testing with a mobile device, use a tool like `ngrok` to provide an `https` tunnel to your localhost).

> **Disclaimer:** Aura is intended strictly as a **secondary, supplementary aid** and should always be used in conjunction with primary tools such as a white cane or a guide dog.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
