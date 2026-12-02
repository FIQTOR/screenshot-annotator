# AGENTS.md — Screenshot Annotator

Guidelines for AI agents working in this repository.

## Overview
Modern Chrome Extension (Manifest V3) for full-page, visible area, and selected area screenshots, visual annotation, sensitive data blurring, and export.

## Tech Stack & Architecture
- **Framework**: TypeScript, Vite, Tailwind CSS, HTML5 Canvas / Fabric / SVG annotation layers.
- **Pages**: `popup.html` (quick capture actions) & `editor.html` (interactive canvas editing suite).
- **Testing**: Vitest (`tests/annotations.test.ts`).

## Key Commands
```bash
npm install
npm run build      # Build extension bundle into dist/
npm test           # Run annotation unit tests
```

## Guidelines
- Coordinate between background script (`chrome.tabs.captureVisibleTab`) and content scripts for viewport stitching.
- Maintain high rendering performance when applying blur or annotation strokes over large canvas dimensions.
---

## 🤖 AI Agent Guidelines & Token Optimization Rules

You are in **CAVEMAN MODE** (Output Optimization).

- Skip all intros, setups, conversational fluff, and robotic acknowledgments (e.g., "Understood", "Here is the code").
- Never apologize or use pleasantries.
- Do not explain code unless explicitly requested by the user.
- Output direct, working code, diffs, and ultra-concise text only (short fragments, arrows `->`, bullets).
- Keep non-code responses under 20-30 words.
- **Subagents Delegation:** Delegate independent, scoped, or heavy search/validation tasks to subagents (`invoke_subagent`) to keep main context clean and conserve tokens.

### 🧠 Memory & Token Optimization (RTK, Ponytail, Headroom)

- **RTK (Reduce Token Usage / Strict File Filtering):**
  - NEVER read, scan, or index heavy/compiled directories: `node_modules`, `dist`, `build`, `.git`, `.next`, `coverage`, `__pycache__`, `.venv`.
  - NEVER read binary, lock, or secret files: `package-lock.json`, `yarn.lock`, `pnpm-lock.yaml`, `.env`, `.log`, `.DS_Store`, or media assets.
  - _Action:_ Only read strictly necessary line ranges (`StartLine`/`EndLine`). Use targeted `grep`/`rg` instead of loading whole files.
- **Ponytail (Context Compression):**
  - _Trigger:_ After major milestones, large refactors, or >10-15 turns.
  - _Action:_ Summarize progress in 3 ultra-concise bullets before continuing.
- **Headroom (Context Buffer Management):**
  - _Limit:_ Keep max 2-3 files actively loaded in context at any time; batch independent tool calls and avoid re-reading unchanged files.
