# Mimic 3 on macOS (Apple Silicon) — `mimic` Command (No Docker)

This is the exact flow we verified working: install Mimic 3 in a Python 3.11 virtual environment, and expose a convenient `mimic` command that renders to a temp WAV and plays it via `afplay`. It’s fast, offline after first voice download, and simple to use.

---

## 1) Prereqs

```bash
# Ensure Homebrew exists
brew --version

# Install Python 3.11 (side‑by‑side; doesn’t touch system Python)
brew install python@3.11
```

---

## 2) Create isolated env + install Mimic 3

```bash
# Create & enter venv
python3.11 -m venv ~/mimic3-env
source ~/mimic3-env/bin/activate

# Update base tooling
pip install --upgrade pip wheel setuptools

# Install Mimic 3 (provides: mimic3, mimic3-server, mimic3-download)
pip install mycroft-mimic3-tts
```

Verify the CLI landed in your venv:
```bash
which mimic3
# → /Users/<you>/mimic3-env/bin/mimic3
```

---

## 3) Sanity check Mimic 3

```bash
# List known voices (long list)
mimic3 --voices | head -20

# Try a quick line (first run downloads the voice, then it’s cached offline)
mimic3 --voice en_US/ljspeech_low "Mimic 3 is working." > /tmp/m3.wav
afplay /tmp/m3.wav
```

> Voices and models are cached under: `~/.local/share/mycroft/mimic3/voices/`

---

## 4) The `mimic` command (wrapper)

Why a wrapper? The raw `mimic3` streams WAV to stdout; piping directly to `afplay -` can be brittle. This wrapper renders to a temp WAV, then plays it cleanly; it also supports `-v` to choose voices and `-o` to save output.

> Include the `mimic` file at `~/.local/bin/mimic` with the following content:

```bash
#!/usr/bin/env bash
# Usage:
#   mimic [-v VOICE] [-o FILE.wav] "text"
#   echo "text" | mimic [-v VOICE] [-o FILE.wav]
set -euo pipefail

VOICE="en_US/ljspeech_low"
OUTFILE=""

# parse flags
while getopts ":v:o:" opt; do
  case "$opt" in
    v) VOICE="$OPTARG" ;;
    o) OUTFILE="$OPTARG" ;;
    \?) echo "Unknown option: -$OPTARG" >&2; exit 2 ;;
    :)  echo "Option -$OPTARG requires an argument." >&2; exit 2 ;;
  esac
done
shift $((OPTIND-1))

# gather text from args or stdin
if [[ $# -gt 0 ]]; then
  TEXT="$*"
else
  TEXT="$(cat -)"
fi

# activate venv
# shellcheck source=/dev/null
source "$HOME/mimic3-env/bin/activate"

# render to a temp wav to avoid pipe/seek issues
TMP="$(mktemp -t mimic-XXXXXX).wav"
trap 'rm -f "$TMP"' EXIT

mimic3 --voice "$VOICE" "$TEXT" > "$TMP"

# save or play
if [[ -n "$OUTFILE" ]]; then
  mv "$TMP" "$OUTFILE"
  trap - EXIT
  echo "Saved: $OUTFILE"
else
  afplay "$TMP"
fi
```

Make it executable and ensure the directory is on your PATH:
```bash
chmod +x ~/.local/bin/mimic
grep -q "$HOME/.local/bin" <<<"$PATH" || { echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc; exec zsh -l; }
```

---

## 5) Usage

```bash
# default voice
mimic "The build finished successfully. Deploy to staging next."

# pick a specific voice
mimic -v en_US/cmu-arctic_low "Alternate voice test."

# pipe input
echo "Two-sentence summary works great." | mimic

# save to file (no playback)
mimic -o ~/Desktop/summary.wav "Saved to file, not played."
```

---

## 6) List and audition voices

```bash
# see all known voices
mimic3 --voices | less

# only English (en_US)
mimic3 --voices | grep '^en_US'

# preview all installed en_US voices one by one
for v in $(find "$HOME/.local/share/mycroft/mimic3/voices" -type f -name config.json            | awk -F'/voices/' '{print $2}' | sed 's:/config.json$::' | grep '^en_US/' | sort); do
  echo ">>> $v"
  mimic3 --voice "$v" "This is voice $v." > /tmp/m3.wav
  afplay /tmp/m3.wav
done
```

---

## 7) Troubleshooting (what we solved during setup)

- **`command not found: mimic`**  
  Ensure `~/.local/bin` is in `$PATH` and the script is executable. Open a new shell or `exec zsh -l`.

- **Silence / no playback**  
  Verify the WAV file exists and plays: `afplay /tmp/m3.wav`. Check macOS output device.

- **Warnings like `pkg_resources is deprecated`**  
  Cosmetic; they don’t affect playback. We ignored them successfully.

---

## 8) Uninstall

```bash
# remove wrapper
rm -f ~/.local/bin/mimic

# remove venv
rm -rf ~/mimic3-env
```

---

### Done
You now have a fast, offline `mimic` command for concise, two‑sentence task summaries on macOS (Apple Silicon), with no Docker and a minimal, reproducible setup.
