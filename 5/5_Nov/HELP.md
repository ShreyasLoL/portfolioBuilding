# Simple Line Editor — Command Reference (`HELP.md`)

All commands are typed at the `editor> ` prompt. Line numbers are **1-indexed**.

## Core Commands

### `insert <line_number> <text>`
Inserts `<text>` at `<line_number>`, shifting existing lines down.
- **Valid range:** `1` to `current_lines + 1`
- **Example:**
  ```text
  editor> insert 1 Hello, world!
  Line inserted successfully.
  editor> insert 2 This is line two.
  Line inserted successfully.
  ```

### `delete <line_number>`
Removes the line at `<line_number>`, shifting subsequent lines up.
- **Valid range:** `1` to `current_lines`
- **Example:**
  ```text
  editor> delete 1
  Line deleted successfully.
  ```

### `display`
Prints all lines in the document with their 1-indexed line numbers.
- **Example:**
  ```text
  editor> display

  ----- DOCUMENT -----
  1: This is line two.
  --------------------
  ```

### `save <filename>`
Writes the current in-memory document to `<filename>` (one line per line).
- **Example:**
  ```text
  editor> save notes.txt
  Document saved to notes.txt.
  ```

### `load <filename>`
Reads lines from `<filename>` and appends them to the in-memory document.
- **Example:**
  ```text
  editor> load notes.txt
  Document loaded from notes.txt.
  ```

## Bonus Commands

### `search <word_or_phrase>`
Searches every line in the document for `<word_or_phrase>` and prints matching line numbers and text.
- **Example:**
  ```text
  editor> search line two
  Found on line 1: This is line two.
  ```

### `count`
Reports the total number of lines and words in the document.
- **Example:**
  ```text
  editor> count
  Lines: 1
  Words: 4
  ```

## Utility Commands

### `help`
Displays the built-in command summary inside the terminal.

### `quit`
Frees all allocated memory and exits the editor.
