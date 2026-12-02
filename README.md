<p align="center">
  <img src="assets/omnis-logo.png" alt="Omnis" width="128">
</p>

<h1 align="center">Omnis</h1>

<p align="center"><strong>A local AI assistant for understanding code and exploring projects.</strong></p>
<p align="center">Windows x64 · 0.9.0 Pre-Beta · RTS Technology</p>

[Windows setup](docs/WINDOWS_SETUP.md) · [Get started](docs/QUICKSTART.md) · [Requirements](docs/SYSTEM_REQUIREMENTS.md) · [Known issues](docs/KNOWN_ISSUES.md) · [Dependencies](docs/DEPENDENCIES.md) · [Release notes](releases/v0.9.0-prebeta.md)

## Before launching this unsigned pre-beta

**If Windows Smart App Control blocks Omnis, please turn it off manually before testing this build.** Read the [Windows setup instructions](docs/WINDOWS_SETUP.md) first: this changes protection for all apps, and restoring it depends on your Windows version. If Smart App Control is already inactive, no change is needed. Keep antivirus enabled. This is the interim workaround while trusted signing is pending.

## Meet Omnis

Omnis brings local-model conversations, a code editor and project inspection into one Windows desktop application. Connect it to LM Studio, open a project and ask questions about the source you are working with.

The first pre-beta focuses on **Chat, Ask and Code**. It is intended for early testers who want to help improve explanations, source lookup, model setup and everyday usability.

## What you can try

| Capability | Pre-beta experience |
| --- | --- |
| Chat and coding assistance | Discuss ideas, ask for code explanations and request example snippets using a locally served model. |
| Project inspection | Browse files and locate supported source declarations with paths and source coordinates. Coverage depends on the language and parser. |
| Code viewing and manual editing | Read source in the editor and work with formatted code blocks and copy controls. |
| Explicit checks | Use the checks supported by the installed tools and the existing approval flow. External compilers and SDKs may be required. |
| Optional vision, memory and voice | Extend the application with compatible models and assets. Each feature has additional setup requirements. |
| Experimental image and 3D workflows | Connect a separately configured ComfyUI/TRELLIS environment. See the documented generation, mesh, texture and Unity limitations. |

**Agent, Planner and AI-controlled source edits are disabled in this release.** Manual editor operations remain available.

## Download and start

1. Open this repository's **Releases** section and select **Omnis 0.9.0 Pre-Beta**.
2. Download `Omnis-0.9.0-prebeta-win-x64-setup.exe` from that release's assets.
3. Install Omnis and launch it from the Start Menu.
4. Install/start LM Studio, load a compatible model and select it in Omnis's model settings.

The application includes its own Python and .NET runtimes. LM Studio and model weights are separate downloads. Setup can install missing Microsoft prerequisites; internet may be needed. The current Omnis build is unsigned, and Windows Smart App Control has blocked the installed app on a test PC. See [startup troubleshooting](docs/TROUBLESHOOTING.md).

Follow the [quickstart](docs/QUICKSTART.md) for the model roles, connection address and first test.

## Optional image and 3D setup

**ComfyUI, compatible TRELLIS.2 custom nodes and their model weights are separate downloads; the Omnis installer does not install them.** Follow the [ComfyUI/TRELLIS installation guide](docs/3D_SETUP.md) for installation, model downloads, local folder configuration and a first connection test. Basic chat/code does not require these components. The 3D integration remains experimental.

## Hardware guidance

For chat/coding with a quantized 7B model, our provisional targets are **16 GB RAM to start**, or **32 GB RAM and a compatible 8–12 GB VRAM GPU** for more headroom. Use Windows 11 x64 and an AVX2-capable x64 processor. Model size and context length affect the actual requirements.

Read the [full hardware guidance](docs/SYSTEM_REQUIREMENTS.md) before choosing a model. 3D generation has separate backend requirements and remains experimental.

## Current known issues

- Embedding requests can fail when Omnis's configured embedding ID differs from the model available in LM Studio; chat may still work with degraded embedding health.
- Class-location follow-ups can suggest unverified paths, and an unrelated image/3D prompt appeared in an ordinary code answer during second-PC testing.
- Windows Smart App Control can block the unsigned `Omnis.App.exe` before startup. The [Windows setup guide](docs/WINDOWS_SETUP.md) describes the interim manual workaround; trusted signing and a startup retest with that protection enabled are pending.
- Startup may report that Omnis is already running. Close other instances, restart Windows if needed, and relaunch once from the Start Menu; see the recovery steps in the Windows setup guide.
- A detailed reply can stop mid-sentence when the model's context window fills. Shorter sections or a fresh conversation can help.
- The editor's nested **Code Actions** menu can show a white background with faint text in the dark interface.
- Source inspection is bounded; complex runtime behavior and unsupported syntax need separate verification.
- The 3D finishing stage does not bake new textures or automatically create missing UV maps.

See [Known issues and limitations](docs/KNOWN_ISSUES.md) for workarounds and the distinction between current implementation limits and older failures awaiting retest.

## Testing status

The Windows build passed **24 packaging tests and 99 GUI tests** and produced the setup executable. Subsequent user testing exercised model setup, streamed conversations and editor/file viewing. The user also reports successful installation on another PC; its later screenshots/logs demonstrate GUI/API startup, local Qwen2.5-7B replies and bounded source inspection, with degraded embeddings and the response-quality issues above.

Broader clean-machine acceptance, restart persistence, upgrade/uninstall behavior, optional integrations and end-to-end 3D generation still need testing. The second PC's exact startup recovery steps and hardware specification were not supplied. Model-generated explanations and suggested code should be checked against the actual source and appropriate runtime tests.

## Help improve Omnis

Use this repository's **Issues** tab to report a bug or suggest a feature. Include the Omnis version, Windows version, model, steps to reproduce and the exact error or screenshot when available.

Start with the [feedback guide](CONTRIBUTING.md) and [troubleshooting notes](docs/TROUBLESHOOTING.md).

---

Built by **RTS Technology**.
