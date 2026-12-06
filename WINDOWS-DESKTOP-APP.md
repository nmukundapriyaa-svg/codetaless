# CodeTales Windows desktop app

This project now includes an Electron desktop wrapper and Windows NSIS installer configuration.

## What the desktop app does
- Opens the live CodeTales site (`https://codetales-6dwd.vercel.app/`) in its own desktop window.
- Uses the CodeTales app icon.
- The Windows installer creates a Start Menu entry and offers a desktop shortcut.
- The app requires an internet connection because it loads the live website and its server/API routes. This is not an offline copy of the Next.js application.

## Build the Windows installer
On Windows, install Node.js 20 or newer, open a terminal in this project folder, then run:

```bash
npm install
npm run desktop:dist
```

The installer will be created in `release/` as `CodeTales-Setup-1.0.0.exe`.

## Build with GitHub Actions
Push this project to a GitHub repository. Open **Actions** and run **Build CodeTales Windows Installer**, or push a version tag such as `v1.0.0`. The workflow uploads the `.exe` as an Actions artifact. Download that artifact from the completed workflow run.

## Development preview
```bash
npm install
npm run desktop:dev
```

This opens the hosted CodeTales website in an Electron window.
