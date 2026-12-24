# Installing Subete ga F ni Naru: The Perfect Insider, the English translation (v1.0)

The download contains only the changes to the game's files, not the game. You need your own copy of
**Subete ga F ni Naru (Japan)** (SLPS-03413), the Redump version.

## What you need

- The Japanese game as in the Redump version. The file that gets patched must be exactly:

  | File | Size | SHA-1 |
  |---|---|---|
  | `Subete ga F ni Naru (Japan).bin` | 707,900,256 bytes | `7467885c60045641a60b5fb1d7eb256169d7d395` |

  Your file may have another name. What matters is the size and the checksum. With any other file
  the patch refuses to apply.
- xdelta3, or a front end for it such as Delta Patcher or xdelta UI. Rom Patcher JS in a web browser also applies `.xdelta` files. The download does not include a patching program.
- A PlayStation emulator such as DuckStation, or a console that runs disc images.

## What is in the zip

| File | What it is |
|---|---|
| `SubeteGaF-EN-v1.0.xdelta` | The patch |
| `Subete ga F ni Naru (English).cue` | Goes next to the patched file |
| `README.txt` | The release notes, with these steps |

## How to apply

### With Delta Patcher

1. Original file = your `Subete ga F ni Naru (Japan).bin`
2. XDelta patch = `SubeteGaF-EN-v1.0.xdelta`
3. Tick "Backup original file" in the settings, then Apply patch.
4. Rename the patched file to `Subete ga F ni Naru (English).bin`.

### With the command line

```
xdelta3 -d -s "Subete ga F ni Naru (Japan).bin" "SubeteGaF-EN-v1.0.xdelta" "Subete ga F ni Naru (English).bin"
```

To check the result, the patched file must be:

| File | Size | SHA-1 |
|---|---|---|
| `Subete ga F ni Naru (English).bin` | 707,900,256 bytes | `92c276b1e314cd6c77ccc636eb35bf58d28a4605` |

## After patching

- A save state made on the Japanese game keeps the old program and text in memory, so boot the game fresh after patching. Memory card saves work.

## Problems

- "The patch does not apply" or a checksum error: your file is not the Redump version, or it was already
  patched. Start again from an untouched copy.
- The game shows Japanese text after loading a save state: the state was made with the Japanese game.
  Boot the game fresh.

If something else goes wrong, open an issue on the project page and say which file you patched and what
happened.
