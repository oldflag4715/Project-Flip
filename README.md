# Project Flip

**Project Flip** is a Windows desktop animation editor built with C# and .NET 10. It supports frame-by-frame and vector 2D animation, OPFL and OPF project files, and MP4 export.

The project also includes **Fall**, a programming language designed for game development and integration with Project Flip.

## Automatic updates

Project Flip uses this repository as its update source:

- `latest.json` — current versions and update metadata for the ALPHA and BETA channels.
- GitHub Releases — Windows x64 update packages.
- `.github/workflows/release.yml` — builds tagged releases and updates `latest.json`.
- `Source/` — source archive used by the release workflow.

The application checks the selected channel at startup. Before replacing installed files, the updater creates a backup under `%LOCALAPPDATA%\ProjectFlip\Backups`, preserves the optional `ProjectFork` folder, and restarts Project Flip after installation.

### Release tags

- ALPHA: `alpha-v0.15.5`
- BETA: `beta-v0.5.1`

Push a tag to start the Windows x64 build and publish a GitHub Release. The workflow expects this archive:

`Source/ProjectFlip_0,5.0_BETA_Source_NET10_OPFL15_AUTOUPDATE.zip`

## Build locally

On Windows with the .NET 10 SDK, extract the source archive and run `BUILD.bat`.
