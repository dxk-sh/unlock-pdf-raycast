# Unlock PDF Changelog

## [Password Library and Windows Support] - {PR_MERGE_DATE}

- Added a PDF Passwords command with actions to reveal, add, edit, and remove entries stored in Raycast LocalStorage.
- Added a searchable icon/emoji choice when saving a password, including custom emojis from the system picker.
- Replaced password preferences with an optional QPDF Path preference.
- Added automatic qpdf detection for common macOS and Windows installation locations, with Homebrew and WinGet setup guidance.
- Added a native Windows PDF picker and fixed encryption detection for password-protected PDFs.
- Added an Output Filename Suffix preference, defaulting to `-unlocked`; leaving it blank replaces the original only after successful decryption.
- Preserved original PDFs when using a suffix and prevented overwriting existing unlocked copies.

## [Initial Version] - {PR_MERGE_DATE}
