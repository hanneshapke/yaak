# yaak — Yet Another AI for the Kommandozeile

[![Crates.io](https://img.shields.io/crates/v/yaak.svg)](https://crates.io/crates/yaak)
[![License](https://img.shields.io/crates/l/yaak.svg)](https://github.com/hanneshapke/yaak/blob/main/LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/hanneshapke/yaak.svg?style=social)](https://github.com/hanneshapke/yaak/stargazers)

[![Homebrew](https://img.shields.io/badge/homebrew-hanneshapke%2Fyaak-orange)](https://github.com/hanneshapke/homebrew-yaak)
[![AUR](https://img.shields.io/aur/version/getyaak)](https://aur.archlinux.org/packages/getyaak)
[![Nix](https://img.shields.io/badge/nix-flake-5277C3)](https://github.com/hanneshapke/yaak#nix--nixos-flakes)
[![Scoop](https://img.shields.io/badge/scoop-yaak-blue)](https://github.com/hanneshapke/scoop-yaak)

Translate natural language into bash commands using any OpenAI-compatible LLM. Supports 10 languages.

```
$ yaak list all rust files larger than 1MB
  Thinking ....
  Command: find . -name "*.rs" -size +1M -ls
? What next?: Execute / Refine / Copy / Abort
```

## Install

```bash
# Quick install (macOS / Linux)
curl -fsSL https://getyaak.ai/install.sh | bash

# Homebrew (macOS / Linux)
brew install hanneshapke/yaak/yaak

# Arch Linux (AUR) — build from source or prebuilt binary
yay -S getyaak           # or: paru -S getyaak
yay -S getyaak-bin       # prebuilt release binary

# Nix / NixOS (flakes)
nix profile install github:hanneshapke/yaak
# or one-shot:
nix run github:hanneshapke/yaak -- --help

# Debian / Ubuntu
curl -LO https://github.com/hanneshapke/yaak/releases/download/v0.2.3/yaak_v0.2.3_amd64.deb
sudo dpkg -i yaak_v0.2.3_amd64.deb

# Windows (Scoop)
scoop bucket add yaak https://github.com/hanneshapke/scoop-yaak
scoop install yaak

# Or via Cargo
cargo install yaak
```

Package definitions for AUR, Nix and Scoop live under
[`packaging/`](packaging/README.md). A `.deb` package is attached to each
[GitHub release](https://github.com/hanneshapke/yaak/releases).

## Quick setup

Run the interactive config wizard:

```
$ yaak --config
yaak configuration wizard
────────────────────────────────────────

? Select your language:
  1. English    5. Português
  2. Deutsch    6. 中文
  3. Español    7. 日本語
❯ 4. Français   8. 한국어

? Select your API provider:
  1. OpenAI
  2. Anthropic
  3. Google Gemini
❯ 4. Ollama
  5. Groq
  6. Together AI
  7. OpenRouter
  8. LM Studio
  9. vLLM
  10. LocalAI

? Select a model: gemma4:e2b

✓ Config written to ~/.config/yaak/config.toml
```

## Configuration

yaak resolves settings in this priority order: **CLI flags → environment variables → config file → defaults**.

### Config file

Run `yaak --config` to generate the config interactively, or create it manually:

```bash
mkdir -p ~/.config/yaak
cp config.example.toml ~/.config/yaak/config.toml
```

On macOS, yaak also checks `~/Library/Application Support/yaak/config.toml`.

The wizard never echoes your API key to the terminal, and sends one minimal
request to the provider to confirm the key works before saving it. If the
provider rejects the key you get to retype it; if the provider can't be reached
at all, you can save the config anyway. On Unix the config file is written with
`0600` permissions, since it holds the key in plain text.

### Environment variables

```bash
export YAAK_API_BASE="https://api.openai.com/v1"
export YAAK_API_KEY="sk-..."
export YAAK_MODEL="gpt-4o-mini"
export YAAK_LANGUAGE="en"  # en, de, es, fr, pt, zh, ja, ko, hi, hi-Latn
export YAAK_NO_UPDATE_CHECK=1  # disable the daily update check
```

## Multi-language support

yaak supports 10 languages for its UI (prompts, errors, menus, labels):

| Code | Language   |
|------|------------|
| `en` | English    |
| `de` | Deutsch    |
| `es` | Español    |
| `fr` | Français   |
| `pt` | Português  |
| `zh` | 中文        |
| `ja` | 日本語      |
| `ko` | 한국어      |
| `hi`      | हिन्दी (Hindi) |
| `hi-Latn` | Romanized Hindi (Hinglish) |

Language is resolved in this order: `--language` flag → `YAAK_LANGUAGE` env var → `language` in config file → system locale → English.

```bash
# Set via CLI flag
yaak -L de list files in current directory

# Set via environment variable
export YAAK_LANGUAGE=es

# Set via config file
# Add to ~/.config/yaak/config.toml:
#   language = "fr"

# The config wizard includes a language selection step
yaak --config
```

When a non-English language is selected, yaak also instructs the LLM to respond with explanations in that language (in `--explain` mode), while keeping the structured output format intact.

### Hindi and Romanized Hindi

yaak supports Hindi in both Devanagari and Latin scripts.

```bash
# Hindi (Devanagari)
yaak -L hi "वर्तमान डायरेक्टरी की सभी फ़ाइलें दिखाओ"

# Romanized Hindi (Hinglish)
yaak -L hi-Latn "Current directory ki saari files dikhao"

# Explain a command in Hindi
yaak -L hi --explain "ls -la"

# Explain a command in Romanized Hindi
yaak -L hi-Latn --explain "ls -la"
```

To persist your preferred language, select it using `yaak --config`
or set the `language` field in your configuration file:

```toml
language = "hi-Latn"
```

Regional locale variants such as `hi-IN` and `hi-Latn-IN`
are normalized to their corresponding supported language options.

Shell commands, flags, paths, and filenames remain unchanged.


## Usage

```
yaak <description of what you want to do>
```

### Options

| Flag                    | Short | Description                              |
|-------------------------|-------|------------------------------------------|
| `--config`              | `-c`  | Interactive configuration wizard         |
| `--api-base URL`        | `-u`  | API base URL                             |
| `--api-key KEY`         | `-k`  | API key                                  |
| `--model NAME`          | `-m`  | Model name                               |
| `--yes`                 | `-y`  | Skip confirmation prompt                 |
| `--reverse`             | `-r`  | Explain a command instead of generating  |
| `--explain`             | `-e`  | Alias for --reverse                      |
| `--copy`                | `-C`  | Copy generated command to clipboard      |
| `--context`             |       | Include project type and file listing in prompt |
| `--cache`               |       | Reuse cached result (exact or BM25 fuzzy match) |
| `--no-cache`            |       | Force fresh API call, ignore cache       |
| `--history`             | `-H`  | Show recent command history              |
| `--last`                | `-l`  | Re-execute the most recent command       |
| `--search KEYWORD`      | `-s`  | Search command history by keyword        |
| `--language LANG`       | `-L`  | UI language: en, de, es, fr, pt, zh, ja, ko |
| `--version`             | `-v`  | Print version number                     |
| `--update`              | `-U`  | Update yaak to the latest version        |
| `--no-update-check`     |       | Skip the once-a-day check for a new release |
| `--feedback`            |       | Open the feedback page in your browser   |
| `--completions SHELL`   |       | Generate shell completions (bash/zsh/fish)|
| `--shell-init SHELL`    |       | Print shell integration to record executed commands in history |

### Examples

```bash
# Basic usage
yaak find all PDFs modified in the last week

# Use a local Ollama model
yaak -u http://localhost:11434/v1 -m llama3 show disk usage by directory

# Pipe-friendly (skip confirmation)
yaak -y count lines of code in src/

# Copy to clipboard instead of executing
yaak --copy compress all png files in this directory

# Explain a command
yaak --explain 'find . -name "*.log" -mtime +30 -delete'

# View command history
yaak --history

# Re-run the last generated command
yaak --last

# Search history
yaak --search "docker"

# Include project context for smarter results
yaak --context build the project

# Reuse a cached result (exact or fuzzy BM25 match, no API call)
yaak --cache list all docker containers
```

### Shell completions

Generate completions for your shell:

```bash
# Bash
yaak --completions bash > ~/.bash_completion.d/yaak

# Zsh
yaak --completions zsh > ~/.zfunc/_yaak

# Fish
yaak --completions fish > ~/.config/fish/completions/yaak.fish
```

### Shell history integration

By default the command yaak runs is executed in a child shell, so your
interactive shell records only the `yaak ...` line you typed — the predicted
command never lands in your history (up-arrow, `Ctrl-R`, etc.).

Enable the shell integration to fix this. It installs a small `yaak` wrapper
function that records the command yaak actually executed. In Bash and Fish it
replaces the `yaak ...` entry; in Zsh it is added after it, so both stay
searchable.

The install script offers to set this up for you (set `YAAK_SHELL_INTEGRATION=1`
to accept or `0` to skip without being asked). To enable it manually:

```bash
# Bash — add to ~/.bashrc
eval "$(yaak --shell-init bash)"

# Zsh — add to ~/.zshrc
eval "$(yaak --shell-init zsh)"

# Fish — add to ~/.config/fish/config.fish
yaak --shell-init fish | source
```

After reloading your shell, running `yaak list large log files` and choosing
*Execute* leaves the generated command (e.g. `find . -name "*.log" -size +1M`)
as your most recent history entry, ready to recall or re-run.

> The integration only records a command when one is actually executed —
> aborting, copying, or explaining never touches your history.

### Staying up to date

yaak checks GitHub for a newer release **at most once a day**, in a detached
background process, so it never adds latency to the command you asked for. The
result is written to `~/.local/share/yaak/update.json` and surfaced on a later
run:

```
↑ yaak v0.2.3 is available (you have v0.2.2)
Update now? [Y/n]
```

Answer `n` and yaak remembers — it won't ask again for that version, just shows
the one-line notice. You can update at any time with:

```bash
yaak --update
```

yaak knows how it was installed and picks the matching update path:

| Install method            | What `--update` does                     |
|---------------------------|------------------------------------------|
| Install script / binary   | Re-runs the installer, replacing the binary in place |
| Homebrew                  | Offers to run `brew upgrade hanneshapke/yaak/yaak` |
| cargo                     | Offers to run `cargo install yaak --force` |
| Nix                       | Offers to run `nix profile upgrade yaak` |
| Scoop                     | Offers to run `scoop update yaak`        |
| AUR (`yay`/`paru`)        | Offers to run `<helper> -S getyaak-bin` |
| Anything else             | Prints the release page to download from |

A package-manager install is never upgraded without asking — yaak prints the
exact command first and runs it only if you agree.

The check is skipped automatically when stderr isn't a terminal (pipes, scripts)
and when `CI` is set. To turn it off entirely:

```bash
export YAAK_NO_UPDATE_CHECK=1     # environment
yaak --no-update-check <task>     # single run
```

```toml
# ~/.config/yaak/config.toml
check_updates = false
```

### Safety

yaak blocks destructive commands (`rm`, `dd`, `mkfs`, `shred`, etc.) from being executed, including privilege-escalation variants (`sudo`, `doas`, `pkexec` — with flags, `env` wrappers, etc.) and piped/chained sequences. Commands that use privilege escalation without being destructive trigger a separate confirmation prompt warning about elevated privileges.

## Compatible providers

yaak auto-detects the provider from the API base URL and uses the appropriate request format.

**Anthropic (native Messages API):**

- **Anthropic** — `https://api.anthropic.com/v1`

```bash
yaak -u https://api.anthropic.com/v1 -k sk-ant-... find all large log files
```

**Google Gemini (native Gemini API):**

- **Google Gemini** — `https://generativelanguage.googleapis.com/v1beta`

```bash
yaak -u https://generativelanguage.googleapis.com/v1beta -k AIza... find all large log files
```

**OpenAI-compatible** (`/v1/chat/completions`):

- **OpenAI** — `https://api.openai.com/v1`
- **Ollama** — `http://localhost:11434/v1` (no key needed)
- **Groq** — `https://api.groq.com/openai/v1`
- **Together AI** — `https://api.together.xyz/v1`
- **OpenRouter** — `https://openrouter.ai/api/v1`
- **Doubleword** — `https://api.doubleword.ai/v1`
- **LM Studio** — `http://localhost:1234/v1`
- **vLLM / LocalAI** — your local URL

## License

Apache-2.0
