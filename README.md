# Biome VS Code caret jump reproduction

This repository is a minimal reproduction for a caret movement issue in VS Code when using the `biomejs.biome` extension as the default formatter.

## Versions

- VS Code: 1.111.0
- Biome VS Code extension: 3.5.0
- Biome CLI: 2.4.7
- OS: macOS

## What this repository demonstrates

When saving `src/repro.ts` with `Cmd+S`:

- the blank line between object properties is preserved
- the indentation on that blank line is removed
- if the caret is placed on that blank line at the same column as the `f` in `first` and the `s` in `second`, it moves to column 1
after save

The formatted file itself matches the Biome CLI output, but the caret movement happens during save in the editor.

## Setup

1. Run `npm install`.
2. Open this folder in VS Code.
3. Install the recommended extension `biomejs.biome` if it is not already installed.

## Steps to reproduce

1. Open `src/repro.ts`.
2. Place the caret on the blank line between `first: 1,` and `second: 2,`.
3. Position the caret at the same column as the `f` in `first` and the `s` in `second`.
4. Press `Cmd+S`.

## Expected behavior

I am not sure whether this caret movement is intended.

Even if removing the indentation on that blank line is expected, I would expect the caret position to remain more stable instead of jumping to column 1 on save.

## Actual behavior

The blank line is preserved, but its indentation is removed on save.
If the caret is placed at that indentation column before saving, it moves to column 1.

## CLI comparison

Running `npx biome format src/repro.ts` preserves the blank line, but outputs it as an empty line without indentation.