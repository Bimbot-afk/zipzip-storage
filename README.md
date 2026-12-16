# ZIPZIP... zap?

An actual and real storage system written in Python that does the exact opposite of a normal `.zip`. Instead of making your files smaller, it turns every single byte into a bunch of `zip` and `zap` words and saves them into a `.zipzip` file.

Even though it's a joke format, it is completely lossless. You can zip files or whole folders and get them back byte for byte with the original extension, as long as you don't lose your decryption key.

## What it does

- Turns any file or folder into a `.zipzip` text file full of `zip` and `zap` (67 per line).
- Generates a random 6-character hex key every time you zip something, used to shuffle the byte mapping.
- Adds a tiny encrypted signature so `unzip` tells you if the key is wrong instead of spitting out a broken file.
- Saves a 5-letter header at the start of the file so `unzip` already knows the original extension (or if it was a folder).
- Includes an interactive terminal CLI (`zipzip`) with colors, basic navigation, and file selection.
- Optional audio preview (`zip -l`) using `pyttsx3` that reads a few random `zip`/`zap` blocks out loud into a `.aiff` file.

## How it works

1. When you run `zip`, it reads the raw bytes of the file (or packs a folder in memory with `tarfile`).
2. It generates a random key and shuffles all 256 byte values (`0` to `255`) using that key as the seed. It also prepends a short signature (`zipzapzip`) to the bytes before mapping them, so the decoder can check if the key matches later.
3. At the top of the `.zipzip` file, it writes a 5-letter code made of `z`, `i`, `p`, and `a` representing the file type, followed by `|`.
4. Each byte ID `N` gets written as `N` random `zip` (80%) or `zap` (20%) words, plus a final `zip|`. Since both `zip` and `zap` are 3 letters long, the randomness doesn't break decoding.
5. On `unzip`, it strips newlines, reads the 5-letter type header, splits by `|`, calculates `(len(block) // 3) - 1` for each block, and maps everything back with your key. If the decrypted bytes don't start with `zipzapzip`, it rejects the key.

Supported file type headers: `.dir` (folders), `.txt`, `.pdf`, `.docx`, `.xlsx`, `.pptx`, `.jpg`, `.png`, `.mp3`, `.mp4`, `.zip`, `.html`, `.css`, `.js`, `.py`, `.json`. Anything else defaults to `.txt`.

## Setup

Needs Python 3.8+.

```bash
git clone https://github.com/Bimbot-afk/zipzip-storage.git
cd zipzip-storage
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -e .
```

## Usage

Run the CLI from your terminal:

```bash
zipzip
```

Commands inside the CLI:

- `ls` - list files and folders in the current directory with numbers
- `cd <folder>` - move to another folder
- `zap <number>` - select a file or folder from `ls`
- `chezip` - check which file is currently selected
- `cleanzip` - clear the current selection
- `zip` - encode the selected file/folder to `.zipzip` and print the decryption key
- `zip -l` - also generate a `.aiff` voice preview of random blocks
- `zip -r` - keep the original file/folder instead of deleting it (you can combine flags like `zip -l -r`)
- `unzip` - ask for the key and restore the selected `.zipzip` file/folder
- `unzip -r` - keep the `.zipzip` file after restoring
- `help` or `?` - show commands
- `exitzip` - quit

Heads up: by default `zip` deletes the original file/folder and `unzip` deletes the `.zipzip` file once it finishes. Use `-r` if you want to keep them, and save the key it prints out because there is no way to recover the file without it.

### Quick example

```text
>>> cd sample
Current Folder: .../zipzip-storage/sample
>>> ls
# 1 pdf.pdf
# 2 the-veredict.txt
# 3 verity.jpg
>>> zap 2
File .../zipzip-storage/sample/the-veredict.txt selected
>>> zip -r
12.5% ====
...
100.0% ================================
ZIP ZIP COMPLETE :D
File successfully compressed to: .../zipzip-storage/sample/the-veredict.zipzip
🔑 Decryption key (save this to unzip!): A3F91C
```

To bring it back:

```text
>>> ls
>>> zap 4
>>> unzip
Enter the decryption key >>> A3F91C
File successfully recovered to: .../zipzip-storage/sample/the-veredict.txt
```

## Repo layout

- `zipzip_storage/main.py` - interactive CLI (`cmd.Cmd`) and file/folder handling
- `zipzip_storage/encoder.py` - byte shuffling, file-type header, and `zip`/`zap` encoding
- `zipzip_storage/decoder.py` - header reading, key check, and decoding
- `zipzip_storage/zip_listen.py` - TTS `.aiff` preview with `pyttsx3`
- `zipzip_storage/cutezip.py` - terminal colors and ASCII banner
- `sample/` - test files
