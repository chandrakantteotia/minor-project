<!--- CodeMate: Professional README -->
# CodeMate

A lightweight desktop IDE and exam administration system for controlled/proctored coding assessments.

CodeMate bundles an Electron-based student editor, an admin control panel, and a Node.js backend that together provide a reproducible environment for teaching, testing, and remote proctoring in controlled setups.

## Key features
- Electron-based `student-ide` with Monaco editor, integrated terminal, and workspace explorer
- Electron `admin-panel` for exam creation and control
- Node.js `backend` with REST API, WebSocket support (real-time), compile/run hooks and file uploads
- Local-first design — runs on the same network or machine, without relying on cloud hosting
- Developer-friendly scripts for local startup and packaging (Windows and cross-platform)

## Quick start (fast)
Prerequisites
- Node.js (LTS recommended) and npm
- PowerShell (Windows) or a POSIX shell (macOS/Linux)
- Local compilers/interpreters on PATH if you want compile/run features (gcc, javac, python, etc.)

From the repository root you can start each component in its folder. Example PowerShell commands:

```powershell
# Start the backend
cd "c:\Users\chandrakant\Desktop\CodeMate System\backend"
npm install
npm run start

# In a separate PowerShell window: start the admin app
cd "c:\Users\chandrakant\Desktop\CodeMate System\admin-panel"
npm install
npm run start

# In another window: start the student IDE
cd "c:\Users\chandrakant\Desktop\CodeMate System\student-ide"
npm install
npm run start
```

### Helper script
- To simplify starting all components on Windows there is a PowerShell helper at the repository root: `start-all.ps1`.
- Usage (from repo root):

```powershell
# Run installs then start everything
.\start-all.ps1 -Install

# Or just start the apps (no install)
.\start-all.ps1
```

### Cross-platform note
- On macOS/Linux use a terminal per component and `npm install` + `npm run start` in each folder. Electron dev workflows may require an X server or native macOS packaging tools when building.

## Project layout
```
├─ backend/          # Node.js + Express backend, APIs, WebSocket
├─ admin-panel/      # Electron admin application
└─ student-ide/      # Electron student IDE (renderer, preload, terminal, editor)
```

### Important files
- `start-all.ps1` — convenience helper (Windows) to open components in separate PowerShell windows
- `backend/index.js` — main backend server (check this to confirm ports and routes)

## Development workflow
1. Start the `backend` first so the frontends can connect to required APIs and WebSocket endpoints.
2. Run `npm run start` from `admin-panel` and `student-ide` during UI development.
3. Edit renderer code under `student-ide/src/renderer` and `admin-panel/src/renderer`, then reload the Electron window to see changes.

Tips
- Use DevTools in Electron (View → Toggle Developer Tools) to inspect renderer errors.
- Keep the backend running in a visible terminal to observe compile/run logs and child process output.

## Sharing & Email (Gmail) — security note
The student IDE includes a simple “Share” UI that can send project data via an endpoint (expected at `http://localhost:4000/api/share-project-gmail`).

- Current implementation stores a sender Gmail address and an app-specific password in localStorage for convenience in development. This is NOT secure for production. Recommended alternatives:
  - Move email sending to the backend and store SMTP credentials in environment variables on the server.
  - Use OAuth2 flows or a secure secret manager for production secrets.

## Packaging
- Packaging is done via helper scripts at the repository root (e.g., `build-exe.bat`, `build-with-icons.bat`) which wrap electron-builder or similar tools. Inspect each script and the `package.json` in the corresponding app for the exact build configuration.

## Troubleshooting
- Electron windows open but UI is blank: open DevTools and inspect the console for errors. Verify the backend is running if the renderer expects API responses.
- Port conflicts: if the backend fails to bind, adjust the port in `backend/index.js` or set environment variables before starting.
- Compile/run tasks failing: ensure required compilers are on PATH and that the backend has permission to spawn processes.

## Contributing
- Fork the repository and open a PR with a clear description of changes.
- Keep changes small and focused. Add tests where feasible and provide reproduction steps for bug fixes.

## License & Contact
Add a license file (for example `LICENSE` with MIT) if you intend to open-source the code. If you want me to add a specific license, tell me which one and I can add it.

For help or to request features, open an issue in the repository or contact the maintainers listed in the project metadata.

---
_This README was refined for clarity and professionalism. If you want screenshots, a quick demo GIF, or a condensed beginner-friendly guide, I can add those._
<!--- CodeMate: Professional README -->
# CodeMate

A lightweight desktop IDE and exam administration system for controlled/proctored coding assessments.

CodeMate bundles an Electron-based student editor, an admin control panel, and a Node.js backend that together provide a reproducible environment for teaching, testing, and remote proctoring in controlled setups.

## Key features
- Electron-based `student-ide` with Monaco editor, integrated terminal, and workspace explorer
- Electron `admin-panel` for exam creation and control
- Node.js `backend` with REST API, WebSocket support (real-time), compile/run hooks and file uploads
- Local-first design — runs on the same network or machine, without relying on cloud hosting
- Developer-friendly scripts for local startup and packaging (Windows and cross-platform)

## Quick start (fast)
Prerequisites
- Node.js (LTS recommended) and npm
- PowerShell (Windows) or a POSIX shell (macOS/Linux)
- Local compilers/interpreters on PATH if you want compile/run features (gcc, javac, python, etc.)

From the repository root you can start each component in its folder. Example PowerShell commands:

```powershell
# Start the backend
cd "c:\Users\chandrakant\Desktop\CodeMate System\backend"
npm install
npm run start

# In a separate PowerShell window: start the admin app
cd "c:\Users\chandrakant\Desktop\CodeMate System\admin-panel"
npm install
npm run start

# In another window: start the student IDE
cd "c:\Users\chandrakant\Desktop\CodeMate System\student-ide"
npm install
npm run start
```

Helper script
- To simplify starting all components on Windows there is a PowerShell helper at the repository root: `start-all.ps1`.
- Usage (from repo root):

```powershell
# Run installs then start everything
.\start-all.ps1 -Install

# Or just start the apps (no install)
.\start-all.ps1
```

Cross-platform note
- On macOS/Linux use a terminal per component and `npm install` + `npm run start` in each folder. Electron dev workflows may require an X server or native macOS packaging tools when building.

## Project layout
```
├─ backend/          # Node.js + Express backend, APIs, WebSocket
├─ admin-panel/      # Electron admin application
└─ student-ide/      # Electron student IDE (renderer, preload, terminal, editor)
```

Important files
- `start-all.ps1` — convenience helper (Windows) to open components in separate PowerShell windows
- `backend/index.js` — main backend server (check this to confirm ports and routes)

## Development workflow
1. Start the `backend` first so the frontends can connect to required APIs and WebSocket endpoints.
2. Run `npm run start` from `admin-panel` and `student-ide` during UI development.
3. Edit renderer code under `student-ide/src/renderer` and `admin-panel/src/renderer`, then reload the Electron window to see changes.

Tips
- Use DevTools in Electron (View → Toggle Developer Tools) to inspect renderer errors.
- Keep the backend running in a visible terminal to observe compile/run logs and child process output.

## Sharing & Email (Gmail) — security note
The student IDE includes a simple “Share” UI that can send project data via an endpoint (expected at `http://localhost:4000/api/share-project-gmail`).

- Current implementation stores a sender Gmail address and an app-specific password in localStorage for convenience in development. This is NOT secure for production. Recommended alternatives:
  - Move email sending to the backend and store SMTP credentials in environment variables on the server.
  - Use OAuth2 flows or a secure secret manager for production secrets.

## Packaging
- Packaging is done via helper scripts at the repository root (e.g., `build-exe.bat`, `build-with-icons.bat`) which wrap electron-builder or similar tools. Inspect each script and the `package.json` in the corresponding app for the exact build configuration.

## Troubleshooting
- Electron windows open but UI is blank: open DevTools and inspect the console for errors. Verify the backend is running if the renderer expects API responses.
- Port conflicts: if the backend fails to bind, adjust the port in `backend/index.js` or set environment variables before starting.
- Compile/run tasks failing: ensure required compilers are on PATH and that the backend has permission to spawn processes.

## Contributing
- Fork the repository and open a PR with a clear description of changes.
- Keep changes small and focused. Add tests where feasible and provide reproduction steps for bug fixes.

## License & Contact
Add a license file (for example `LICENSE` with MIT) if you intend to open-source the code. If you want me to add a specific license, tell me which one and I can add it.

For help or to request features, open an issue in the repository or contact the maintainers listed in the project metadata.

---
_This README was refined for clarity and professionalism. If you want screenshots, a quick demo GIF, or a condensed beginner-friendly guide, I can add those._
# CodeMate — Desktop IDE for College Exams

A local full-stack desktop application used for proctored/controlled coding exams.
This repository bundles three main components:

- `student-ide/` — Electron-based student-facing IDE with terminal integration and Monaco editor.
- `admin-panel/` — Electron-based admin desktop app for creating and controlling exams.
- `backend/` — Node.js + Express backend that provides REST APIs, WebSocket (real-time) and compile/run hooks.

This README gives a concise quick-start, project layout, and developer notes for running and packaging on Windows (PowerShell).

## Table of contents

- [Quick start (Windows PowerShell)](#quick-start-windows-powershell)
- [Project structure](#project-structure)
- [Development workflow](#development-workflow)
- [Packaging / building distributables](#packaging--building-distributables)
- [Environment & requirements](#environment--requirements)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License & contact](#license--contact)

## Quick start (Windows PowerShell)

These steps get the app running locally for development. Open multiple PowerShell windows/tabs.

1) Start the backend

```powershell
cd "c:\Users\chandrakant\Desktop\CodeMate System\backend"
npm install
npm run start
```

2) Start the Admin Panel (desktop)

```powershell
cd "c:\Users\chandrakant\Desktop\CodeMate System\admin-panel"
npm install
npm run start
```

3) Start the Student IDE (desktop)

```powershell
cd "c:\Users\chandrakant\Desktop\CodeMate System\student-ide"
npm install
npm run start
```

Notes:
- If `npm run start` is not available for a package, try `npm start` or inspect that package's `package.json` for the correct script (commonly `dev`, `start`, or `electron`).
- For compile/run features, ensure local compilers (gcc/g++, javac, python, etc.) are on your PATH.

### One-command start (PowerShell)

There's a helper PowerShell script at the repository root named `start-all.ps1` that opens three PowerShell windows and starts the backend, admin-panel and student-ide. It optionally runs `npm install` in each folder first.

Usage (from repo root):

```powershell
# run installs once and start all apps
.\start-all.ps1 -Install

# just start (don't run npm install)
.\start-all.ps1
```

Notes:
- The script requires PowerShell and Node.js (npm) in PATH.
- It opens separate windows so you can see logs for each component.

## Project structure

- `backend/` — Express server, WebSocket handling, compile/run hooks, uploads, and datastore. Look at `backend/README.md` (if present) for backend-specific env variables and config.
- `student-ide/` — Electron app with renderer and preload scripts. Contains UI for students and terminal integration.
- `admin-panel/` — Electron admin UI to create/manage exams, send commands to student clients.
- Root scripts — helper batch scripts such as `build-exe.bat`, `build-with-icons.bat`, `install.bat`, and `start-servers.bat` assist with packaging and launching on Windows.

## Development workflow

- Backend
	- Work in `backend/`. Implement REST endpoints or WebSocket handlers in `routes.js` and `ws.js`.
	- Use `npm run start` (or `npm run dev` if available) while developing.

- Admin Panel & Student IDE
	- Each folder is an Electron app. Edit source under `src/` and `renderer/`.
	- Start the apps while the backend is running so client ↔ server interactions work.

## Packaging / building distributables

There are helper scripts in the repo root:

- `build-exe.bat` / `build-with-icons.bat` — Windows packaging helpers (wraps electron-builder or other packaging tools). Inspect these files and adjust icons/paths as necessary.
- `install.bat` / `install.sh` — convenience installers; read them before running.

Tip: Packaging Electron apps usually requires the `electron-builder` or similar tool installed as a dependency. Check each app's `package.json` for `build` scripts.

## Environment & requirements

- Node.js (recommended LTS) and npm installed.
- Electron-compatible environment for building (Windows: use PowerShell with Developer tools enabled if needed).
- Local compilers on PATH for language execution (gcc/g++, javac, python, etc.) if you plan to use compile/run features.
- Environment variables for secrets (SMTP credentials, admin keys) — store them securely and never commit them.

## Troubleshooting

- If the Electron app fails to start, open its console / DevTools to see renderer errors.
- If compile/run fails, verify the required compiler is in the system PATH and that the backend has permission to spawn child processes.
- If ports conflict, edit the backend config or set environment variables to change the default port.

## Contributing

- Please open issues for bugs or feature requests.
- When contributing code, follow the existing code style and add small focused PRs. Include short tests where practical.

## License & contact

Check `LICENSE` or per-folder license files if present. If none, add a license file (e.g., MIT) to make reuse clear.

If you want a customized README (Hindi summary, screenshots, or a short video demo link), tell me what to add and I will update this file.

---
Generated/updated: 2025-11-01
#   m i n o r - p r o j e c t 
 
 
