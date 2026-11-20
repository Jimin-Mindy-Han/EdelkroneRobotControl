# Edelkrone Camera Motion Control with Python

A Python-based camera motion control project using Edelkrone's local HTTP API. I implemented device discovery and pairing, Pan/Tilt/Slide movement, keypose operations, and focus control, and verified the functions on physical Edelkrone equipment.

## Control architecture

```text
Python control scripts
    │ HTTP requests (JSON)
    ▼
Edelkrone Local API (127.0.0.1:32222/v1)
    │
    ▼
Edelkrone equipment
    ├── Head: Pan / Tilt
    ├── Slider: Slide
    └── Focus: Focus movement
```

The scripts use Python `requests` to send commands to the local API. Motion commands are sent to `/v1/bundle/{linkID}` using the Link ID of the connected device bundle.

## Implemented features

| Feature | Implementation | Files |
| --- | --- | --- |
| Device connection | Wireless discovery, pairing, bundle attachment, status queries, and wired connection commands | `pair.py` |
| Real-time movement | `joystickMove` commands with Pan/Tilt/Slide values encoded as JSON | `joystick_control.py`, `joystickMove.py`, `joystickMove_slide.py` |
| Input-driven control | Pygame-based Pan/Tilt input | `joystickMove_pygame.py` |
| Keypose motion | Store, read, delete, move to, and loop between keyposes | `move.py` |
| Motion operations | Fixed-duration movement, calibration, and motion abort | `move.py`, `calibration.py`, `motionAbort.py` |
| Focus control | Focus movement using `focusManualMove` and keyboard input | `focusMove.py` |
| Image-based focus control | Laplacian-variance sharpness measurement on a full frame or selected tracked subject region, used to issue focus movement commands | `webcamFocusAutomationFullFrame.py`, `webcamFocusAutomationSubject.py` |
| Video input | Webcam capture and recording using OpenCV | `webcam.py` |

## Reusable control functions

`joystick_control.py` provides importable motion command functions.

| Function | Operation |
| --- | --- |
| `joystickMoveHeadPLUS(linkID, panSpeed, tiltSpeed)` | Head Pan/Tilt motion command |
| `joystickMoveSlide(linkID, slideSpeed)` | Slider motion command |
| `joystickMove(linkID, panSpeed, tiltSpeed, slideSpeed)` | Combined Pan/Tilt/Slide motion command |

```python
from joystick_control import joystickMoveHeadPLUS, joystickMoveSlide

# Supply the connected device's Link ID and appropriate motion values.
joystickMoveHeadPLUS(linkID, panSpeed, tiltSpeed)
joystickMoveSlide(linkID, slideSpeed)
```

Each function uses `requests.post()` to send a JSON `joystickMove` command.

## Repository structure

```text
camera_control/
├── pair.py
├── move.py
├── joystick_control.py
├── joystickMove.py
├── joystickMove_pygame.py
├── joystickMove_slide.py
├── focusMove.py
├── motionAbort.py
├── calibration.py
├── webcam.py
├── webcamFocusAutomationFullFrame.py
├── webcamFocusAutomationSubject.py
├── requirements.txt
├── .env.example
└── .gitignore
```

## Environment and setup

- Python
- Edelkrone local API service and connected equipment
- Python dependencies: `requests`, `pygame`, `keyboard`, `opencv-python`, `numpy`

```bash
pip install -r requirements.txt
```

Prepare the Link ID of the connected equipment and configure the environment variables used by the relevant scripts, as listed in `.env.example`. The example file documents variable names but does not load them automatically.

## Implementation and testing

I implemented and tested device connection, movement, motion operations, and focus control using physical Edelkrone equipment. The public code cleanup preserves the original function interfaces and API command structure.
