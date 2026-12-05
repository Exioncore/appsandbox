# Building App Sandbox

Build and clean instructions for the App Sandbox source tree. For what the
project is and what it does, see [README.md](README.md).

---

## Prerequisites (Windows)

| Requirement | Needed for | Notes |
|---|---|---|
| Visual Studio 2022 or 2026 with the **Desktop development with C++** workload | Everything | Provides the MSVC toolset (`v143`/`v144`) and the Windows SDK. Projects request `WindowsTargetPlatformVersion 10.0`, which resolves to the newest SDK you have installed. |
| **Windows Driver Kit (WDK)** matching your SDK | Only the 3 driver projects + their 3 `Package` projects | `AppSandboxVDD`, `AppSandboxVAD`, `AppSandboxSHM`. Without the WDK these 6 projects fail; **the rest of the solution still builds** (the app itself never needs the WDK). Install it via Visual Studio Installer (Individual components → "Windows Driver Kit") or standalone from the [WDK download page](https://learn.microsoft.com/en-us/windows-hardware/drivers/download-the-wdk). |

Nothing else needs to be downloaded — all third-party dependencies are vendored
or pinned as a git submodule:

- WebView2 SDK → `vendor\webview2\`
- `devcon.exe` → `vendor\devcon\`
- Prebuilt Mesa OpenGL DLLs → `tools\win-mesa-gl\prebuilt\`
- QEMU (macOS guests) → `vendor\qemu-ivshmem\`
- ViGEmClient (Xbox controller passthrough) → `vendor\vigem-client\vigem-client\`
  (git submodule)

> **Git submodules:** after cloning, run `git submodule update --init
> --recursive` (or clone with `--recursive`) so the ViGEmClient sources under
> `vendor\vigem-client\vigem-client\` are present. The `vigem-client` project checks
> for the submodule and fails with a clear message if it is missing.

## Build — command line

Open **Developer PowerShell for VS** (or any shell where `msbuild` is on the
PATH, e.g. after running `vcvarsall.bat`), then from the repo root:

```powershell
msbuild AppSandbox.sln /p:Configuration=Release /p:Platform=x64 /m
```

Available configurations: `Debug` / `Release` × `x64` / `ARM64`.

- **ARM64** can be cross-built from an x64 machine — no ARM device required.
  (`Directory.Build.props` disables the WDK's ARM64 ApiValidator for
  cross-builds, since its x86 extractor can't read ARM64 PEs.)
- Building individual `.vcxproj` files works for the app projects, but the
  driver `Package` projects depend on `$(SolutionDir)` — **always build via
  `AppSandbox.sln`** if you need the drivers.
- **A successful compile is not a deploy.** The app runs from `bin\<Cfg>\`, and
  driver files only reach `bin\<Cfg>\drivers\` when each driver's `Package`
  project runs — its post-build copies the test-signed `.dll/.sys`, `.inf`,
  `.cat`, and `.cer` there, so building a driver's `.vcxproj` alone leaves
  `bin\<Cfg>\drivers\` stale. After changing code, build via the solution (or
  the affected `Package` project) and check the timestamps/hashes under
  `bin\<Cfg>\` before considering the change done.

## Build — Visual Studio

1. Open `AppSandbox.sln`.
2. Pick **Release | x64** (or Debug / ARM64).
3. **Build → Build Solution**.

> Note: after a successful **Release** build, the `AppSandboxPackage` project
> automatically runs `tools\sign\make-release.ps1 -NoBuild`. Without the
> maintainer's EV YubiKey it simply prints that signing/attestation/ZIP are
> skipped and leaves the test-signed dev build in place — this is normal and
> harmless.

## What gets built

| Component | Projects | Output |
|---|---|---|
| Main app | `AppSandbox`, `AppSandboxCore` | `bin\<Cfg>\AppSandbox.exe`, `appsandbox_core.dll` |
| Guest agents (6) | `tools\agent\*` | `appsandbox-agent`, `-input`, `-displays`, `-clipboard`, `-clipboard-reader`, `-audio` `.exe` |
| NVIDIA GPU-PV shims (5) | `tools\nvidia\*` | VK-GL / DLSS / CUDA / OpenCL shim DLLs + `appsandbox-cuda-updater.exe` |
| ISO tooling | `tools\iso-patch` | `iso-patch.exe` |
| Kernel drivers | `tools\vdd`, `tools\vad`, `tools\ivshmem` (+ `Package` projects) | `AppSandboxVDD.dll`, `AppSandboxVAD.sys`, `AppSandboxSHM.sys` (+ `.inf`/`.cat`/`.cer`), test-signed by the WDK |
| Release packaging | `AppSandboxPackage` | Runs `make-release.ps1 -NoBuild` (no-op without the YubiKey) |
## Where the output lands

| Path | Contents |
|---|---|
| `bin\Release\` (x64), `bin\Debug\`, `bin\Release-ARM64\`, `bin\Debug-ARM64\` | The final app payload: `AppSandbox.exe`, `appsandbox_core.dll`, `WebView2Loader.dll`, `web\` (UI), `resources\` (guest agents + NVIDIA shims + Mesa GL), `drivers\` (VDD/VAD/SHM + `devcon.exe`), `nvidia\`, `iso-patch.exe`, agent exes |
| `x64\Release\`, `ARM64\Release\` | WDK driver build output (one folder per driver/Package project) |
| `obj\`, `tools\*\obj\` | Compiler intermediates |
| `release\resources\` | Staging folder for guest-agent binaries (the app's post-build copies it into `bin\<Cfg>\resources\`) |
| `.vs\` | Visual Studio cache |

All of these are git-ignored — nothing tracked lives in them.

## Running the app

`AppSandbox.exe` has `RequireAdministrator` in its manifest — launch it from
an **elevated** prompt (or let Windows UAC prompt). VM provisioning reads the
freshly built test-signed drivers from `bin\<Cfg>\drivers\`.

## Folders the app creates at runtime (not build output)

After you run `AppSandbox.exe` once, these appear **next to the exe** — they
are runtime caches, not part of the build or the release ZIP:

| Folder | Created by | Contents |
|---|---|---|
| `d3dlayers\` | `src\backend_win\d3dlayers.c` on first GPU-PV VM creation | The Microsoft D3D mapping-layer package (OpenGLOn12/dxil/OpenCLOn12/clon12compiler/vulkan_dzn + `dzn_icd.json`), downloaded from Microsoft's CDN and cached; shared into Windows guests as `C:\Windows\AppSandbox\d3dlayers` |
| `cuda\` (x64 only) | `src\backend_win\cuda_update.c` via `appsandbox-cuda-updater.exe` when an NVIDIA GPU is shared | Content-addressed cache of the host's NVIDIA CUDA/DLSS/OpenCL DLLs packaged with the 5 shim DLLs (hex-named subfolder = SHA-256 package ID, `.cuda-share-sha256` = hash record) |
| `appsandbox.log` | The app itself | Runtime log |

The official release ZIP does **not** ship `d3dlayers\` or `cuda\` — they show
up in an extracted release only after the app has been run. The one folder
the ZIP *does* add that the compiler build doesn't is `headless-api\` (the
Python SDK: `asb.py`, `README.md`, `examples\`, `tests\`): `make-release.ps1`
copies it from `tools\headless-api\` into the ZIP at packaging time. It is
optional for running the app — only needed to script the headless daemon.

## Cleaning the build output

Close Visual Studio and any running `AppSandbox.exe` / VM first (file locks).

### Option 1 — MSBuild clean (per configuration)

```powershell
msbuild AppSandbox.sln /t:Clean /p:Configuration=Release /p:Platform=x64
```

Removes the compiler-tracked intermediates and outputs. It is
configuration-specific, so repeat it for each configuration/platform you
built (`Debug`, `ARM64`, ...). It does **not** remove files copied by
post-build events (e.g. `bin\Release\drivers\`, `resources\`, `web\`).

### Option 2 — Full clean (PowerShell, from the repo root)

Deletes every build-output directory (`bin`, `obj`, `x64`, `ARM64`,
`release`, `.vs`) at any depth, but **never** touches the two places that
contain committed binaries with output-like folder names: `vendor\` (QEMU
`dist\bin`, WebView2, devcon) and `tools\win-mesa-gl\prebuilt\` (Mesa GL
DLLs):

```powershell
$targets = 'bin', 'obj', 'x64', 'ARM64', 'release', '.vs'
Get-ChildItem -LiteralPath . -Directory -Recurse -Force -ErrorAction SilentlyContinue |
    Where-Object { $targets -contains $_.Name -and
                   $_.FullName -notlike '*\vendor\*' -and
                   $_.FullName -notlike '*\prebuilt\*' } |
    Sort-Object { $_.FullName.Length } -Descending |
    ForEach-Object { Remove-Item -LiteralPath $_.FullName -Recurse -Force -ErrorAction SilentlyContinue }
```

Afterwards `git status` should be clean — every directory this removes is
git-ignored.

## Drivers, test signing, and releases

- Dev builds are **test-signed** with the WDK test certificate — correct for
  development; the app's built-in guest Test Mode enables test-signing inside
  the VM.
- Official signed releases (EV Authenticode + Microsoft driver attestation +
  ZIP) require the maintainer's EV YubiKey and the scripts under
  `tools\sign\` — see [tools/sign/SIGNING.md](tools/sign/SIGNING.md).
- The version is a single source of truth in
  [Directory.Build.props](Directory.Build.props) — edit the four numbers
  there and everything (VERSIONINFO, driver `DriverVer`, zip names) derives
  from it.

## macOS

Open `AppSandbox.xcodeproj` in Xcode (requires macOS 27+ on Apple Silicon).
The release pipeline is `tools\sign\make-release-mac.sh` — see
[tools/sign/SIGNING_MAC.md](tools/sign/SIGNING_MAC.md).