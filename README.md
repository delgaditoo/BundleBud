# BundleBud

**A desktop app that finds duplicate files in a folder and cleans them up safely.**

<!-- TODO: add a screenshot: ![BundleBud](docs/screenshot.png) -->


## What it does

1. Pick a folder. BundleBud scans it recursively and skips noise like `node_modules`, `.git` and `.next`.
2. It hashes every file (SHA-256, streamed) and groups identical content, so renamed copies are caught too. Very large files are skipped in the MVP.
3. You review a plan: which copy to keep, which to archive, which to send to the trash.
4. On execute, files are moved, never hard-deleted (the OS trash is used), and a JSON report of every action is written to the app data folder so you can undo by hand.

## Tech stack

Electron (main process does all file-system work over IPC) · React · Vite · Tailwind CSS

## Run locally

```bash
npm install
npm run dev     # starts Vite on :5173 and launches Electron
npm run build   # production build with electron-builder
```

### Troubleshooting

- Electron opens but shows no window: make sure the Vite dev server is up at http://localhost:5173.
- Electron fails with a Node-mode error: make sure `ELECTRON_RUN_AS_NODE` is not set.

