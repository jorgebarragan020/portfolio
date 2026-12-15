# InvitaPro — Event invitations over WhatsApp, made simple

**Type:** desktop application (macOS and Windows) with a small web backend · **Role:** design and full development
The source code is private.

## The problem

Sending personalized invitations to dozens or hundreds of guests by WhatsApp, then tracking who answered and how many
are coming, usually ends up in a messy spreadsheet and a lot of copy-paste.

## What it does

- Loads the guest list from an **Excel template** and supports 18 event types (weddings, birthdays, baby showers,
  graduations…) plus custom events.
- For each guest, one click opens the WhatsApp chat with a **personalized message** and copies the invitation
  (video or image) to the clipboard. **The user always presses Send**: the app never sends messages on its own.
- Tracks **RSVPs**: pasted replies are parsed into confirmations, seats and attendance figures.
- Generates the invitation image (three styles), statistics with charts and a **PDF event report**.
- Optional **event web page** where guests confirm attendance; answers sync back to the app.

## Architecture

```mermaid
flowchart LR
  X[Excel guest list<br/>openpyxl] --> C[Core logic<br/>no UI: messages, phones, links]
  C --> UI[Desktop UI<br/>Tkinter]
  UI -->|opens chat + copies media| WA[WhatsApp]
  UI <-->|publish / fetch RSVPs| WEB[Event page<br/>Cloudflare Workers]
  WEB --> D1[(D1)]
  WEB --> KV[(KV)]
```

- **Clean separation:** core logic (Excel, messages, phone normalization, links) has no UI dependency and is fully
  unit-tested; OS-specific code (clipboard, paste shortcut, previews) is isolated per platform.
- **Backend:** Cloudflare Workers with D1 and KV, with its own tests.
- **CI/CD:** GitHub Actions runs the tests on every change and builds the installers on demand; Windows build is a
  portable executable generated with PyInstaller.
- **Test data:** a generator creates a sample Excel with fictitious guests, so no real phone numbers are ever used
  in development.

## Key decisions

- **Human in the loop for sending.** Automating WhatsApp sending would risk account bans and spam; the app removes
  all the busywork but leaves the final click to the user.
- **Local-first.** Guest data stays on the user's computer; the web page is optional and only stores what guests
  submit.
