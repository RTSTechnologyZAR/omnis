# Changelog

## 0.9.0-prebeta — 2026-12-02

### First Windows installer

- Self-contained Windows x64 GUI and private Python backend runtime.
- First-launch LM Studio model selection, with later changes in model settings.
- User settings, conversation data and caches separated from replaceable application files.
- Chat, Ask and Code modes; Agent, Planner and AI source changes disabled.
- Supported source inspection, cross-language symbol lookup and focused function reports.
- Optional memory/voice model downloads, off by default.
- Packaged Playwright Chromium for browser checks in this build.
- External optional image/3D integration with documented experimental limits.

### Corrections included before packaging

- Tool-stub filtering now covers fenced code as well as paragraphs.
- Code-block sizing tests match the existing bounded scrolling layout.
- Specific source-routing, function-inventory and research-status corrections from pre-beta preparation are represented in the release source.
- Windows build/path and runtime-package restore issues were resolved during preparation.

### Validation

- User-reported installation on another PC, followed by demonstrated GUI/API startup, Qwen2.5-7B replies and bounded source inspection. Embedding setup and response-quality failures were also observed; this is a core smoke test, not full acceptance.
- 24 packaging tests and 99 GUI tests passed on the Windows build.
- Installer compilation completed successfully.
- Subsequent user testing exercised model setup, chat and editor/file viewing.

### Open issues

- LM Studio intent-embedding ID mismatch, speculative class-location answers, an unrelated image/3D prompt in a code answer, and answer-format noncompliance in second-PC testing.
- Windows Smart App Control can block startup of the unsigned installed executable; trusted signing and an affected-PC retest are pending.
- An already-running backend message can prevent startup; the dialog still displays development instructions. Recovery guidance is documented and needs an affected-PC retest.
- Reply cutoff when the loaded model's context window fills.
- Unreadable contrast in the nested editor Code Actions menu.
- Bounded/static source analysis and optional-feature setup limits.
- Further clean-machine and experimental 3D validation.

See [Known issues](docs/KNOWN_ISSUES.md) for the current detail.

### Documentation follow-up

- Added a [ComfyUI/TRELLIS installation walkthrough](docs/3D_SETUP.md), including separate backend/node/weight downloads, per-user folder configuration and readiness checks. No fresh Windows/GPU generation test is claimed.
- Added a [Windows setup guide](docs/WINDOWS_SETUP.md) with the user-requested interim Smart App Control workaround and its system-wide/version-dependent effects.
- Added Start Menu recovery steps and the backend log location for the already-running startup report.
