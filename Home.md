Welcome to the anki-mcq-builder wiki!

# Anki MCQ Builder

A command-line tool that takes JSON files containing multiple-choice questions and turns them into Anki deck files (`.apkg`) with a Material Design 3 card template.

If you have study notes, textbook content, or an LLM that can generate questions, this tool converts them into flashcards you can import directly into Anki.

---

## Table of Contents

- [What You Need](#what-you-need)
- [Installation](#installation)
- [How It Works (Overview)](#how-it-works-overview)
- [First Time Setup](#first-time-setup)
- [Your First Deck](#your-first-deck)
- [Building Decks by Name](#building-decks-by-name)
- [Building Multiple Decks at Once](#building-multiple-decks-at-once)
- [Watching Files for Changes](#watching-files-for-changes)
- [Validating JSON Files](#validating-json-files)
- [Previewing Cards in Browser](#previewing-cards-in-browser)
- [Dry Run (Preview Without Building)](#dry-run-preview-without-building)
- [Listing Your Decks](#listing-your-decks)
- [Inspecting Question Stats](#inspecting-question-stats)
- [Shell Completions](#shell-completions)
- [JSON Format Explained](#json-format-explained)
- [Where Files Are Stored](#where-files-are-stored)
- [Configuration](#configuration)
- [Using an LLM to Generate Questions](#using-an-llm-to-generate-questions)
- [Examples](#examples)
- [Troubleshooting](#troubleshooting)

---

## What You Need

- Python 3.11 or newer
- Anki installed on your computer (for importing `.apkg` files)

That is it. No other dependencies need to be installed manually — the installer handles everything.

---

## Installation

### On Linux or macOS

```bash
git clone https://github.com/plgbrlism/anki-mcq-builder.git
cd anki-mcq-builder
chmod +x install.sh
./install.sh
```

### On Windows

```powershell
git clone https://github.com/plgbrlism/anki-mcq-builder.git
cd anki-mcq-builder
Set-ExecutionPolicy -ExecutionPolicy Bypass -Scope Process
.\install.ps1
```

### Manual Installation (any platform)

If you prefer to do it yourself:

```bash
python3 -m venv .venv
source .venv/bin/activate        # On Windows: .\.venv\Scripts\Activate.ps1
pip install -e .
```

After installation, the `anki-mcq-builder` command will be available in your terminal.

---

## How It Works (Overview)

1. You create a JSON file with questions (or have an LLM generate one for you).
2. You run `anki-mcq-builder build` with the JSON file.
3. The tool creates an `.apkg` file.
4. You open that `.apkg` file in Anki (or use `--open` to do it automatically).

That is the basic flow. The tool also supports batch building, file watching, validation, and more — all covered below.

---

## First Time Setup

Before building your first deck, you need to set up the workspace. This creates the folders where the tool stores its files:

```bash
anki-mcq-builder init
```

This creates two folders:

- **Templates folder** — where you put your JSON question files
- **Decks folder** — where built `.apkg` files are saved

The locations depend on your operating system:

| Operating System | Templates | Decks |
|---|---|---|
| Linux | `~/.local/share/AnkiBuilder/templates/` | `~/.local/share/AnkiBuilder/decks/` |
| macOS | `~/Library/Application Support/AnkiBuilder/templates/` | `~/Library/Application Support/AnkiBuilder/decks/` |
| Windows | `%LOCALAPPDATA%\AnkiBuilder\templates\` | `%LOCALAPPDATA%\AnkiBuilder\decks\` |

After running `init`, drop your JSON files into the templates folder.

---

## Your First Deck

Let us say you have a file called `biology.json` in the templates folder. The simplest way to build it:

```bash
anki-mcq-builder build biology
```

This does three things:

1. Finds `biology.json` in the templates folder automatically
2. Creates a deck called "biology" (the name comes from the filename)
3. Saves `biology.apkg` in the decks folder

That is it. You can now open `biology.apkg` in Anki to import the deck.

If you want the tool to open Anki automatically after building:

```bash
anki-mcq-builder build biology --open
```

---

## Building Decks by Name

You can customize the deck name in two ways:

### Use the filename as the deck name (default)

```bash
anki-mcq-builder build biology
# Creates: biology.apkg
# Deck name in Anki: "biology"
```

### Provide a custom deck name

```bash
anki-mcq-builder build biology "Biology 101"
# Creates: Biology 101.apkg
# Deck name in Anki: "Biology 101"
```

The second argument is optional. If you omit it, the tool uses the JSON filename (without the `.json` extension) as the deck name.

### Use a full path instead of just a name

You can also pass the full path to any JSON file on your system:

```bash
anki-mcq-builder build /home/user/questions/networking.json "Networking"
```

The tool will use that file directly instead of looking in the templates folder.

---

## Building Multiple Decks at Once

If you have many JSON files and want to build them all in one go, use the `batch` command:

```bash
anki-mcq-builder batch
```

This does the following:

1. Looks inside the templates folder
2. Finds all `.json` files, including ones in subfolders
3. Builds each one into a separate `.apkg` file
4. Shows a summary table when done

### Batch example output

```
                          Built 5/5
┏━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━┳━━━━━━━━━━━━━━━━━━━━━━┓
┃ Source               ┃ Notes ┃ Output               ┃
┡━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━╇━━━━━━━━━━━━━━━━━━━━━━┩
│ biology.json         │    30 │ biology.apkg         │
│ networking.json      │    25 │ networking.apkg      │
│ history-m1.json      │    40 │ history-m1.apkg      │
│ history-m2.json      │    35 │ history-m2.apkg      │
│ programming.json     │    20 │ programming.apkg     │
└──────────────────────┴───────┴──────────────────────┘
```

### Batch from a different directory

You can point batch at any directory, not just templates:

```bash
anki-mcq-builder batch /home/user/my-decks
```

It will scan that directory recursively for `.json` files and build them all.

### Saving batch output to a custom location

```bash
anki-mcq-builder batch -o /home/user/output
```

All built `.apkg` files will go to that directory instead of the default decks folder.

### Handling name collisions

If two JSON files in different folders have the same name (for example, `subdir1/history.json` and `subdir2/history.json`), the tool automatically adds the parent folder name to avoid overwriting:

- `subdir1--history.apkg`
- `subdir2--history.apkg`

If somehow two files in the exact same folder have the same name (which should not happen), the tool skips the duplicate and reports it as an error.

### Error handling

If one JSON file has errors (bad format, missing fields, etc.), the tool:

- Prints the error message for that file
- Skips it and continues with the rest
- Shows a summary at the end telling you how many succeeded and how many failed

You do not need to fix everything before running batch again — just fix the broken file and re-run.

---

## Watching Files for Changes

The `watch` command monitors a single JSON file and automatically rebuilds the deck whenever you save changes to it. This is useful when you are actively editing questions:

```bash
anki-mcq-builder watch biology
```

This will:

1. Find `biology.json` in the templates folder
2. Watch it for changes every 2 seconds
3. Rebuild `biology.apkg` whenever the file is modified
4. Print a timestamp and note count after each rebuild

Press `Ctrl+C` to stop watching.

Like `build`, the deck name is optional:

```bash
anki-mcq-builder watch biology              # derives name from filename
anki-mcq-builder watch biology "Bio 101"    # custom deck name
```

---

## Validating JSON Files

Before building, you can check if your JSON file is correctly formatted:

```bash
anki-mcq-builder validate biology.json
```

This checks:

- The JSON is valid and parseable
- Each question has all required fields (`id`, `question`, `choices`, `answer`)
- Each answer actually appears in its choices array
- The choices array has at least 2 options

If everything is correct, it prints the question count and tag summary.

### Validate from stdin

You can also pipe JSON data into validate:

```bash
cat biology.json | anki-mcq-builder validate
```

---

## Previewing Cards in Browser

Want to see what your cards will look like before building? Use `preview`:

```bash
anki-mcq-builder preview biology.json
```

This opens two browser tabs:

- **Front** — shows the question side of the first card
- **Back** — shows the answer side with the explanation

The preview uses the same Material Design 3 template that will appear in Anki. The preview files are temporary and cleaned up when you reboot.

---

## Dry Run (Preview Without Building)

A dry run shows you what would happen without actually creating the `.apkg` file:

```bash
anki-mcq-builder dry-run biology.json "Biology 101"
```

Output:

```
╭──── Dry Run ────────╮
│ Deck:       Biology 101 │
│ Notes:      30          │
│ Template:   v5          │
│ Output:     Biology 101.apkg │
╰──────────────────────╯
```

This is useful for verifying the deck name and output location before committing to a build.

---

## Listing Your Decks

To see all the decks you have built:

```bash
anki-mcq-builder list
```

Output:

```
            Decks
┏━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━┳━━━━━━━━━━━━┓
┃ Name                 ┃ Size   ┃ Modified   ┃
┡━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━╇━━━━━━━━━━━━┩
│ biology              │ 45.2 KB │ 5m ago     │
│ networking           │ 38.1 KB │ 1h ago     │
│ history-m1           │ 52.0 KB │ 3d ago     │
└──────────────────────┴────────┴────────────┘
```

Decks are sorted by most recently modified first.

---

## Inspecting Question Stats

The `inspect` command gives you detailed statistics about a JSON file without building:

```bash
anki-mcq-builder inspect biology.json
```

Output:

```
╭──── Inspect: biology.json ────────╮
│ Questions:     30                  │
│ Answers match: 30/30 (100%)       │
│ With extras:   25/30              │
│ Choices:       min=4, max=4, avg=4.0 │
╰────────────────────────────────────╯

                Tags
┏━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━┓
┃ Tag                    ┃ Count ┃
┡━━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━┩
│ Biology::CellBiology   │ 12    │
│ Biology::Genetics      │ 8     │
│ Biology::Anatomy       │ 10    │
└────────────────────────┴───────┘
```

This helps you verify that your questions are well-structured before building.

---

## Shell Completions

Auto-complete support for bash, zsh, and fish:

```bash
# Bash
anki-mcq-builder completions bash >> ~/.bashrc

# Zsh
anki-mcq-builder completions zsh >> ~/.zshrc

# Fish
anki-mcq-builder completions fish >> ~/.config/fish/config.fish
```

After adding the line, restart your shell or run `source ~/.bashrc` (or the equivalent for your shell). Then you can press Tab to auto-complete commands and arguments.

---

## JSON Format Explained

Each JSON file is an array of question objects. Here is the full format:

```json
[
  {
    "id": 1,
    "question": "What is the capital of France?",
    "choices": [
      "London",
      "Berlin",
      "Paris",
      "Madrid"
    ],
    "answer": "Paris",
    "extra": "Paris has been the capital of France since the 10th century.",
    "tags": ["Geography::Europe", "Geography::Capitals"]
  }
]
```

### Field Reference

| Field | Required | Type | Description |
|---|---|---|---|
| `id` | Yes | integer or string | A unique identifier for this question. Used internally to generate stable card IDs. |
| `question` | Yes | string | The question text shown on the front of the card. |
| `choices` | Yes | array of strings | The answer options. At least 2 required, but 4 is recommended. |
| `answer` | Yes | string | The correct answer. Must exactly match one of the choices (same spelling, capitalization, punctuation). |
| `extra` | No | string | Explanation shown on the back of the card. Supports basic HTML: `<b>bold</b>`, `<i>italic</i>`, `<u>underline</u>`. |
| `tags` | No | array of strings | Tags for organizing in Anki. Use `::` for hierarchy (e.g., `"Biology::Genetics"`). Avoid spaces in tag names — use CamelCase instead. |

### Important Rules

1. **The `answer` must match exactly.** If a choice is `"Ada Lovelace"`, the answer must be `"Ada Lovelace"` — not `"ada lovelace"` or `"Ada Lovelace."`.

2. **Each question needs a unique `id`.** The id is used to generate stable card GUIDs, so Anki knows which card corresponds to which question even if you rebuild.

3. **4 choices is recommended.** Fewer feels too easy, more becomes overwhelming. The tool allows 2 or more, but 4 is the sweet spot for MCQ.

4. **`extra` is optional.** If you omit it, the back of the card will not show an explanation section.

5. **Tags are optional but recommended.** They help you organize and filter cards inside Anki.

### Example with extra

```json
{
  "id": 1,
  "question": "Which individual is credited with inventing the first machine algorithm in 1843?",
  "choices": [
    "Grace Murray Hopper",
    "Ada Lovelace",
    "Kathleen Booth",
    "Niklaus Wirth"
  ],
  "answer": "Ada Lovelace",
  "extra": "Ada Lovelace wrote the first algorithm intended to be processed by a machine, as part of her work on Charles Babbage's Analytical Engine.",
  "tags": ["ComputerScience::History", "Pioneers::Algorithms"]
}
```

### Example without extra

```json
{
  "id": 2,
  "question": "What was the first high-level computer programming language ever developed?",
  "choices": [
    "Fortran",
    "LISP",
    "Plankalkul",
    "Shortcode"
  ],
  "answer": "Plankalkul"
}
```

---

## Where Files Are Stored

### Workspace layout

```
~/.local/share/AnkiBuilder/          (Linux example)
├── templates/                        # Put your .json files here
│   ├── biology.json
│   ├── networking.json
│   └── subfolder/
│       └── history.json
└── decks/                            # Built .apkg files go here
    ├── biology.apkg
    ├── networking.apkg
    └── subfolder--history.apkg       # auto-prefixed on collision
```

### Finding your workspace

Run `init` to see the exact paths on your system:

```bash
anki-mcq-builder init
```

Output:

```
✔ Workspace initialized!
  • Templates: /home/user/.local/share/AnkiBuilder/templates
  • Decks: /home/user/.local/share/AnkiBuilder/decks
```

---

## Configuration

The tool reads configuration from a TOML file. It looks in two places (in order):

1. `./anki-mcq-builder.toml` — project-level config (current directory)
2. `~/.config/anki-mcq-builder/config.toml` — user-level config (global)

If neither exists, default values are used.

### Available Options

| Option | Default | Description |
|---|---|---|
| `output_dir` | `~/.local/share/AnkiBuilder/decks` | Where built `.apkg` files are saved |
| `auto_open` | `false` | Automatically open `.apkg` in Anki after building |
| `template_version` | `5` | Card template version. Bump this to force Anki to re-import the model. |

### Example config file

```toml
# output_dir = "~/.local/share/AnkiBuilder/decks"
# auto_open = true
# template_version = 5
```

Copy `config.example.toml` from the project root to get started.

---

## Using an LLM to Generate Questions

The project includes `json-schema.md`, which contains a prompt template you can use with any LLM (ChatGPT, Claude, Gemini, etc.) to generate valid question JSON.

### How to use it

1. Open `json-schema.md` and copy everything inside the code block under "LLM Prompt Template".
2. Paste it into your LLM of choice.
3. After the prompt, paste your study notes, textbook content, or any text you want to generate questions from.
4. The LLM will output a JSON array of questions.
5. Save that JSON to a `.json` file in the templates folder.
6. Run `anki-mcq-builder build <filename>` to build the deck.

### Example workflow

```bash
# 1. Generate questions with an LLM and save to biology.json
# 2. Drop biology.json into ~/.local/share/AnkiBuilder/templates/
# 3. Build
anki-mcq-builder build biology --open
```

### Tips for better results

- The prompt in `json-schema.md` includes rules for question quality (no "all of the above", no true/false, etc.)
- For long texts, the LLM will generate more questions (40-60)
- For short texts, expect 10-15 questions
- Always validate after generating: `anki-mcq-builder validate biology.json`

---

## Examples

### Build a single deck

```bash
anki-mcq-builder build biology
```

### Build with a custom name

```bash
anki-mcq-builder build biology "Biology Midterms"
```

### Build and open in Anki

```bash
anki-mcq-builder build biology --open
```

### Build to a custom directory

```bash
anki-mcq-builder build biology -o /tmp/decks
```

### Build all files in templates/

```bash
anki-mcq-builder batch
```

### Build all files in a specific directory

```bash
anki-mcq-builder batch /home/user/questions
```

### Build and save all to a custom directory

```bash
anki-mcq-builder batch -o /tmp/all-decks
```

### Watch a file for changes

```bash
anki-mcq-builder watch biology
```

### Validate before building

```bash
anki-mcq-builder validate biology.json
```

### Preview cards in browser

```bash
anki-mcq-builder preview biology.json
```

### See what would be built

```bash
anki-mcq-builder dry-run biology.json "Biology 101"
```

### List all built decks

```bash
anki-mcq-builder list
```

### Check question stats

```bash
anki-mcq-builder inspect biology.json
```

### Pipe JSON into validate

```bash
cat biology.json | anki-mcq-builder validate
```

---

## Troubleshooting

### "Workspace not found"

Run `anki-mcq-builder init` first. The tool needs the templates and decks folders to exist.

### "Error: biology not found"

The tool looked for `biology.json` in the templates folder and could not find it. Make sure:

1. You ran `anki-mcq-builder init` to create the templates folder
2. The file is actually in that folder
3. The filename matches exactly (case-sensitive on Linux/macOS)

### Build error with validation

If the build fails with a validation error, your JSON has a problem. Run `validate` to get the exact error:

```bash
anki-mcq-builder validate biology.json
```

Common issues:

- `answer` does not match any choice exactly (check spelling and capitalization)
- Missing required fields (`id`, `question`, `choices`, `answer`)
- `choices` has fewer than 2 options

### Batch shows errors for some files

The tool skips files with errors and continues with the rest. Fix the broken files and re-run batch. The summary at the end tells you how many succeeded and how many failed.

### Anki does not recognize the .apkg file

Make sure you are opening the file with Anki (double-click or use `--open`). The `.apkg` format is Anki's native import format.

### Template version conflict

If Anki says the model already exists with a different schema, bump `template_version` in your config file. This forces Anki to treat it as a new model.
