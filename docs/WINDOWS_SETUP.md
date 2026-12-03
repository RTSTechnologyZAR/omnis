# Omnis 0.9.0 Pre-Beta — Windows Installation Guide

**RTS Technology · Updated 2 December 2026 · Windows x64**

Read this guide before starting the unsigned pre-beta. LM Studio and its chat/code models are separate downloads. **ComfyUI, compatible TRELLIS.2 custom nodes, and their model weights are also separate downloads for optional image/3D features.**

## If Windows Smart App Control blocks Omnis

For this unsigned pre-beta, **please turn Smart App Control off manually before testing if it blocks the installer or Omnis**. Use this workaround only if you trust the download source and accept the effect described below. If Smart App Control is already off, evaluating, or unavailable, no change is needed for this particular block.

**Before changing it:** this switches off Smart App Control for all apps, not just Omnis. Keep Microsoft Defender antivirus enabled. Recent Windows updates support turning Smart App Control back on, but older Windows versions can require a reset or reinstall to restore it. Check the warning shown on your PC before proceeding; do not assume this is a temporary per-app exception.

1. Open the Start Menu, search for **Windows Security**, and open it.
2. Select **App & browser control**.
3. Open **Smart App Control settings**.
4. Select **Off** and confirm the Windows prompt if you choose to proceed.
5. Retry the installer if it was blocked, or launch **Omnis Pre-Beta** once from the Start Menu if it is already installed.

These instructions concern a dialog that specifically names Smart App Control. A malware detection or another startup error needs its own diagnosis. This documented workaround has not yet been confirmed by a successful retest on the affected PC. The app remains unsigned; a trusted signed release is the longer-term fix. Turning Smart App Control back on may block the current unsigned build again.

## Normal first launch

1. Install Omnis using `Omnis-0.9.0-prebeta-win-x64-setup.exe`.
2. Install [LM Studio](https://lmstudio.ai/), download a compatible model, load it, and start its local server.
3. Launch one copy of **Omnis Pre-Beta** from the Start Menu.
4. In model setup, check the server address, select **Load models**, choose the chat/code models and save.
5. Match Omnis's context setting to the context configured for the loaded model in LM Studio.

The initial API address is `http://127.0.0.1:1234/v1`. Omnis starts its own backend; installed users do not need to run Python or `dotnet run` manually.

**Allow downloads for local memory and voice models** permits supporting model downloads, including the encoder used to search related saved information by meaning. It does not download LM Studio or its chat/code models. Leave it off for basic chat/code testing if you do not need those optional features.

## If embeddings report an error

The second-PC test contains a failed LM Studio request for `text-embedding-bge-m3`, while the downloaded embedding model list contains Nomic. This intent-embedding path must use a model ID that LM Studio actually has available and loaded. The current client defaults to BGE-M3; `OMNIS_EMBEDDING_MODEL` can select the actual alternative ID before Omnis's backend starts. A successful retest is pending.

This is separate from downloading a local memory encoder. The memory/voice download checkbox does not select the LM Studio intent-embedding model. If the status still shows **Embeddings ERROR** after matching the LM Studio model, collect the Omnis backend log to diagnose the remaining encoder/health issue. Ordinary chat can still reply while embeddings are degraded.

## Optional image generation and 3D installation

The Omnis installer does not install ComfyUI or TRELLIS. Install ComfyUI separately, add the compatible **PozzettiAndrea/ComfyUI-TRELLIS2** nodes in ComfyUI's environment, obtain their model weights, and test a workflow there before connecting Omnis. Image generation/text-to-3D also needs a compatible image checkpoint. These steps are not required for basic chat/code.

Follow the separate [ComfyUI and TRELLIS.2 installation walkthrough](3D_SETUP.md). It includes official download links, Manager/manual installation, model downloads, local server/folder configuration and readiness checks. Windows/GPU compatibility remains experimental and needs an actual generation test.

## If Omnis says it is already running or its API did not become ready

The supplied startup dialog includes an **already running** backend message. The single-instance check refused startup; another Omnis process may still be running. The screenshot alone does not prove the exact underlying cause.

1. Close the error dialog and all Omnis windows. Close any Omnis CLI/API terminal that you started manually.
2. If no other instance is visible or the message returns, save your work and restart Windows to clear normal leftover processes.
3. Start LM Studio, load the model, and start its local server.
4. Launch **Omnis Pre-Beta** once from the Start Menu and wait for startup.

The current error dialog still shows development commands such as `py main.py` and `dotnet run`. Installed users should follow the Start Menu steps above. Do not delete the instance-lock file or conversation database to bypass the message.

If it still fails after a restart, collect the exact error and this backend log:

```text
%LOCALAPPDATA%\Omnis\PreBeta\data\gui-backend.log
```

Remove tokens and private project content before sharing logs. Later second-PC screenshots show Omnis running after the initial failure, but the exact recovery steps and recurrence behavior have not been supplied.

## Microsoft references

- [Smart App Control FAQ](https://support.microsoft.com/en-us/windows/security/threat-malware-protection/smart-app-control-frequently-asked-questions)
- [App & browser control settings](https://support.microsoft.com/en-us/windows/security/windows-security/app-browser-control-in-the-windows-security-app)

Microsoft's current FAQ documents re-enabling on updated systems; its settings guidance also describes older reset/reinstall restrictions. Follow the behavior and warning for your Windows version.
