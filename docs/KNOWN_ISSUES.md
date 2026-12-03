# Omnis 0.9.0 Pre-Beta — Known Issues and Limitations

**Updated: 2 December 2026 · Windows x64**

Omnis is an early testing release. The confirmed issues below were observed in the supplied Windows tests; the following sections cover additional analysis limits and setup requirements.

## Confirmed issues from the latest test

| Issue | Observed behavior | Workaround/status |
| --- | --- | --- |
| **Windows Smart App Control can prevent Omnis from starting** | A supplied installation-test screenshot shows Windows blocking `Omnis.App.exe` because it cannot verify the publisher. The current pre-beta is unsigned. | For this pre-beta, affected testers can manually turn Smart App Control off after reviewing the system-wide effect and their Windows version's re-enabling restrictions. There is no per-app exception. A trusted signed build and a startup retest with Smart App Control enabled remain pending. |
| **Startup can report “already running”; the dialog includes development instructions** | A supplied screenshot shows “Omnis API did not become ready” with repeated “Omnis is already running” backend messages and instructions to run the app from source. Later screenshots in the second-PC test show startup succeeded. | Close all Omnis windows and any manually started Omnis terminal; if it persists, save work and restart Windows. Start LM Studio's server, then launch Omnis once from the Start Menu. Collect `data/gui-backend.log` from the Omnis user-data folder if it returns. Exact recovery steps and the lock cause remain unconfirmed. |
| **Embedding model selection can disagree with LM Studio** | A second-PC log shows an embedding request for BGE-M3 failing while LM Studio lists Nomic. Chat replies still complete, and the GUI displays degraded embedding health. | Match the intent client's configured embedding ID to an available/loaded model; its default is `text-embedding-bge-m3`, with an `OMNIS_EMBEDDING_MODEL` override. Local memory encoders have separate requirements. A successful embedding retest is pending. |
| **Class-location follow-ups can suggest unverified names and paths** | A Java class-location question receives likely/example-style paths that differ from the preceding source-backed report, rather than verified declarations. | Ask for one exact class lookup with the existing file path and line coordinates, then inspect the result. Treat guessed locations as unverified. A source-grounded follow-up correction is pending. |
| **An unrelated image/3D prompt can appear in an ordinary code answer** | The second-PC test shows a geometry-reference PROMPT block inside a Java class-location response. | Ignore that block for the code task. Scoping of generation examples and a focused regression check remain follow-up work. |
| **Requested answer length/format is not always followed** | A request for one paragraph receives a heading, feature list and closing paragraph. | Request a shorter rewrite and verify the content. This observation is separate from context-limit truncation. |
| **A detailed reply can end mid-sentence when the model's context fills** | A follow-up asking for more detail about “step 2” stopped before completing its explanation. The model server reached its configured context limit. | Ask for shorter sections, or start a fresh conversation with the relevant code. Output-space reservation and a clearer truncation notice remain follow-up fixes. |
| **Editor Code Actions submenu has unreadable contrast** | The nested menu opens with a white background and very faint action text in the dark interface. | Use the normal editor controls/manual editing and chat guidance while this menu is affected. A focused menu-theme correction is pending. |

**Interim Smart App Control workaround:** if this specific Windows dialog blocks the unsigned pre-beta, affected testers are asked to select **Off** under **Windows Security → App & browser control → Smart App Control settings** before retrying. This affects all applications. Keep antivirus protection enabled. Re-enabling depends on the Windows version and updates; older systems can require a reset/reinstall. See Microsoft's [Smart App Control FAQ](https://support.microsoft.com/en-us/windows/security/threat-malware-protection/smart-app-control-frequently-asked-questions) and [settings guidance](https://support.microsoft.com/en-us/windows/security/windows-security/app-browser-control-in-the-windows-security-app). The second-PC test later reaches startup, but its Smart App Control state and exact recovery steps were not supplied; trusted signing remains the longer-term fix.

## Second-PC test scope

The user reports successful installation on another PC. Later screenshots demonstrate the local API, model replies, a project tree and a bounded source report. The new log's five model tasks show no truncation flags; it does not resolve the earlier cutoff bug. Main replies on that machine ran at roughly 3–4 generated tokens per second. Hardware details and the startup recovery sequence were not supplied. Optional features, restart persistence and upgrade/uninstall remain unverified.

## Analysis and research

| Issue | What you may encounter | Suggested approach |
| --- | --- | --- |
| **Incomplete explanations of complex code** | General explanations and comparisons can misinterpret complex HTML/CSS behavior or dependency relationships. Reading a declaration does not prove how the program behaves when run. | Ask about one file or function at a time. Check the cited source and use an appropriate runtime or browser check for behavior. |
| **Partial symbol coverage** | Verified lookup does not fully model dynamic definitions, indirect function aliases or scripts embedded inside HTML. Some languages or syntax forms may be reported as unparsed. | Review the reported language coverage. Use standalone source files for supported lookups and inspect uncovered code separately. |
| **Search and report limits** | Large projects can exceed scan budgets or report display limits. A no-match result does not establish that a symbol is absent from the entire project. | Narrow the request to a specific path or symbol and read the coverage notices. |
| **Request wording affects report selection** | Function-only reports recognize specific English requests. Other wording can produce a broader inventory than intended. | Try: “Read `<file>`. List only named functions and variables directly initialized with functions. Cite file paths and line numbers.” |
| **Documentation research may return no verified sources** | Network, provider or page-retrieval failures can leave a research request without fetched documentation. Coverage also varies by technology and topic. | Check the reported retrieval status and diagnostics. Retry when the source is reachable; an attempted request is not verified documentation. |

## 3D modeling and asset generation — experimental

3D generation, mesh finishing, texturing and Unity import are separate stages. A successful GLB export does not establish that every later stage completed. Earlier live generation failures below still need a retest in the installed release.

| Issue | Release status | Suggested approach |
| --- | --- | --- |
| **New texture baking is unavailable in the finishing stage** | The current stage records texture status but does not bake or write a new textured GLB. Existing materials/textures can be preserved through supported paths; generating geometry does not guarantee a newly textured asset. | Inspect the texture status. Use a 3D editor for new UV/texturing work. |
| **Missing UV maps are not automatically created** | The pipeline inspects and preserves supported existing UVs. Detecting an optional unwrap library does not trigger automatic unwrapping. Missing or partial UVs can block texturing. | Check UV status and create or repair UVs separately when required. |
| **Background walls, slabs or unwanted geometry** | The full-frame foreground-mask fallback can reconstruct the background as part of the object. This fallback remains in the current code. | Use an isolated single-object reference with a real alpha channel, or configure the supported background-removal node. |
| **Low-poly output can remain above the intended face budget** | Some preservation paths skip simplification, including meshes with multiple material primitives. Other safeguards can retain a higher-detail valid result. | Check actual face counts and optimization diagnostics; further manual cleanup may be needed. |
| **Reference images can produce inaccurate geometry** | Ambiguous, multi-panel or background-heavy references produced weak shapes in development. Hidden surfaces and thin details may reconstruct poorly. | Use one clear view of one isolated object. Review generated text-to-3D reference images before conversion. |
| **Holes, fragments or distorted meshes** | Reported in earlier live generation/optimization runs. Repair and invalid-simplification safeguards exist in the current source, but this installer has no new live retest confirming those examples are resolved. | Inspect the mesh and its geometry diagnostics before using it in a project. |
| **Intel Arc/XPU generation failures** | Earlier TRELLIS runs encountered backend resource errors and CUDA-dependent component limitations. CPU geometry extraction succeeded in some runs, so support varies by stage and backend. Current installed-build reliability remains unverified. | Use a separately validated ComfyUI/TRELLIS configuration and include the failing stage/backend in a bug report. |
| **Reference generation may use a different backend** | If FLUX weights are absent, the reference-image path can fall back to an installed SD checkpoint. Output quality can differ. | Check the backend/fallback notice and inspect the reference before generating the mesh. |
| **Unity handoff may stop before import** | The integration requires a recognized GLB importer and an Editor-side result. Copying a GLB into the project is not confirmation that a model or prefab imported successfully. | Check the importer and Unity import status. Full installed-release handoff still needs validation. |

## Setup and feature limits

- **LM Studio and chat models are separate downloads.** Start the LM Studio server, load a model and select it in Omnis’s model settings before expecting model responses.
- **The optional downloads checkbox covers supporting models.** “Allow downloads for local memory and voice models” permits model files to be fetched when supported features need them. Memory encoders turn text into vectors for finding related saved information. This setting does not install LM Studio or download its selected chat/code models.
- **Semantic memory depends on its encoder model.** If the model is not cached and optional downloads are off, semantic search is unavailable. Ordinary saved conversations and semantic retrieval are separate features. Enable the optional downloads in **File → Model settings…** if semantic retrieval is needed.
- **Voice and image/3D features require additional assets.** Native Piper voice files and ComfyUI/TRELLIS components are outside the basic installer. These features require their own setup.
- **Some development checks need external tools.** Node, Git and language SDKs are not supplied by the installer. Availability depends on the test machine.
- **Agent, Planner and AI-controlled source edits are disabled for this release.** Chat, Ask and Code are the public modes. Manual editor operations remain available; tools permitted by the release still use their existing approval flow.
- **Installation is not fully offline.** A missing WebView2 runtime can require internet, and Microsoft runtime installation may require administrator approval. The Omnis installer is unsigned.
- **Windows 11 x64 is the initial test target.** Startup/model setup, chat and editor/file viewing have now been exercised in the reported Windows test. Other operating systems/Windows versions and clean-machine, upgrade and reinstall behavior still need validation.

## Reporting a bug

Include the Omnis version, Windows version, model name, steps to reproduce, expected and actual behavior, and any screenshot or exact error text. For source-analysis problems, include the project language and the relevant file or symbol name.

Thank you for helping test Omnis Pre-Beta — RTS Technology.
