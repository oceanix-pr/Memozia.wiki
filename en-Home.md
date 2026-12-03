# Memozia Code Wiki

[简体中文](zh-CN-Home) · [繁體中文](zh-TW-Home) · **English**

Architecture and module navigation organized by task. See [AGENTS.md](https://github.com/oceanix-pr/Memozia/blob/main/AGENTS.md) for coding instructions and the [PRD](https://github.com/oceanix-pr/Memozia/blob/main/PRD.md) for product behavior and acceptance criteria. Verify implementation details against source code, `project.yml`, and current validation results; these pages are reference material, not instructions to load every document for every task.

## Project overview

Memozia uses Swift 6, SwiftUI, and SwiftData. Its main pipeline is:

```text
Record / import audio or video
→ System speech recognition / local WhisperKit / cloud Whisper transcription
→ Speaker diarization / voiceprint recognition
→ Chinese script normalization / dictionary correction
→ Encrypted text storage → LLM summary → Editable tasks
→ User-confirmed export to Apple Reminders
```

- Queueable processing work—model downloads, transcription, visual analysis, summaries, title refinement, and task extraction—goes through the global [TaskCenter](en-02-Architecture). The queue panel supports inspection, pause where supported, and cancellation. One-click processing is available from the list context menu, recording playback bar, and note task actions. It first previews the steps to run or skip and the scope of cloud data, then runs transcription → visual analysis for video → summary → task extraction in order. Completed steps are skipped unless retranscription is explicitly selected.
- Text, image, clipboard notes, and confirmed screenshots share `QuickNote`; screenshots are not a separate persistent entity. Chinese-interface text notes can use macOS voices to synthesize speech and export WAV/M4A; see [Views](en-11-Views), §8.1.
- Video entries preserve the original video and extracted audio. The Visual tab combines playback, cached keyframes, and manually initiated visual analysis on the transcription timeline.
- macOS integration includes the menu bar, global capture shortcuts, microphone and meeting-app mute detection, and Dock visibility.
- Files are authoritative and SwiftData is an index. Transient sessions browse without repairing files. An incomplete disk reconciliation pauses background processing. See [Sync and Security](en-08-Sync-and-Security) for encryption and remote-text privacy boundaries.
- Background summaries retain the approved model endpoint. A missing configuration or changed endpoint leaves the job pending with a visible error. See [Views](en-11-Views) for library navigation and draft preservation, and [Build and Run](en-13-Build-and-Run) for distribution checks.
- The app and its tests target macOS only. iOS support and the iOS Share Extension have been removed.

## Navigation

| Document | Use it for |
|---|---|
| [02 Architecture](en-02-Architecture) | Layers, data flow, startup, shutdown, background takeover, storage |
| [03 Data Models](en-03-Data-Models) | SwiftData entities, configuration, tasks, exports |
| [04 Audio Capture](en-04-Audio-Capture) | Microphone/system capture, segments, mixing, reference echo cancellation, mute detection |
| [05 Transcription and Diarization](en-05-Transcription-and-Diarization) | Engines, model catalog, cloud chunks, speakers, voiceprints, dictionary, caching |
| [06 AI Features](en-06-AI-Features) | SSE, summaries, video understanding, tasks, PII |
| [07 Screenshots and OCR](en-07-Screenshots-and-OCR) | Selection, annotation, pinning, image notes |
| [08 Sync and Security](en-08-Sync-and-Security) | Recovery, encryption, deletion, CloudKit boundaries |
| [09 System Integration](en-09-System-Integration) | Menu bar, shortcuts, windows, permissions, application updates |
| [10 ViewModels](en-10-ViewModels) | Business orchestration and state binding |
| [11 Views](en-11-Views) | Screens, interactions, UI components |
| [12 Dependencies](en-12-Dependencies) | SPM packages, system frameworks, dependency graph |
| [13 Build and Run](en-13-Build-and-Run) | Toolchain, commands, scripts, tests, debugging |
| [Development Guide](https://github.com/oceanix-pr/Memozia/blob/main/DEVELOPMENT_GUIDE.md) | Audio, concurrency, storage, and permission practices |
| [Technical Debt](https://github.com/oceanix-pr/Memozia/blob/main/docs/TECH_DEBT.md) | Open issues and regression scenarios relevant to the task |
| [Release Checklist](https://github.com/oceanix-pr/Memozia/blob/main/docs/RELEASE_CHECKLIST.md) | Distribution and open-source preparation |

## Maintenance

Update the affected chapters only. Maintain each fact in one primary place and link to it elsewhere. Locate code by file and symbol, not fixed line numbers, source line counts, or app build snapshots. Separate implemented behavior from pending work. Update the corresponding PRD acceptance criteria when behavior changes; historical passing checks do not establish current correctness.

English source documents live in `en/`; generated Traditional Chinese documents live in `zh-Hant/`, preserving executable examples and paths. Run `python3 docs/wiki/publish_wiki.py --output <wiki-checkout> --refresh-traditional` to render GitHub Wiki pages. Refreshing Traditional Chinese requires `opencc-python-reimplemented`. The generator validates local references, Wiki links, and code fences and supplies language navigation; it never commits or pushes automatically. Review changes and commit the main documentation and Wiki repositories separately. A new GitHub Wiki needs its first page created on the website before cloning.
