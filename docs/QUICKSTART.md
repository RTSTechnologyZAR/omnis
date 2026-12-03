# Getting started with Omnis Pre-Beta

## 1. Install the Windows application

Download `Omnis-0.9.0-prebeta-win-x64-setup.exe` from the repository's pre-beta release assets and run it. Windows 11 x64 is the initial test target.

Setup includes Omnis's private Python and .NET runtimes and handles the Microsoft runtime prerequisites when required. The WebView2 bootstrapper can need internet. The Omnis executable is unsigned; the release includes a SHA256 checksum for comparison with the downloaded file.

**Before launch:** if Smart App Control blocks this unsigned pre-beta, please follow the manual **Off** workaround in the [Windows setup guide](WINDOWS_SETUP.md). It explains the effect on all apps and the Windows-version limits on restoring protection. A trusted signed build is pending. Leave this setting unchanged if Smart App Control is inactive.

## 2. Prepare LM Studio

Install [LM Studio](https://lmstudio.ai/), download a compatible model, load it and start the local model server.

Omnis initially offers this API address:

```text
http://127.0.0.1:1234/v1
```

Use the address of your running server. LM Studio and model weights are external to the Omnis installer.

## 3. Select the models in Omnis

Launch Omnis from the Start Menu. In first-launch model setup, select **Load models**, choose the task models and save. Later changes are available under **File → Model settings…**.

| Setting | Example model | Purpose |
| --- | --- | --- |
| Chat | Qwen2.5-7B-Instruct | General conversation and explanations |
| Code | Qwen2.5-Coder-7B-Instruct or Qwen3-Coder-30B-A3B-Instruct | Coding assistance; choose a quantization that fits the machine |
| Vision, optional | A compatible model such as Qwen3-VL-8B or Qwen2.5-VL-7B-Instruct | Image understanding; requires the model/backend's vision support |

These are task-role examples, not a requirement to download every model. The names returned by LM Studio can include a provider prefix or other identifier.

Set Omnis's context value to match the loaded model's LM Studio context setting. Long prompts, history and attached source all consume that window. A larger model/context can need substantially more memory.

**Allow downloads for local memory and voice models** is off by default. It permits supporting model files to download when supported features need them. For semantic memory, an encoder turns text into vectors so Omnis can find related saved information by meaning. With downloads off and no cached encoder, that retrieval may be unavailable while ordinary chat/code use still works.

This checkbox does not install LM Studio, download its selected chat/code models, install ComfyUI/TRELLIS, or provision Piper's native executable and voices. Leave it off for basic chat/code testing; enable it if you want to set up supported optional features.

## 4. Run a small first test

Launch one Omnis instance from the Start Menu. If it reports **already running** or **API did not become ready**, follow the recovery steps in the [Windows setup guide](WINDOWS_SETUP.md). Installed users do not need Python or `dotnet run` commands.

1. Send a short greeting and confirm a model response.
2. Open a small test project and select one saved file.
3. Ask: “Explain this file briefly. Cite the file path and the relevant declarations.”
4. Check that any cited names and paths belong to the selected workspace.
5. For code examples, review the output and use an appropriate check before applying it.

Chat, Ask and Code are available. Agent, Planner and AI-controlled file modifications are disabled in this release. Manual editing remains available.

## Optional features

**ComfyUI and TRELLIS are separate installations.** Their compatible custom nodes and model weights must also be set up outside Omnis. Follow the [3D installation guide](3D_SETUP.md) for the download/install steps and connection checks; this setup is optional for basic chat/code.

Consult [Dependencies](DEPENDENCIES.md) for semantic memory, vision, voice, external language checks and the experimental image/3D setup. A model successfully answering text does not establish that those optional features are configured.

Application data is stored under:

```text
%LOCALAPPDATA%\Omnis\PreBeta
```

For connection problems, missing optional models or unfinished answers, see [Troubleshooting](TROUBLESHOOTING.md) and [Known issues](KNOWN_ISSUES.md).
