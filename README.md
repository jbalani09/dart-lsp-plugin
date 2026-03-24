# dart-lsp — Claude Code Plugin

A Claude Code plugin that integrates the official **Dart/Flutter Language Server Protocol (LSP)** into Claude, enabling deep code intelligence for `.dart` files.

## What It Does

Once installed, Claude Code gains full LSP-powered understanding of your Dart/Flutter code:

- **Diagnostics** — real-time errors and warnings
- **Code Completion** — intelligent suggestions as you type
- **Hover Info** — type info and documentation on demand
- **Go to Definition** — jump to symbol declarations
- **Find References** — locate all usages of a symbol
- **Formatting** — format Dart files via the official formatter
- **Refactoring** — rename, extract, and other refactor operations

## Benefits of Using This Plugin

### 1. Context-Aware Code Assistance
Claude understands your actual code structure — types, imports, class hierarchies — instead of guessing from text alone. Responses are grounded in what your code truly contains.

### 2. Accurate Bug Detection
LSP diagnostics feed directly into Claude's analysis, so it knows about compiler errors and warnings before you even ask. No need to copy-paste error messages.

### 3. Faster Refactoring
With symbol-level awareness (references, definitions, usages), Claude can suggest and apply safe refactors across your entire Dart/Flutter codebase.

### 4. Flutter-Ready
Works seamlessly with Flutter projects. Widget trees, state management patterns, and Flutter-specific APIs are all recognized and understood.

### 5. No Extra Setup Per Project
Install once, works everywhere. Any `.dart` file you open in Claude Code automatically gets full LSP support — no per-project configuration needed.

### 6. Uses the Official Dart SDK
The plugin delegates to the same `dart language-server` that powers VS Code and IntelliJ. You get the same gold-standard intelligence, not a custom reimplementation.

### 7. IDE-Level Intelligence in the Terminal
Get the code intelligence of a full IDE (VS Code, IntelliJ) directly inside your Claude Code CLI workflow — without switching tools.

### 8. Token Efficiency
The plugin significantly reduces token consumption by replacing broad file reads with targeted LSP queries.

Without the plugin, Claude reads entire files to understand types, trace symbols, or find errors — consuming tokens proportional to file size. With the plugin, Claude queries the LSP server for exactly what it needs:

| Task | Without Plugin | With Plugin |
|---|---|---|
| Find a type or method signature | Read entire file(s) | `hover` query — instant, minimal tokens |
| Detect errors in a file | Read + analyze full file | `diagnostics` — pre-computed by LSP |
| Locate where a symbol is defined | Read multiple files | `definition` — exact file + line |
| Find all usages of a symbol | Scan entire codebase | `references` — returned directly |

On large Flutter projects with dozens of files, this difference is substantial — Claude resolves context with surgical precision instead of reading hundreds of lines it doesn't need.

---

## Requirements

- [Claude Code](https://claude.ai/claude-code) CLI installed
- [Dart SDK](https://dart.dev/get-dart) (or Flutter SDK, which includes Dart) installed and available in your `PATH`

Verify your Dart installation:

```bash
dart --version
```

## Installation

### Option 1 — Clone into Claude Code's plugins directory

```bash
# macOS / Linux
git clone https://github.com/jbalani09/dart-lsp-plugin.git \
  ~/.claude/plugins/dart-lsp-plugin
```

```powershell
# Windows
git clone https://github.com/jbalani09/dart-lsp-plugin.git `
  "$env:APPDATA\Claude\plugins\dart-lsp-plugin"
```

### Option 2 — Clone anywhere and reference it

Clone the repo to any path, then add it to your Claude Code settings:

```bash
git clone https://github.com/jbalani09/dart-lsp-plugin.git /path/to/dart-lsp-plugin
```

Then add the plugin path in `~/.claude/settings.json`:

```json
{
  "plugins": [
    "/path/to/dart-lsp-plugin"
  ]
}
```

After installing, restart Claude Code.

## Configuration

### Custom Dart executable (optional)

If `dart` is not on your `PATH`, or you want to point to a specific SDK, set the `DART_EXECUTABLE` environment variable:

```bash
export DART_EXECUTABLE=/path/to/dart
```

For Flutter projects, you can point to the Dart binary bundled with Flutter:

```bash
export DART_EXECUTABLE=/path/to/flutter/bin/cache/dart-sdk/bin/dart
```

Add this to your shell profile (`.zshrc`, `.bashrc`, etc.) to make it permanent.

## Usage

No extra steps required after installation. Simply open or work on any `.dart` file in a Claude Code session — the plugin automatically starts the Dart language server in the background and attaches it to the file.

**Example workflow:**

1. Open a Flutter/Dart project directory in Claude Code
2. Ask Claude to analyze, fix, or extend a `.dart` file
3. Claude will use LSP data (diagnostics, types, definitions) to give accurate, context-aware responses

## Plugin Structure

```
dart-lsp-plugin/
└── .claude-plugin/
    └── plugin.json    # Plugin manifest and LSP server config
```

## How It Works

The plugin manifest (`.claude-plugin/plugin.json`) tells Claude Code to launch the Dart language server whenever a `.dart` file is in scope:

```
Claude Code  →  sh -c "exec ${DART_EXECUTABLE:-dart} language-server"
                └── Dart LSP server (stdio)
                    └── JSON-RPC / LSP protocol
```

Claude Code communicates with the server over stdio using the standard Language Server Protocol, giving it the same code intelligence as a full IDE.

## Troubleshooting

| Problem | Fix |
|---|---|
| `dart: command not found` | Install Dart SDK or set `DART_EXECUTABLE` |
| No completions / diagnostics | Restart Claude Code after installation |
| Wrong Dart version used | Set `DART_EXECUTABLE` to the correct binary path |

## Version

`1.0.1`

## Author

[jatin09](https://github.com/jbalani09)

## License

MIT
