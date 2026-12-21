# ONYX — PS5 Save Studio

ONYX 0.4.0 is a three-workflow Windows desktop workspace:

1. **Discovery & Pairing** — launches L8X Transfer for console discovery and pairing.
2. **Browse Console Saves** — launches XenoSaves and uses the shared `Documents\\GarlicTransfer` workspace.
3. **Transfer Saves** — shows downloaded saves and account/profile metadata, then opens XenoSaves for the upload prompts.

ONYX keeps the L8X and Xeno provider paths in its own settings. It reads GarlicTransfer metadata and save manifests read-only; the provider apps perform the actual console operations.

## Download

A Windows build is published from the **Releases** page after the Windows workflow completes:
https://github.com/lcvx-tech/ioh/releases/latest

## Provider apps

L8X Transfer and XenoSaves are separate provider applications and are not embedded in this ONYX source project. Set their executable paths in the corresponding ONYX workflow pages.

## Build locally

Windows 10/11 with Python 3.10+:

```powershell
py -3 -m pip install -r requirements-build.txt
py -3 -m PyInstaller --noconfirm --clean --onedir --windowed --name "ONYX-PS5-Save-Studio" --add-data "web;web" --collect-all uvicorn --collect-all fastapi --collect-all starlette --collect-all pydantic --collect-all anyio --hidden-import uvicorn.logging --hidden-import uvicorn.loops.auto --hidden-import uvicorn.protocols.http.auto --hidden-import uvicorn.protocols.websockets.auto app.py
```

The output is `dist\\ONYX-PS5-Save-Studio\\ONYX-PS5-Save-Studio.exe`. Keep the full output folder together.

## Validation

```powershell
py -3 -m unittest discover -s tests -v
node --check web/app.js
```

Live PS5 discovery, pairing and transfers still require Windows, the provider apps and a console. Keep an untouched save backup before uploading; provider upload prompts may overwrite console save data.
