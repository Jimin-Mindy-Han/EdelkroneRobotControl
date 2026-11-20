# Public repository preparation

- Documented the original Edelkrone hardware API control work as a camera-motion control project.
- Added a feature inventory, code map, and import example to the README.
- Added `requirements.txt`, `.gitignore`, and `.env.example`.
- Replaced original device-specific Link IDs and MAC addresses with environment-variable lookups.
- Kept the original function names, command payloads, and script structure to avoid untested refactoring.
- Verified Python syntax parsing for the 12 scripts during cleanup.

**Testing history:** Original development included physical-device API testing. The public cleanup was not subsequently regression-tested on hardware.
