# App Sandbox — Project Summary (for AI assistants and contributors)

> Purpose of this file: a durable orientation document so future modifications can be
> made without re-discovering what this project is. Keep it updated when architecture
> changes significantly.

## What this is

**App Sandbox** is a free, open-source (MIT, © 2026 James Stringer) desktop application
for **Windows 11 (x64/ARM64)** and **macOS 27+ (Apple Silicon)** that creates and runs
full desktop virtual machines — Windows 11, Ubuntu 26.04 LTS, and macOS guests. It is
performance-focused, supports zero-touch provisioning, GPU paravirtualization (GPU-PV),
copy/paste, audio, snapshots, and automation via a local HTTP API, MCP server, and a
dependency-free Python SDK. Upstream: `github.com/jamesstringer90/appsandbox`.

Key platform facts:
- **Windows host**: uses **HCS/HCN APIs** (`computecore.dll` / `computenetwork.dll`) —
  the same layer as WSL2/Windows Sandbox — NOT Hyper-V Manager. Requires only the
  *Virtual Machine Platform* feature, so it works on Windows 11 Home.
- **macOS host**: uses Apple's **Virtualization.framework** (`VZVirtualMachine`,
  `VZMacOSInstaller`) over virtio-vsock; Windows guests on macOS run on a custom
  **QEMU 11.1.3** build with HVF (vendored fork in `vendor/qemu-ivshmem/`).
- **Guests**: Windows guests get GPU-PV (D3D12/11/10/9, OpenGL, Vulkan, CUDA, OpenCL,
  DLSS on NVIDIA); Ubuntu guests get GPU via a custom DRM/KMS module (`tools/linux/asb_drm/`),
  Microsoft's `dxgkrnl`, and a custom Mesa build (`tools/linux/wsl-mesa/`).
- Default guest credentials: username `user`, password `test123`.
- The app is native **C / Objective-C** with an **HTML/JS UI** (WebView2 on Windows,
  WKWebView on macOS).

## Repository layout

```
AppSandbox.sln              Main solution (ALWAYS build via this — driver Package
                            projects depend on $(SolutionDir))
AppSandbox.vcxproj          Main app project (GUI exe)
AppSandboxCore.vcxproj      Core DLL (appsandbox_core.dll)
AppSandbox.xcodeproj        macOS app (Xcode; requires macOS 27+ Apple Silicon)
Directory.Build.props       SINGLE SOURCE OF TRUTH for version (AsbVersionMajor/
                            Minor/Patch/Revision = 0.1.14.0 currently); also WDK
                            workarounds for CLI/ARM64 builds. Edit version ONLY here.
Directory.Build.targets     Version resource wiring
src/
  core/                     Platform-shared C: API contract, JSON, MCP server,
                            events, file transfer, input router, protocol.h
                            (host<->guest wire protocol: input packets, display/GPU
                            protocol over ivshmem/Hyper-V sockets)
  app_win/                  Windows GUI entry: main.c (wWinMain; GPU broker
                            dispatch, single-instance mutex Global\AppSandboxCoreHost,
                            --headless flag), ui.c, webview2_bridge.c, headless.c
  app_mac/                  macOS GUI entry: main.m, AppDelegate.m,
                            MainWindowController.m, headless.m
  backend_win/              Windows VM backend: hcs_vm.c (HCS machine document),
                            hcn_network.c, gpu_broker/gpu_enum/gpu_delivery,
                            d3dlayers.c (MS D3D mapping layers), cuda_update.c,
                            vm_display_idd.c (IddCx indirect display), snapshot.c,
                            vm_clipboard, vm_agent, vm_ssh_proxy, headless_* (API/
                            MCP capture/input/SSH/transport), disk_util, file_explorer
  backend_mac/              macOS backend: vz_vm.m/vz_network.m (Virtualization.
                            framework), qemu_vm.m (Windows guests on QEMU),
                            asb_ivshmem_transport.m, idd_display, vm_clipboard_mac,
                            headless_* equivalents
web/                        HTML/JS UI: index.html, app.js, host-bridge.js,
                            file-explorer.html/js, agent-overlay.html, style.css
tools/
  agent/                    7 guest-agent projects (C, Windows guests): agent,
                            appsandbox-input, -displays, -clipboard,
                            -clipboard-reader, -audio, -gamepad
                            (+ gl_vk_provision, p9copy)
  agent_mac/                macOS guest agent sources
  nvidia/                   5 NVIDIA GPU-PV shim projects (VK-GL, DLSS, CUDA,
                            OpenCL shims + appsandbox-cuda-updater.exe)
  iso-patch/                iso-patch.exe tool (C; unattended Windows/Ubuntu install
                            ISO patching; prefetch_build_deps.c, prefetch_wsl_deps.c)
  iso-patch-mac/            macOS-side ISO patching engine (NTFS writer, tests)
  vdd/                      AppSandboxVDD kernel driver (IddCx indirect display)
  vad/                      AppSandboxVAD kernel driver (virtual audio)
  ivshmem/                  AppSandboxSHM kernel driver (shared memory / ivshmem)
  linux/                    Guest Linux side: asb_drm (DRM/KMS module, MIT OR
                            GPL-2.0), dxgkrnl notes, wsl-mesa (custom Mesa build)
  win-mesa-gl/              Mesa OpenGL DLL builds for Windows guests (+ prebuilt/)
  headless-api/             Python SDK (asb.py, stdlib only) + API/MCP README
  provision/                Guest provisioning assets/scripts
  transport/                Transport helpers
  sign/                     Release signing/packaging: make-release.ps1 (Windows),
                            make-release-mac.sh (macOS), AppSandboxPackage.vcxproj
                            (auto-runs make-release.ps1 -NoBuild after Release build;
                            no-op without maintainer's EV YubiKey), SIGNING.md,
                            SIGNING_MAC.md
  wsl-deps/                 Microsoft WSL libd3d12 etc. fetch recipe (NuGet)
  dev-launcher*.py          Dev launcher scripts (win/mac)
vendor/                     Vendored third-party: qemu-ivshmem (QEMU fork), webview2,
                            devcon, dxgkrnl, mesa-d3d12, virtio-win; vigem-client is
                            a git submodule (sources under vigem-client/)
build/                      Shared build resources (version.rc)
bin/, obj/, x64/, release/  Build outputs — all git-ignored
```

## Build & run

- **Prereqs (Windows)**: Visual Studio 2022/2026 with "Desktop development with C++";
  WDK only for the 3 driver projects + their 3 Package projects. All other deps vendored.
- **Build**: from repo root in a Developer PowerShell:
  `msbuild AppSandbox.sln /p:Configuration=Release /p:Platform=x64 /m`
  Configs: Debug/Release × x64/ARM64 (ARM64 cross-builds from x64).
- **Output**: `bin\<Cfg>\AppSandbox.exe` + `appsandbox_core.dll` + `web\` +
  `resources\` (guest agents, NVIDIA shims, Mesa GL) + `drivers\` (test-signed).
- **Run**: `AppSandbox.exe` requires administrator (manifest `RequireAdministrator`).
  GUI and `--headless` daemon are mutually exclusive (shared mutex).
- **macOS**: build via `AppSandbox.xcodeproj`; release pipeline
  `tools\sign\make-release-mac.sh`.
- Full details: `BUILDING.md`. Its full-clean script never touches `vendor\` or
  `tools\win-mesa-gl\prebuilt\` (committed binaries live there).

## Automation surface

- Local HTTP/JSON API + MCP server on `127.0.0.1`; discovery via `host.json`
  (`%ProgramData%\AppSandbox\host.json` on Windows,
  `~/Library/Application Support/AppSandbox/host.json` on macOS) containing
  `endpoint`, `port`, `token`, `pid`, `version`, `apiVersion`, `mcpEndpoint`,
  `mcpTransport`. API contract lives in `src/core/api_contract.c/.h`,
  `api_operations.c/.h`, `mcp_server.c/.h`.
- Python SDK: `tools/headless-api/asb.py` (stdlib only; `asb.connect()`).
- Runtime log: `appsandbox.log` next to exe. Runtime caches created next to exe on
  first run: `d3dlayers\`, `cuda\` (x64) — never ship these in releases.

## Conventions & gotchas for making changes

1. **Language/style**: C (Windows + shared core, MSVC), Objective-C (macOS),
   HTML/JS (UI). Follow the style of neighboring files — comments explain *why*
   (often long, detailed rationale comments; match that tone). Header guards like
   `ASB_*_H`; snake_case files/functions; `asb_` prefix for core functions.
2. **Version**: edit only the four `AsbVersion*` numbers in `Directory.Build.props`.
3. **Wire protocol**: `src/core/protocol.h` defines host<->guest input/display/GPU
   packet formats (20-byte little-endian packets, magic numbers, version fields)
   plus the 36-byte `GamepadPacket` gamepad passthrough stream (ASB_CH_GAMEPAD,
   port 10: host polls XInput, guest `appsandbox-gamepad.exe` applies state to a
   ViGEmBus virtual Xbox 360 controller). Guest agents must stay handshake-
   compatible — recent commits explicitly preserve this. Bump versions carefully
   when touching it.
4. **Cross-platform parity**: features usually exist on both Windows
   (`src/backend_win`, `src/app_win`) and macOS (`src/backend_mac`, `src/app_mac`);
   shared logic lives in `src/core`. Check both when modifying API/UI behavior.
5. **Drivers** (`tools/vdd`, `vad`, `ivshmem`) need the WDK and must be built via the
   solution; they are test-signed in dev. Guest Test Mode is enabled inside VMs by
   the app for test-signed drivers.
6. **Single instance**: one AppSandbox process (GUI or headless) at a time; both
   share `%ProgramData%\AppSandbox\vms.cfg` without file locking and machine-global
   HCN networks — don't break this assumption.
7. **Build outputs are git-ignored**; committed binaries live only in `vendor\` and
   `tools\win-mesa-gl\prebuilt\`.
8. **CI**: no build workflows — only issue/PR templates in `.github\`. Validate by
   building locally with msbuild.
9. **Docs to update alongside code**: `README.md` (features), `BUILDING.md` (build),
   `tools/headless-api/README.md` (API/SDK), `THIRD-PARTY-NOTICES.md` (components),
   `VM-UPGRADE.md` (guest upgrade prompt).
10. **Releases**: signed releases need the maintainer's EV YubiKey; scripts in
    `tools\sign\`. Without it, builds stay test-signed and packaging prints a skip
    notice (normal, harmless).
11. **Deploy build results to `bin\<Cfg>\` — compiling is not deploying.** The app
    runs and provisions VMs from `bin\<Cfg>\`, and building a single project only
    updates that project's own output directory: a driver `.vcxproj` writes to
    `x64\<Cfg>\<Driver>\`, and only that driver's `Package` project copies the
    test-signed `.dll/.sys` + `.inf/.cat/.cer` into `bin\<Cfg>\drivers\` (the main
    app's post-build copies `web\`, `resources\`, WebView2Loader, Mesa GL). After
    any code change, build via `AppSandbox.sln /p:Configuration=Release
    /p:Platform=x64` — or at minimum the affected driver's `Package` project — and
    verify the artifacts under `bin\<Cfg>\` are newer than the change (hash-compare
    when in doubt) before considering the task done.