# emberbox-heavy

Large run-time files for the Emberbox emulator
(`emberbox-emulator.vercel.app`). This repo holds no source code.

## What is here

The files live as **release assets**, not in git:

| File | Size | What it is |
|---|---|---|
| `tv.apk` | 65.5 MB | The Emberbox TV app. The emulator serves it at `/tv.apk`. |
| `PPSSPPSDL.data` | 22.4 MB | PSP core data for the web player. |
| `PPSSPPSDL.wasm` | 17.6 MB | PSP core code for the web player. |

## Why a separate repo

The emulator repo is private, and release assets of a private repo need a key to
download. Browsers and the TV app must fetch these files with no key, so they live
here, in a public repo. These are files the app gives to every visitor anyway; no
source code is here.

## How the emulator uses them

`scripts/fetch-heavy.mjs` in the emulator repo downloads one pinned release and
checks every file by size and sha256 before the build. Vercel runs that script as
its build step, so `/tv.apk` and `/ppsspp/build-wasm/*` keep serving these exact
bytes. A missing or wrong file stops the build.

## Publishing a new TV app

1. Make a new release here, for example `heavy-2026-12-20`.
2. Upload the new `tv.apk`.
3. In the emulator repo, change `TAG`, the byte count and the sha256 in
   `scripts/fetch-heavy.mjs`, then push.

Keep old releases. An old TV app may still ask for an old file.

## Copyright

Copyright (c) 2026 Lee. All rights reserved. These files are the property of the
owner. No permission is granted to copy, change or share them, except to use the
Emberbox app as intended.
