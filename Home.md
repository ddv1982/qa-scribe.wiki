# QA Scribe

![Rust](https://img.shields.io/badge/Rust-000000?style=flat&logo=rust&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Shell](https://img.shields.io/badge/Shell-4EAA25?style=flat&logo=gnubash&logoColor=white)

QA Scribe helps QA engineers capture testing evidence, create Findings or test cases, and copy useful output into their reporting tool. QA Scribe stores Notes and saved output locally. AI generation is optional; ordinary creation needs no AI account.

## What it does

QA Scribe collects Notes, Findings, Drafts, screenshots, logs, API responses, and context in a local Session Library. The product language comes from `CONTEXT.md`, while the current implementation is described in `README.md` and split across `crates/qa-scribe-core`, `src-tauri`, and `frontend`.

## Main entry points

| Area | Where to start | Purpose |
| --- | --- | --- |
| Desktop app | `src-tauri/src/main.rs` | Opens the app-data directory, SQLite database, Tauri state, and command handler. |
| Rust core | `crates/qa-scribe-core/src/lib.rs` | Exports domain, storage, services, attachments, AI, and generation modules. |
| React renderer | `frontend/src/App.tsx` | Mounts `AppShell` with the controller from `frontend/src/app/useAppController.ts`. |
| Smoke harness | `crates/qa-scribe-app/src/main.rs` | Runs a non-GUI workflow for storage, attachments, generation context, drafts, and findings. |
| Release tooling | `.github/workflows/release.yml` | Builds signed desktop artifacts and Linux package repository assets. |

## Quick links

- [Download the English video overview directly (MP4)](https://raw.githubusercontent.com/wiki/ddv1982/qa-scribe/overview.mp4).
- [Video overview](video-overview.md) has the video download, captions, and source links.
- [Architecture](overview--architecture.md) explains how the renderer, Tauri bridge, core service layer, SQLite, files, and provider CLIs connect.
- [Getting started](overview--getting-started.md) walks through installation, evidence capture, a Finding, Copy, and reopening saved work.
- [Features](features.md) covers Sessions, rich records, managed attachments, AI-assisted Testware, and settings.
- [Rust core](systems--rust-core.md) and [Frontend shell](systems--frontend-shell.md) are the main subsystem pages.
