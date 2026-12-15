# ACTIA — Meetings that turn into action

**Type:** cross-platform desktop application (macOS and Windows) · **Role:** design and full development
**Releases:** [actia-releases](https://github.com/jorgebarragan020/actia-releases) (the source code is private)

## The problem

Organizations must produce formal minutes for every meeting on their own Word template. Writing them by hand from a
recording takes hours, and generic transcription tools return a transcript, not a finished document.

ACTIA takes a recording from Teams, Meet or any audio/video file and returns **the completed minutes on the
organization's own .docx template**.

## How it works

```mermaid
flowchart LR
  R[Recording<br/>audio / video] --> F[FFmpeg<br/>audio extraction]
  F --> W[whisper.cpp<br/>local speech-to-text]
  W --> T[Transcript]
  T --> A[Analysis<br/>map-reduce over the transcript]
  A --> D[Template filler<br/>anchor-based cell map]
  D --> O[Minutes .docx]
```

- **Desktop shell:** Electron (main process + preload) with a React + TypeScript + Vite interface.
- **Worker:** Python 3.11 packaged with PyInstaller; it talks to Electron through a line-delimited JSON event
  protocol, and also runs from the terminal without the UI.
- **Speech-to-text:** whisper.cpp and FFmpeg compiled statically and shipped inside the app: users install nothing
  (no Python, Node or FFmpeg).
- **AI providers:** pluggable; works with an external provider or fully offline with a local model (Ollama).

## Key decisions

- **Privacy by design.** Recording, audio and transcript are always processed locally. With an external AI provider
  only the transcript text leaves the machine; in local mode nothing does.
- **Fill the template, never rebuild it.** The app opens a copy of the original .docx and writes cell by cell, so
  the organization's formatting is preserved exactly.
- **Anchor-validated cell map.** Before writing a cell, the filler checks the label next to it (e.g. that the
  adjacent cell says "DATE:"). If the template changes, the process stops instead of writing in the wrong place.
- **Honest output.** When the analysis is unsure about an owner or a decision, the minutes are marked for review
  rather than inventing data.
- **Large model downloaded on demand** (1.6 GB, with user consent) to keep the installer small.

## Quality and delivery

- 92 automated backend tests (document writing, pipeline and analysis, including tolerance to malformed LLM responses), linting with ruff and type checking with mypy.
- End-to-end tests of the packaged app with Playwright, visual comparison and accessibility checks (axe-core).
- Build pipeline that verifies the compiled worker matches the target OS before packaging with electron-builder.
