# Omnis Pre-Beta — ComfyUI and TRELLIS.2 Setup

**RTS Technology · 2 December 2026 · Optional experimental features**

**ComfyUI, the compatible TRELLIS.2 custom nodes, and their model weights are separate downloads. The Omnis installer does not install them.** You can use basic Omnis chat/code without this setup. Models downloaded in LM Studio and Omnis's memory/voice download checkbox do not provision this external backend.

This walkthrough follows the release's integration code and upstream installation instructions. It has not been validated as a complete fresh-Windows 3D installation, and no particular upstream revision is certified for this pre-beta.

## 1. Check the hardware and choose a backend

Microsoft's original TRELLIS.2 implementation lists Linux and an NVIDIA GPU with at least 24 GB VRAM. Community wrappers can use different environments; those upstream requirements are not a guarantee about every Windows configuration. ComfyUI supporting Intel/AMD hardware does not establish that TRELLIS's native operators work there. Windows and Intel/AMD 3D paths remain experimental in this release.

| Separate item | Purpose | Download/instructions |
| --- | --- | --- |
| ComfyUI | Local image/workflow server | [Official Windows Portable guide](https://docs.comfy.org/installation/comfyui_portable_windows) |
| ComfyUI-TRELLIS2 by PozzettiAndrea | TRELLIS nodes used by Omnis's automatic graph | [Wrapper installation](https://github.com/PozzettiAndrea/ComfyUI-TRELLIS2) |
| TRELLIS.2 model files | 3D model weights and configuration | [Microsoft TRELLIS.2-4B](https://huggingface.co/microsoft/TRELLIS.2-4B) |
| Compatible image checkpoint | Image generation and text-to-3D's reference-image stage | Use the checkpoint required by your selected ComfyUI workflow |

## 2. Install and start ComfyUI

1. Use the official Portable guide above and choose the package matching your GPU. Desktop/manual installations are also available upstream, but the paths and commands below describe Portable.
2. Extract it outside Omnis's installation folder. This guide uses `C:\AI\ComfyUI_windows_portable` as an example; replace it with your actual extracted folder.
3. Start its supplied GPU launcher: `run_nvidia_gpu.bat`, `run_amd_gpu.bat`, or `run_intel_gpu.bat`, as applicable to the package you downloaded.
4. Wait until the server is ready, then open `http://127.0.0.1:8188`. Leave ComfyUI running while using Omnis's generation features.

ComfyUI has its own Python/backend environment. Install its node dependencies there, separately from Omnis's private runtime or `jarvis_env`. If the package's Python/PyTorch version is incompatible with a native TRELLIS dependency, follow the wrapper's supported environment instructions; installing another unrelated wheel is not a compatibility fix.

## 3. Install the compatible TRELLIS custom nodes

In ComfyUI's Manager/custom-node interface, search for **TRELLIS2** and select **PozzettiAndrea/ComfyUI-TRELLIS2**. Where supported, the Manager's Git URL option accepts:

```text
https://github.com/PozzettiAndrea/ComfyUI-TRELLIS2.git
```

Complete dependency installation, restart ComfyUI, and check its startup log for node import failures. The wrapper currently uses `comfy-env` and can download additional environment tooling. See the [Manager guide](https://docs.comfy.org/manager/overview) if Manager is missing, or use the manual method below.

For a fresh Portable installation, with [Git for Windows](https://git-scm.com/download/win) installed, these PowerShell commands adapt the wrapper's manual steps to Portable's Python. Edit the first path. If the node folder already exists, use its update instructions instead of cloning a second nested copy.

```powershell
$omnisComfyRoot = 'C:\AI\ComfyUI_windows_portable'
$omnisComfyPython = Join-Path $omnisComfyRoot 'python_embeded\python.exe'
if (-not (Test-Path -LiteralPath $omnisComfyPython)) {
    throw 'Set omnisComfyRoot to your extracted ComfyUI Portable folder.'
}
Set-Location -LiteralPath (Join-Path $omnisComfyRoot 'ComfyUI\custom_nodes')
git clone https://github.com/PozzettiAndrea/ComfyUI-TRELLIS2.git
if ($LASTEXITCODE -ne 0) { throw 'TRELLIS node download failed.' }
Set-Location -LiteralPath '.\ComfyUI-TRELLIS2'
& $omnisComfyPython -m pip install -r .\requirements.txt --upgrade
if ($LASTEXITCODE -ne 0) { throw 'TRELLIS node dependency installation failed.' }
& $omnisComfyPython .\install.py
if ($LASTEXITCODE -ne 0) { throw 'TRELLIS environment installation failed.' }
Set-Location -LiteralPath $omnisComfyRoot
```

Restart ComfyUI after these commands. Check the wrapper's current README if its installation method has changed.

## 4. Obtain the model weights and test inside ComfyUI

1. Load an example workflow supplied by that wrapper. Check that its TRELLIS model-loader and export nodes are available.
2. Run the model-loading step and permit the downloads requested by that external backend. In the reviewed wrapper implementation, `LoadTrellis2Models` fetches missing pipeline/model files into `ComfyUI\models\trellis2`, retaining their subfolders. Use the wrapper's instructions if your revision differs.
3. Allow any additional encoder/background-removal model setup required by the selected workflow. Follow the model provider's access/license instructions if prompted.
4. Run one simple image-to-3D example inside ComfyUI and verify that it writes a usable GLB. Use one isolated object and a real transparent background, or the supported removal node.

For image generation/text-to-3D, also install a compatible image checkpoint in `ComfyUI\models\checkpoints` and test that image workflow. TRELLIS weights are not LM Studio GGUF models or ordinary SD image checkpoints. Downloading a chat model does not complete this stage.

A visible node or “server online” status does not prove that model loading, GPU execution or GLB export succeeds. Resolve ComfyUI's own errors before testing through Omnis.

## 5. Point Omnis at your ComfyUI folders

The release reads these environment variables:

| Name | Example value | Purpose |
| --- | --- | --- |
| `COMFYUI_URL` | `http://127.0.0.1:8188` | Local ComfyUI API address |
| `COMFYUI_INPUT` | `C:\AI\ComfyUI_windows_portable\ComfyUI\input` | Your ComfyUI input directory |
| `COMFYUI_OUTPUT` | `C:\AI\ComfyUI_windows_portable\ComfyUI\output` | Your ComfyUI output directory |

**Configure the actual folders for this build:** the reviewed fallback input/output paths refer to a development installation. This is separate from LM Studio's address. Use the local loopback URL for this walkthrough.

Close Omnis first. The following PowerShell block sets your per-user configuration and launches Omnis with it immediately. Edit the first path; the input/output directories must already exist after ComfyUI setup.

```powershell
$omnisComfyRoot = 'C:\AI\ComfyUI_windows_portable'
$omnisComfySettings = @{
    COMFYUI_URL = 'http://127.0.0.1:8188'
    COMFYUI_INPUT = (Join-Path $omnisComfyRoot 'ComfyUI\input')
    COMFYUI_OUTPUT = (Join-Path $omnisComfyRoot 'ComfyUI\output')
}
foreach ($omnisComfyFolder in @($omnisComfySettings.COMFYUI_INPUT, $omnisComfySettings.COMFYUI_OUTPUT)) {
    if (-not (Test-Path -LiteralPath $omnisComfyFolder -PathType Container)) {
        throw "ComfyUI folder not found: $omnisComfyFolder"
    }
}
foreach ($omnisComfyEntry in $omnisComfySettings.GetEnumerator()) {
    [Environment]::SetEnvironmentVariable($omnisComfyEntry.Key, $omnisComfyEntry.Value, 'User')
    Set-Item -LiteralPath ('Env:' + $omnisComfyEntry.Key) -Value $omnisComfyEntry.Value
}
$omnisInstalledApp = Join-Path $env:LOCALAPPDATA 'Programs\RTS Technology\Omnis PreBeta\Omnis.App.exe'
if (-not (Test-Path -LiteralPath $omnisInstalledApp)) {
    throw 'Locate your installed Omnis.App.exe and launch it from this PowerShell window.'
}
Start-Process -FilePath $omnisInstalledApp
```

These are per-user settings, not Omnis model selections. For later Start Menu launches, sign out of Windows and back in, or restart Windows, so the launching process receives the updated environment. Repeat with the new paths if you move ComfyUI.

## 6. Check Omnis compatibility and run a small test

The automatic image-to-3D graph in this release expects these node IDs:

```text
LoadImage
LoadTrellis2Models
Trellis2GetConditioning
Trellis2ImageToShape
Trellis2ExportTrimesh
```

You can inspect registration in PowerShell while ComfyUI is running:

```powershell
$omnisComfyNodes = Invoke-RestMethod -Uri 'http://127.0.0.1:8188/object_info'
$omnisRequiredNodes = @('LoadImage', 'LoadTrellis2Models', 'Trellis2GetConditioning', 'Trellis2ImageToShape', 'Trellis2ExportTrimesh')
$omnisRequiredNodes | ForEach-Object {
    [pscustomobject]@{
        Node = $_
        Registered = ($null -ne $omnisComfyNodes.PSObject.Properties[$_])
    }
}
```

Missing IDs mean the automatic graph is not ready; different TRELLIS wrappers are not interchangeable. Even with every ID present, node input compatibility and actual generation still need testing. An advanced API-workflow fallback exists in the integration, but no separately validated custom workflow is supplied by this guide.

Keep LM Studio and ComfyUI running, open Omnis's 3D window, choose image-to-3D, and try a small job with an isolated reference. Check the readiness message and inspect the resulting GLB. Text-to-3D additionally needs the image-generation stage. The reviewed Omnis automatic graph requests 512 resolution; this is a starting test size, not a guarantee that the job fits your GPU.

## Limits and reporting

New texture baking and automatic creation of missing UV maps remain unavailable in Omnis's standard finishing stage. Existing materials may be preserved. A successful upstream textured workflow does not prove that Omnis applies that same workflow. Unity import is another separately configured stage.

If setup fails, report GPU/VRAM, Windows version, ComfyUI and node revisions, ComfyUI's Python/PyTorch versions, model download/import errors, and the failing stage. Keep the full ComfyUI startup/job log. These instructions and commands have been reviewed against source/documentation; no new Windows/GPU execution test was performed here.

## References

- [ComfyUI Portable](https://docs.comfy.org/installation/comfyui_portable_windows)
- [Custom-node installation](https://docs.comfy.org/installation/install_custom_node)
- [ComfyUI-TRELLIS2 wrapper](https://github.com/PozzettiAndrea/ComfyUI-TRELLIS2)
- [Microsoft TRELLIS.2 installation and requirements](https://github.com/microsoft/TRELLIS.2)
- [Microsoft model files](https://huggingface.co/microsoft/TRELLIS.2-4B)
