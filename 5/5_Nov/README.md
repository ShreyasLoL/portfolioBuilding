# Activity 7: Simple Line Editor in C

A command-line text editor written in C that operates on a document one line at a time from the terminal.

## Team Members
- Shreyas (`R25EI041`) *(add teammates if done in a team)*

## Data Structure Choice & Trade-Off
- **Choice:** Dynamic array of `char *` pointers (`Document` struct with `lines`, `count`, and `capacity`, doubling capacity via `realloc`).
- **Trade-Off:** Provides O(1) random access by line number for `display`, `search`, and bounds checking, at the cost of O(n) pointer shifts on `insert`/`delete` (which is negligible for small documents and avoids the per-node pointer overhead and O(n) traversal of a linked list).

## Implemented Features
- **Core (4/4):**
  1. `insert <line_number> <text>` — Insert a line at a given position
  2. `delete <line_number>` — Delete a line at a given position
  3. `display` — Print all lines with line numbers
  4. `save <filename>` / `load <filename>` — Persist and reload `.txt` files
- **Bonus (2):**
  5. `search <word_or_phrase>` — Find all lines containing a substring
  6. `count` — Report total line and word counts

See [HELP.md](./HELP.md) for full command syntax and examples.

## Compile & Run

```bash
gcc LineEditor.c -o LineEditor
./LineEditor
```

On Windows (PowerShell):
```powershell
gcc LineEditor.c -o LineEditor.exe
.\LineEditor.exe
```
