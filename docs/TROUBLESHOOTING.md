# Troubleshooting

## Windows Smart App Control blocks Omnis

The current pre-beta is unsigned. A tester's Windows dialog reports that `Omnis.App.exe` was blocked because its publisher could not be verified. This is an operating-system trust check before application startup; changing the LM Studio model or the optional memory-download setting does not resolve it.

For the current pre-beta, affected testers are asked to turn Smart App Control **Off** manually before retrying. Follow the [Windows setup guide](WINDOWS_SETUP.md), including its explanation of the system-wide effect and version-dependent re-enabling restrictions. Keep antivirus enabled. Smart App Control has no per-app exception; another Windows warning's “Run anyway” instructions do not apply here.

The release fix is a build signed using a valid code-signing certificate from a trusted provider, followed by a retest with Smart App Control enabled. The installed executable and other shipped executable code need review; signing only the outer installer does not sign `Omnis.App.exe`.

See Microsoft's [Smart App Control FAQ](https://support.microsoft.com/en-us/windows/security/threat-malware-protection/smart-app-control-frequently-asked-questions) and [developer signing guidance](https://learn.microsoft.com/en-us/windows/apps/develop/smart-app-control/code-signing-for-smart-app-control). If reporting this issue, include your Windows version, Omnis version, and the exact blocked filename. A successful signed-build retest has not yet been recorded.

## Omnis says it is already running or its API did not become ready

A supplied dialog shows the backend refusing startup through its single-instance check. Another Omnis process may still be running; the exact cause needs confirmation.

Close the error and every Omnis window, and stop any Omnis CLI/API terminal you started manually. If it persists or no other instance is visible, save your work and restart Windows. Start LM Studio's model server, then launch **Omnis Pre-Beta** once from the Start Menu.

The dialog currently includes development commands. Installed users should use the Start Menu; they do not need to run `py main.py` or `dotnet run`. If the failure returns after a restart, collect `%LOCALAPPDATA%\Omnis\PreBeta\data\gui-backend.log` and the exact message. Avoid deleting the lock or database to bypass the guard. Later second-PC screenshots show startup succeeded, but the exact recovery steps and recurrence behavior remain unconfirmed.

## LM Studio is disconnected or no chat models appear

1. Start LM Studio and its model server.
2. Load a compatible chat/code model.
3. Open **File → Model settings…** in Omnis.
4. Check the API address and select **Load models**.

The initial address is `http://127.0.0.1:1234/v1`. An embedding-only model is not a chat model.

## An answer stops in the middle of a sentence

The current release can fill the loaded model's context window before completing a reply. History, instructions and source excerpts share that context with the generated answer.

Ask for a shorter section, or start a fresh conversation containing the relevant code. Keep the Omnis context setting aligned with the actual LM Studio model setting. Increasing context requires additional memory and is not a guaranteed fit on every machine.

This is a confirmed pre-beta issue. Automatic output-space reservation and clearer truncation reporting remain follow-up work.

## The Code Actions submenu is white or difficult to read

The dark theme has a confirmed nested-menu contrast defect. Use normal editor controls/manual editing and chat guidance while it is affected. A focused theme correction is pending.

## Embeddings or semantic memory are unavailable

The embedding/encoder model is separate from the packaged Python libraries. With no cached model and optional downloads off, semantic retrieval may be unavailable while chat still works.

Review **File → Model settings…** and the optional download setting. An embeddings error needs its own diagnostic; it does not by itself establish that saved conversations were lost.

The second-PC log also confirms a separate LM Studio intent-embedding failure: Omnis requests `text-embedding-bge-m3` while the advertised alternative is Nomic. Match the client's ID to an available/loaded model, using `OMNIS_EMBEDDING_MODEL` if selecting an alternative, then restart the backend. The memory/voice checkbox alone does not configure that ID. If embedding health stays degraded, collect the backend log; the status indicator may require another encoder/health diagnosis. Successful embedding recovery has not yet been supplied.

## A class-location answer guesses paths or includes an unrelated prompt

Second-PC testing shows a class-location follow-up giving likely/example-style paths instead of verified declarations, with an unrelated geometry-reference PROMPT block inside the answer. Treat the suggested locations as unverified and ignore the generation block for that code task. Ask for a single exact declaration lookup with an existing file path and source coordinates, and inspect the result. Grounding and generation-example scoping fixes remain pending.

## A source lookup reports no matches

Check the active workspace, saved file, exact symbol spelling and reported language/parser coverage. Searches are bounded. A no-match result is not proof that the symbol is absent from every file in a large project.

## Image, voice or 3D features are unavailable

Check [Dependencies](DEPENDENCIES.md). A working chat model does not provision a vision model, native Piper assets or ComfyUI/TRELLIS. In the 3D finishing stage, new texture baking and automatic creation of missing UVs are not implemented.

For ComfyUI/TRELLIS, use the [installation walkthrough](3D_SETUP.md). Confirm the ComfyUI server is online, its custom nodes import successfully, model weights are present, and a workflow can export a GLB before trying Omnis. Configure the actual `COMFYUI_INPUT` and `COMFYUI_OUTPUT` folders and check the expected node IDs; installing a different wrapper or an image checkpoint alone does not complete image-to-3D setup.

## A Unity asset was copied but does not appear as an imported model

The handoff needs a recognized GLB/glTF importer and an Editor-side completion result. Check the importer and reported import status. File copying and completed import are separate stages.

## Report an issue

Use the repository's **Issues** tab and choose the bug-report form. Include the version, model, context setting, steps and exact error. Remove credentials and private project content before posting logs or screenshots publicly.
