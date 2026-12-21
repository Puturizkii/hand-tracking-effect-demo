# Finger Frame Scan

A real-time hand tracking visual experiment built with HTML, CSS, JavaScript, and MediaPipe.

## Live Demo

**[Open Finger Frame Scan](https://puturizkii.github.io/hand-tracking-effect-demo/)**

## Overview

Finger Frame Scan is a browser-based interactive visual application that uses real-time hand tracking to create dynamic visual effects.

Using the MediaPipe HandLandmarker model, the application detects hand landmarks and transforms hand movements into interactive visual elements.

In Frame Scan mode, the application tracks the thumb and index finger of both hands to generate a dynamic four-point frame. The area inside the frame displays a grayscale dithering effect with animated neon outlines.

A Single Point mode is also available for tracking individual fingers.

## Features

- Real-time hand tracking using MediaPipe.
- Two-hand tracking for dynamic frame generation.
- Single-finger tracking mode.
- Grayscale ordered dithering effect.
- Animated neon outlines.
- Adjustable tracking smoothing.
- Debug visualization.
- Camera mirroring.
- Camera start and stop controls.
- Screen recording and video download.

## Technologies

- **HTML5** – Application structure.
- **CSS3** – Styling and responsive layout.
- **JavaScript** – Application logic and interactions.
- **MediaPipe HandLandmarker** – Real-time hand detection and landmark tracking.
- **Canvas API** – Rendering visual effects.
- **MediaRecorder API** – Recording and exporting visual output.
- **getUserMedia API** – Accessing the device camera.

## How to Use

1. Open the [Live Demo](https://puturizkii.github.io/hand-tracking-effect-demo/).
2. Click **Nyalakan kamera** to activate your camera.
3. Allow camera access when prompted by your browser.
4. Select an effect mode from the settings panel.
5. Move your hands in front of the camera to interact with the visual effects.
6. Adjust smoothing, mirroring, and debug settings as needed.

### Camera Controls

Click **Matikan kamera** or press `Esc` to stop the camera.

If the settings panel is open, pressing `Esc` closes the panel first.

### Recording

1. Open **Pengaturan**.
2. Click **Rekam** to start recording.
3. Click **Stop** to finish recording.
4. Click **Unduh** to save the recorded video.

The exported format (WebM or MP4) depends on browser support.

### Available Modes

**Frame Scan (4 Fingers)**

Tracks the thumb and index finger of both hands to create a dynamic four-point frame.

**Single Point (1 Finger)**

Tracks one selected finger and displays an animated visual point that follows its movement.

## Running Locally

To run the project locally:

1. Clone the repository:

```bash
git clone https://github.com/Puturizkii/hand-tracking-effect-demo.git
```

2. Navigate to the project directory:

```bash
cd hand-tracking-effect-demo
```

3. Start a local development server:

**Windows:**

```bash
python -m http.server 8000
```

**macOS / Linux:**

```bash
python3 -m http.server 8000
```

4. Open the following address in your browser:

```text
http://localhost:8000
```

5. Allow camera access when prompted.

**Note:** Camera access requires HTTPS or localhost. Opening the HTML file directly using a `file://` URL may prevent camera access.

An active internet connection is required to load the MediaPipe library, WebAssembly files, and hand tracking model from external services.

## Project Structure

```text
hand-tracking-effect-demo/
├── index.html
└── README.md
```

## Privacy

Camera frames are processed locally in the browser using MediaPipe.

The application does not implement a server-side video upload feature.

## Author

**Putu Rizki**

GitHub: [@Puturizkii](https://github.com/Puturizkii)

---

*An experimental project exploring browser-based computer vision and interactive visual effects.*
