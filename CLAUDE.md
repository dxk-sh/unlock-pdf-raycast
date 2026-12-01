# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev        # Run in development mode (Raycast)
npm run build      # Build the extension
npm run lint       # Lint with ESLint
npm run fix-lint   # Lint and auto-fix
npm test          # Unit tests and integration tests with a local qpdf executable
npm run publish    # Publish to Raycast Store
```

## Architecture

This is a Raycast extension for macOS and Windows that removes password protection from PDFs using `qpdf` and manages a library of saved passwords.

**Commands:** `src/unlock-pdf.ts` (no-view) loads saved passwords, resolves qpdf and PDF paths, checks encryption, and unlocks each PDF. `src/list-passwords.tsx` is the PDF Passwords view, with actions to reveal, add, edit, and remove entries. The add and edit actions share `src/components/password-form.tsx`.

**`src/lib/pdf-path.ts`** — on macOS, uses selected Finder PDFs or an AppleScript file picker. On Windows, uses a native multi-file dialog via Windows PowerShell and Windows Forms, returning UTF-8 JSON paths.

**`src/lib/qpdf-path.ts`** — validates the optional extension-wide `qpdfPath` preference, or detects common Homebrew, MacPorts, Windows installer (including versioned directories), WinGet, Scoop, Chocolatey, and PATH locations. It validates candidates with `--version` and supplies platform-specific install instructions. An invalid custom path is reported without falling back.

**`src/lib/output-path.ts`** — builds output filenames using the optional extension-wide `outputSuffix` preference, defaulting to `-unlocked`. Preserve an explicitly empty string: it means keeping the original filename. Reject path separators and invalid filename characters in suffixes.

**`src/lib/qpdf.ts`** — uses qpdf's `--is-encrypted` status check without needing a password. `unlockPdf` tries an empty password followed by saved passwords, using a temporary directory next to the input and copying to the suffixed output without overwriting existing copies. With a blank suffix (identical input/output paths), it preserves file permissions and renames the decrypted temporary file over the original only after qpdf succeeds. Temporary files are cleaned after success or failure. Passwords are passed via stdin (`--password-file=-`), never through a shell or command-line argument.

**`src/lib/passwords.ts`** — saves each named password as a JSON entry under a `pdf-password:<UUID>` key in Raycast LocalStorage, with an optional icon (a Raycast Icon value or a single emoji). It preserves exact password values, rejects line breaks/nulls and duplicates, and lists entries by creation time. Icon choices use a native Form.Dropdown in Add Password; custom emojis use a text field with system picker instructions. Existing entries without icons fall back to Icon.Key. Passwords are hidden by default in the UI. No passwords are stored in extension preferences; users upgrading from the old preference must re-add them.

**Dependency:** install qpdf with `brew install qpdf` on macOS or `winget install --id QPDF.QPDF --exact` on Windows, or configure a custom executable path. No additional JavaScript runtime dependencies are needed for tests; they use Node's test runner and TypeScript's transpiler with Raycast API mocks.
