# STRATA Shell 1.0.28

Stable 1.0.28 includes the November 30 live wallpaper and Workspace Cube update.

- Fullscreen STRATA apps and compatible native fullscreen windows can fill a Cube face. If a protected window cannot be captured, the native fullscreen switch completes in place.
- The Cube keeps its destination covered while STRATA Files renders, preventing the reveal flash in the tested workspace switches.
- Eligible live wallpapers prepare steady-playback frames off the UI thread and publish them at full resolution. The first frame and frames after a seek use the established path.
- The release carries forward the 90% Glass Transparency setting and the earlier performance and STRATA Files updates from 1.0.27.

## Downloads

- `StrataShell-Setup-1.0.28-win-x64.exe` installs the self-contained release and recovery tools.
- `StrataShell-1.0.28.zip` is the signed self-contained portable and update bundle.
- Both packages include the .NET 10 Desktop runtime, privacy-safe defaults, and 24 approved 4K wallpapers.

STRATA Shell remains experimental alpha software. The VM reproduced the existing 4K color tolerance discrepancy. Physical presentation and fullscreen behavior on target hardware remain open.
