# Solar Tracker with ESP32

A solar tracking and monitoring project for an ESP32, light sensors, motors and a Next.js web dashboard.

[View the live demo](https://solar-tracker-scene.netlify.app/)

## What it is

The project combines hardware control with a 3D dashboard. It can read sensor values from an ESP32 or run in simulation mode without hardware.

## Problem

A solar panel can lose useful energy when it does not follow available sunlight. This project explores automatic panel positioning, cleaning controls and dust monitoring.

## Features

- Four light sensors for directional readings: top, bottom, left and right
- Pan and tilt stepper motor control
- IR dust sensor input
- Automatic solar tracking
- Optional automatic cleaning
- 3D panel visualization
- Live mode for ESP32 sensor data
- Simulation mode for testing without hardware
- HTTP communication with the firmware
- ESP32 firmware in MicroPython

## Project structure

- `app/` - Next.js dashboard
- `components/` - 3D tracker interface
- `esp32-firmware/` - MicroPython firmware and wiring documentation
- `server/` - ESP32 bridge server
- `lib/` - shared project code
- `public/` - static assets

## Run the web dashboard

Requirements:

- Node.js
- npm

```bash
npm install
npm run dev
```

Open `http://localhost:3000`.

Build for production:

```bash
npm run build
npm start
```

## Run the ESP32 bridge

Requirements:

- Node.js
- A configured ESP32

```bash
cd server
npm install
npm start
```

## Run the firmware

1. Review `esp32-firmware/PIN_CONNECTION_GUIDE.md`.
2. Review `esp32-firmware/MICROPYTHON_SETUP.md`.
3. Upload `esp32-firmware/solar_tracker_micropython.py` to the ESP32.
4. Configure the Wi-Fi and hardware pins in the firmware.
5. Connect the dashboard to the ESP32 or use the bridge server.

## Status

The ESP32 firmware, web dashboard and live/simulation modes are present. The project should be tested with the final hardware arrangement before real-world use.
