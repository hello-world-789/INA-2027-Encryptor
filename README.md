# INA-2027-Encryptor / INA-2027-02-Encryptor

**INA-2027** is a browser-based educational cipher tool. What started as a simple Caesar cipher with random per-character shifts grew into a stream cipher with key-driven case randomization, non-alphabet symbol shifting, and a scrambled-output grid — all in a single `index.html` with no dependencies.

**Language note:** the page interface supports **EN / RU** (English is the default). Key format markers stay in Latin script in both languages.

## Modes

### INA-2027 (alphabet mode)
- Supports Latin (A-Z, a-z) and Cyrillic (А-Я, а-я) alphabets, digits 0-9.
- Every character gets its own random shift, so classic frequency analysis finds nothing.

### INA-2027-02 (byte mode)
- Encodes the message in UTF-8 and encrypts **every byte** — letters, digits, punctuation, spaces, emoji, anything.
- Output is raw characters: each byte becomes the Unicode character with the same code point (0-255). Copy the ciphertext **entirely** — some bytes are invisible control characters, and one of them (0x0A) may show up as a line break. This is by design: the output looks like pure noise.

## Key features

### RR — Random Registr
Per-letter case bits stored in the key (`0` = lowercase, `1` = UPPERCASE). Case in the ciphertext is random, so it leaks nothing about the original.

### RSNAS — Random Sdvig (No Alphabet Symbols)
A separate shift for every non-alphabet character (space, punctuation, digits), shifted along its own 43-symbol alphabet. Negative values are supported (e.g. `-1` shifts a digit to the character "before 0"). Word boundaries disappear.

### POS — random line & position scattering
The ciphertext is scattered across a grid: each real character goes to a random line and position, all other cells are filled with random filler. Line and position ranges are user-configurable, and the actual grid size is written to the key. Newlines and tabs are encoded like any other character, so the text skeleton (indentation, structure mask) is invisible. If the grid is too small it expands automatically — there is no hard size limit.

## Key format

A full key looks like this:

```
3 -1 5 2 -4 ... (one shift per character)

---RR REGISTR PRIVATE KEY---
1 0 1 0 1 ...

---RSNAS SDVIG PRIVATE KEY---
-1 0 2 ...

---POS PRIVATE KEY---
L1-5 P1-60
3:17 1:42 2:8 ...
```

A legacy key (plain space-separated numbers, no sections) still decrypts — it just behaves like the old version without RR/RSNAS/POS.

## What attacks it survived (and why)

- **Frequency analysis** — killed by per-character random shifts: the symbol distribution is flat noise.
- **Case leakage** — killed by RR: capital letters no longer mark word starts.
- **Word boundaries / digits / punctuation** — killed by RSNAS.
- **Structure skeleton** (line breaks, indentation, character-class mask) — killed by POS: every real character is indistinguishable from filler.
- **Message length** — blurred by the filler: the real character count is a tiny fraction of the grid.

With a truly random, never-reused key, the cipher is as unbreakable as a one-time pad on its alphabet.

## Honest limitations (read this)

This is an **educational project**. Do not use it for real secrets:

- The key lives in the browser (textarea, clipboard) — malware on the machine reads the clipboard before you even send the ciphertext.
- Reusing a key on two messages breaks everything: classic subtraction attack.
- The key must be delivered somehow — if that channel is secure, the message could have been too.
- If you need real cryptography, use vetted, standardized tools.

## Run

Open `index.html` in any modern browser — that's it. Or serve it via GitHub Pages.

## License

MIT
.
