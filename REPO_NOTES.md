## Repository Notes

This repository contains the UxPlay source tree together with local packaging changes used to build a Windows AirPlay receiver based on UxPlay 1.73.6.

Included in the repository:

- Upstream UxPlay source and build files
- A local `bonjour-sdk/` shim used for Windows builds
- Local launcher and packaging scripts

Not included in the repository:

- Local build output such as `build-win/`
- Portable Windows runtime bundles such as `dist-win/` and `dist-final/`
- Local release archives under `picture/release/`

The portable Windows release bundles are intentionally kept out of git because they are large binary artifacts and are better distributed separately.
