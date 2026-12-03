# Omnis 0.9.0 Pre-Beta — Dependencies

**Windows x64 release · 2 December 2026**

For basic local chat and coding, install Omnis, install LM Studio, load a compatible chat/code model and select it in Omnis. The Python and .NET runtimes used by the application are bundled.

## End-user checklist

| Dependency | Used for | How it is supplied |
| --- | --- | --- |
| Windows x64 | Running this installer and WPF application | Windows 11 x64 is the initial test target. |
| LM Studio | Serving the chat/code models | Separate installation. Start its local server and configure the address in Omnis. |
| At least one compatible chat/code model | Model responses | Download/load separately in LM Studio; model weights are outside the installer. |
| Microsoft Edge WebView2 Runtime | Embedded browser/preview controls | Setup checks for it and invokes Microsoft's bootstrapper if missing; that installation can need internet. |
| Microsoft Visual C++ x64 Redistributable | Native runtime libraries | Setup includes Microsoft's prerequisite installer; an installation/update may request elevation. |
| Compatible graphics driver/runtime | Hardware acceleration where supported by the selected model backend | Part of the user's machine/backend setup; support is backend-specific. |

The default LM Studio API address offered by model setup is `http://127.0.0.1:1234/v1`. Use the address of the server actually running on the test machine.

## Optional feature dependencies

| Feature | Additional dependencies | Installation status |
| --- | --- | --- |
| Image understanding/reference quality checks | A compatible vision-language model and its backend support | Model setup is separate. A plain text-only model is not a substitute for a vision model. |
| Semantic memory/search | The configured embedding/encoder model weights | Optional model download or an existing local cache. Downloads are off by default in installed setup. |
| Intent embeddings through LM Studio | An embedding model matching the intent client's configured ID | The client defaults to `text-embedding-bge-m3`; `OMNIS_EMBEDDING_MODEL` can select an actual alternative ID. A second-PC request failed when the available model was Nomic. This is separate from the locally cached memory encoder and needs a successful retest. |
| Speech recognition | Whisper model weights for the packaged faster-whisper backend; functioning audio input | Separate model download/cache and an available microphone. |
| Spoken output | Native Piper executable and matching voice/model assets | Separate assets. A packaged Python distribution named `piper` does not establish that the required speech executable and voices are present. |
| Image generation | Running ComfyUI, a compatible workflow/nodes and model files such as an appropriate FLUX or SD checkpoint | External backend installation; choose the model/workflow actually configured. |
| Image-to-3D | Running ComfyUI, compatible TRELLIS.2 custom nodes or configured API-format workflow, matching model weights and backend dependencies | External installation in a separately configured environment. ComfyUI/TRELLIS is not provisioned by the Omnis installer. |
| Text-to-3D | Image-generation requirements plus the image-to-3D requirements | Requires both stages. Missing FLUX weights can cause the implemented reference-image path to use an available SD checkpoint instead. |
| Foreground/background removal for 3D | A supported removal node/model, or a supplied image with a real alpha channel | Conditional. The full-frame fallback can reconstruct background geometry. |
| Unity handoff | Unity Editor, a valid Unity project and a recognized GLB/glTF importer, such as glTFast or UnityGLTF | Separate project setup. Editor-side completion must be checked. |
| Git inspection/workflows | Git executable | Separate installation when needed. |
| JavaScript/TypeScript and other external checks | Node.js or the relevant language compiler/SDK, as required by the requested check | Separate installation. Bundled parser packages do not supply all external compilers. |
| C# build/run checks | A suitable .NET SDK for the code being checked | Separate installation for those checks. This differs from the self-contained .NET runtime bundled to launch Omnis. |

Omnis offers **File → Model settings… → Allow downloads for local memory and voice models**. This permits the applicable model downloads; it does not install LM Studio, ComfyUI, TRELLIS, Piper's native executable or arbitrary GPU toolchains.

The exported ComfyUI development launcher used `127.0.0.1:8188`. Its developer-specific filesystem path is not a portable user dependency or an installer-provisioned server.

## Installing the optional ComfyUI/TRELLIS backend

ComfyUI, the compatible TRELLIS.2 node extension, and model weights are separate installations. Use the [ComfyUI and TRELLIS.2 setup guide](3D_SETUP.md) for download links, installation commands, external model setup and an Omnis connection test. This route is optional for chat/code and remains experimental on Windows.

Configure `COMFYUI_URL`, `COMFYUI_INPUT` and `COMFYUI_OUTPUT` for the actual local backend and folders. The reviewed release has development-specific input/output fallbacks; the guide supplies per-user configuration steps. Omnis's memory/voice download checkbox does not provision this external environment.

## Included in the Omnis package

| Group | Included components |
| --- | --- |
| Application runtime | Private 64-bit Python 3.11 runtime; self-contained .NET 10 Windows application runtime |
| Local API | FastAPI, Uvicorn, Pydantic, HTTP/network helpers |
| AI and semantic tooling | PyTorch, Transformers, Sentence Transformers, FAISS, ONNX Runtime and supporting libraries |
| Source inspection | Tree-sitter and captured Python/JavaScript/TypeScript/C# support, CSS parsing helpers and packaged check libraries |
| Mesh processing | NumPy, SciPy, trimesh and fast_simplification, plus Omnis's mesh-processing code |
| Voice support libraries | faster-whisper, CTranslate2, sounddevice and other captured support distributions; optional model/native assets remain separate |
| Browser checks | Playwright and the Chromium binaries downloaded during this successful build |
| GUI libraries | AvalonEdit, WebView2 integration, NAudio and Roslyn-based code-analysis libraries |

The captured Python baseline contains **109 distributions**. [BUNDLED_PYTHON_PACKAGES.txt](BUNDLED_PYTHON_PACKAGES.txt) lists their recorded versions. It is an inventory of the build baseline, not a universal command for rebuilding another operating system or Python environment.

The export recorded Python **3.11.0**; the build script accepts a compatible 3.11 patch release and records the actual interpreter bundled. The definitive per-build package inventory and file hashes are produced during runtime staging/sealing.

## Build-machine dependencies

For rebuilding from source, the packaging workflow additionally requires:

- The working Omnis Python 3.11 x64 environment with the expected captured dependencies.
- .NET SDK 10 or later for the current WPF project.
- Inno Setup 6.3 or later.
- Access to package downloads for restore, Playwright's matching Chromium build and Microsoft's prerequisite installers.

These build tools are separate from the requirements for launching the installed application.

## 3D capability boundary

Installing the external 3D dependencies does not establish that every stage is implemented or validated. In this release, the standard finishing stage does not bake new textures and missing UV maps are not automatically unwrapped. Successful mesh export and successful Unity import are separate results. See [Known issues](KNOWN_ISSUES.md) for current limits and historical failures awaiting installed-build retesting.

## Evidence used

- Windows build-kit packaging README, expected Python inventory, build script and setup definition.
- Captured application `.csproj` files and dependency declarations in `Omnis_Installer_Inputs-20261201-162719-186225.zip`.
- Installed model-setup implementation and the captured ComfyUI development launcher.
- Current ComfyUI, texture, UV/material and Unity integration source reviewed for the release notes.

This list describes the release package and its feature dependencies. It is not a claim that all optional integrations have passed a clean-machine end-to-end test.
