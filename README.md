# translator

![Python](https://img.shields.io/badge/python-3.12-blue?logo=python&logoColor=white)
![License: MIT](https://img.shields.io/badge/license-MIT-green)
![Platform](https://img.shields.io/badge/platform-Linux-lightgrey?logo=linux&logoColor=white)
![Offline](https://img.shields.io/badge/runs-100%25%20offline-success)

An offline translator powered by Meta's **NLLB-200** models and **CTranslate2**.
Use it as a polished terminal chat UI, or as a command-line tool for text and subtitle (`.srt`) files.

## Features

- Fully offline after the first model download, so no API keys and no data leaves your machine
- Interactive TUI built with [Textual](https://textual.textualize.io/): animated banner, chat bubbles, RTL-aware Persian rendering
- File translation for `.txt`, `.srt` and any text file, with timings preserved in SRT
- Pipe-friendly: stdin to stdout, no TUI
- Self-bootstrapping: creates its own virtualenv and installs dependencies on first run
- Three model sizes, downloaded on demand with size and disk-space checks
- Built-in fullscreen model manager: resumable downloads (aria2) and deletion

## Languages

| Code | Language |
|------|----------|
| `en` | English  |
| `fa` | Persian  |
| `tr` | Turkish  |
| `tk` | Turkmen  |

By default the direction is auto-detected between English and Persian.

## Installation

```bash
git clone https://github.com/<your-username>/translator.git
cd translator
chmod +x translator
ln -s "$PWD/translator" ~/.local/bin/translator
```

Requirements: Linux, Python 3.12 (or [`uv`](https://github.com/astral-sh/uv), which is used automatically when available).
The model manager needs [`aria2`](https://aria2.github.io/) (`sudo apt install aria2`).
The first run creates the environment and offers to download the model.

## Usage

```bash
translator                                   # interactive TUI
translator -i movie.srt -t fa                # writes movie.fa.srt
translator -i notes.txt -o out.txt -s en -t tk
translator --list-models                     # models, sizes, install state
translator --manage                          # download or delete models (TUI)
echo "hello" | translator -t tk              # stdin to stdout
cat movie.srt | translator --srt -o -        # SRT from stdin to stdout
translator -h                                # full help screen
```

### Options

| Option | Description |
|--------|-------------|
| `-i, --input FILE` | Translate a file instead of opening the TUI |
| `-o, --output FILE` | Output file, `-` for stdout (default: `<input>.<tgt>.<ext>`) |
| `-s, --src` / `-t, --tgt` | Source / target language |
| `-m, --model` | `600m`, `1.3b` or `3.3b` (default: `3.3b`) |
| `-y, --yes` | Download a missing model without asking |
| `-l, --log FILE` | Append every translated sentence to a file |
| `--srt` | Treat input as SRT (automatic for `.srt` files) |
| `--list-models` | List models with sizes and exit |
| `-M, --manage` | Interactive model manager: download (resumable) or delete |

### TUI shortcuts

| Key | Action |
|-----|--------|
| `Enter` | Send |
| `Ctrl+N` | New line |
| `Ctrl+J` / `Ctrl+K` | Scroll down / up |
| `Ctrl+R` | Retry last translation |
| `Ctrl+Y` | Copy last translation |
| `Ctrl+L` | Clear |
| `Ctrl+C` | Quit |

Pick any pair on the fly with a prefix, for example `en>tk: good morning`.

## Models

| Key | Model | Notes |
|-----|-------|-------|
| `600m` | NLLB-200 distilled 600M (int8) | Fastest, lowest quality |
| `1.3b` | NLLB-200 distilled 1.3B (int8) | Balanced |
| `3.3b` | NLLB-200 3.3B (int8) | Best quality, most RAM |

## Configuration

| Variable | Purpose | Default |
|----------|---------|---------|
| `TRANSLATOR_HOME` | Venv and models location | `$XDG_DATA_HOME/translator` |
| `XDG_DATA_HOME` | Base data directory | `~/.local/share` |

## License

[MIT](LICENSE)
