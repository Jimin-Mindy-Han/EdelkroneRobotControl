# Edelkrone Camera Motion Control with Python

Python-based camera motion control using Edelkrone's local HTTP API. This project contains code developed and tested with Edelkrone equipment while implementing camera motion control for an automated filming workflow.

The repository focuses on **hardware communication and camera motion commands**. The computer-vision-driven filming automation pipeline is maintained separately.

## Overview

The implementation sends JSON commands from Python to the Edelkrone local API (`http://127.0.0.1:32222/v1`) to control connected camera-motion equipment.

```text
Python control scripts
        |
        | HTTP / JSON
        v
Edelkrone local API (127.0.0.1:32222/v1)
        |
        v
Connected Edelkrone equipment
  - Head: Pan / Tilt
  - Slider: Slide
  - Focus: Focus commands
```

## Implemented features

- **Device connection:** device discovery, pairing, bundle attachment and status queries (`pair.py`)
- **Camera motion:** Pan/Tilt and Slide commands via `joystickMove` (`joystick_control.py`)
- **Motion operations:** real-time movement, keypose storage, movement and looping, calibration and motion abort (`move.py`)
- **Input experiments:** interactive joystick control scripts (`joystickMove*.py`)
- **Focus experiments:** focus commands and webcam-image sharpness measurements (`focusMove.py`, `webcamFocusAutomation*.py`)
- **Video input:** webcam capture and recording (`webcam.py`)

The focus and joystick scripts are retained as separate implementations from the original development process; they are not presented as a single finished autofocus product.

## Reusable camera motion functions

`joystick_control.py` contains three importable functions:

| Function | Command |
| --- | --- |
| `joystickMoveHeadPLUS(linkID, panSpeed, tiltSpeed)` | Head Pan/Tilt |
| `joystickMoveSlide(linkID, slideSpeed)` | Slider movement |
| `joystickMove(linkID, panSpeed, tiltSpeed, slideSpeed)` | Combined Pan/Tilt/Slide |

Example of importing the functions:

```python
from joystick_control import joystickMoveHeadPLUS, joystickMoveSlide

# Call with a valid Link ID and motion values appropriate for your setup.
# joystickMoveHeadPLUS(linkID, panSpeed, tiltSpeed)
# joystickMoveSlide(linkID, slideSpeed)
```

The functions preserve the original HTTP payload structure, request timeout and error handling. They require an active local Edelkrone service and connected hardware.

## Repository structure

| File | Role |
| --- | --- |
| `joystick_control.py` | Importable Pan/Tilt/Slide command functions |
| `pair.py` | Device discovery, pairing and connection checks |
| `move.py` | Motion commands, keyposes, calibration and status |
| `joystickMove.py` | Interactive joystick motion control |
| `joystickMove_pygame.py` | Pygame-based joystick input |
| `joystickMove_slide.py` | Slider joystick control |
| `focusMove.py` | Focus control |
| `motionAbort.py` | Motion stop and related command experiments |
| `calibration.py` | Calibration command |
| `webcam.py` | Webcam capture and recording |
| `webcamFocusAutomationFullFrame.py` | Full-frame sharpness measurement |
| `webcamFocusAutomationSubject.py` | Subject/ROI sharpness measurement |

## Environment and usage

1. Install the Python dependencies: `pip install -r requirements.txt`.
2. Start the Edelkrone local API service and connect the equipment.
3. Obtain the Link ID for the connected device bundle.
4. For scripts that previously used device-specific IDs, set the environment variables listed in `.env.example`.
5. Review the motion values and script entry points before executing commands on hardware.

`.env.example` documents variable names only. It does not automatically load environment variables.

## Development and verification

The original scripts were developed while **testing Edelkrone API operations with physical equipment**. For public sharing, the code layout, command payloads, function signatures and execution flow have been kept as close to the originals as possible.

The public-facing cleanup replaces device-specific identifiers with environment-variable references and adds documentation. **The cleaned copy has not undergone an additional hardware regression test**, since the equipment is no longer available. This does not mean the original implementation was never tested.

## Scope

This repository demonstrates Python-based hardware communication and camera-motion control. It is **not** the complete automated filming system, and it does not claim to implement its own robot motion-planning or low-level motor-control algorithms. Edelkrone's local API and hardware are third-party components.
