# Notes for Sqiril Copilot

A Markdown and text editor app for [Sqiril Copilot](https://github.com/devaraj764/SqirilCopilot): write notes, docs and plain text with the Copilot beside you.

## What it will do

**Files:** `.md`, `.markdown`, `.txt`, and other plain text.

**Tools for the Copilot** (planned, names may change):

- `notes_read`: the note as blocks with stable ids
- `notes_apply`: replace, insert or delete blocks, shown as a diff before saving

**Your control:**

- Each Copilot change shows as a diff: keep or undo it
- Select text and ask about just that part

**Built on:** [Tiptap](https://github.com/ueberdosis/tiptap) (MIT) or [CodeMirror](https://github.com/codemirror/dev) (MIT); files stay plain Markdown.

## Who does what

| | This app | [File tools](https://github.com/devaraj764/sqiril-file-tools) |
|---|---|---|
| Job | Editing inside one document, by you and by the Copilot, with a screen | Work on files and folders in the background, no screen |
| Examples | Draft, rewrite a selection, fix grammar, turn notes into a table | Find, copy, move, rename, delete; make a new file from a request; convert between formats; PDF pages; pictures; zip |
| Your control | You see each Copilot change, keep it or undo it, and edit by hand | Changes are saved as a copy unless you say otherwise; anything that changes a file asks first |

Editing tools that File tools has today for these files (none: File tools does not edit text files; Sqiril itself already can) move here when this app ships.

## Status

Planned. Nothing here is installable yet, and the app is not on Sqiril's apps list.

It needs two things first:

1. **App screens in Sqiril Copilot**, so an app can show its editor in Sqiril's window (in a sandboxed frame) and its tools can act on the open document.
2. **[sqiril-app-sdk](https://github.com/devaraj764/sqiril-app-sdk)**, the shared code every Sqiril app uses: the folder rules, safe saving, a snapshot and undo for every Copilot turn, and the link between the editor screen and the Copilot.

## Licence

MIT, unless a part it is built on needs otherwise; that will be decided before the first release.
