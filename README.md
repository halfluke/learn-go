> **Archived:** Development continues in the **LEARN-LANGUAGES** monorepo under `go/`.
> A public successor repository may be published later as `halfluke/learn-languages`.

# Learn Go TUI

An interactive terminal-based Go learning platform with chapters, exercises, code validation, and progress tracking.

## Requirements

- Go 1.20+
- `$EDITOR` environment variable set (e.g., `vim`, `nano`, `code`)

## Install

```bash
git clone <repo>
cd learn-go-tui
go build -o learn-go-tui .
./learn-go-tui
```

Or run directly:

```bash
go run .
```

## How to Use

### Navigation

| Key | Action |
|-----|--------|
| `↑/↓` or `k/j` | Navigate chapter/exercise list |
| `Enter` | Select chapter/exercise |
| `/` | Jump to a chapter by number |
| `←` / `Esc` / `Backspace` / `b` | Go back |
| `q` or `Ctrl+C` | Quit |

### Exercises

| Key | Action |
|-----|--------|
| `e` | Open $EDITOR to write code |
| `r` | Run and validate your code |
| `h` | Get a hint (up to 2 hints per exercise) |

### Workflow

1. Select a chapter from the main menu
2. Choose an exercise
3. Press `e` to open your editor
4. Write your solution, save & close
5. Press `r` to run and validate
6. If incorrect, press `h` for hints
7. Repeat until correct

### Progress

Progress is saved automatically to `~/.learn-go-tui/progress.json`.

## Chapters

| # | Chapter | Exercises |
|---|---------|-----------|
| 1 | Variables & Types | 1 |
| 2 | Control Flow | 2 |
| 3 | Functions | 3 |
| 4 | Arrays | 2 |
| 5 | Slices | 2 |
| 6 | Maps | 2 |
| 7 | Structs | 2 |
| 8 | Interfaces | 2 |
| 9 | Error Handling | 2 |
| 10 | Concurrency | 2 |
| 11 | Pointers | 4 |
| 12 | Methods | 4 |
| 13 | Packages | 4 |
| 14 | Strings & Runes | 4 |
| 15 | Testing | 1 |
| 16 | JSON | 8 |
| 17 | Time | 8 |
