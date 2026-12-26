# NEXORA LIFE — HUMANOID ACCESS

This repository contains the first web-interface prototype for the NEXORA LIFE robot.

## Pages
- `index.html` — home page linking both interfaces.
- `face.html` — inside-head phone animated face with idle, listening, thinking, speaking and happy states.
- `controller.html` — outside-phone manual controller interface, STOP control, connection field and camera placeholder.
- `style.css` — shared responsive styling.

## Preview
Open `index.html` in a browser or enable GitHub Pages for this repository (Settings → Pages → Deploy from a branch → main → /(root)).

## Hardware integration status
The current pages are UI prototypes. The movement buttons do not operate motors by default. To enable hardware communication, implement and test a matching ESP32 HTTP/WebSocket API, configure its address in the controller, and implement the camera stream endpoint. The face page currently supports local demo state changes; cross-phone automatic state synchronization needs a shared ESP32/server relay.

Do not enable motor commands until the motor driver, supply, wiring, emergency stop behaviour and failsafe timeout have been checked by a qualified adult/technician. The STOP UI alone is not a certified emergency stop.
