# Project Flip

**Project Flip** is a Windows desktop animation editor built with C# and .NET 10. It supports frame-by-frame and vector 2D animation, OPFL and OPF project files, and MP4 export.

The project also includes **Fall**, a programming language designed for game development and integration with Project Flip.

## Automatic updates

Project Flip uses this repository as its update source:

- `latest.json` — current versions and update metadata for the ALPHA and BETA channels.
- GitHub Releases — Windows x64 update packages.
- `.github/workflows/release.yml` — builds tagged releases and updates `latest.json`.
- `Source/` — channel-specific source archives used by the release workflow.

The application checks the selected channel at startup. Before replacing installed files, the updater creates a backup under `%LOCALAPPDATA%\ProjectFlip\Backups`, preserves the optional `ProjectFork` folder, and restarts Project Flip after installation.

### Release tags

- ALPHA: `alpha-v0.15.5`
- BETA: `beta-v0.5.1`

The workflow selects the matching source archive from `Source/`. Both archives must be present before publishing the corresponding channel.

## Build locally

On Windows with the .NET 10 SDK, extract the appropriate source archive and run `BUILD.bat`.
