# The Arabic (101) Keyboard Layout and Password Walks

When an Arabic speaker types "a random run of keys" as a password, they run a finger across the **Arabic** layout, not QWERTY. English-centric tools (zxcvbn included) score these runs as high-entropy strings. They are not.

## QWERTY key -> Arabic (101) character

| Key | AR | Key | AR | Key | AR |
|-----|----|-----|----|-----|----|
| q | ض | a | ش | z | ئ |
| w | ص | s | س | x | ء |
| e | ث | d | ي | c | ؤ |
| r | ق | f | ب | v | ر |
| t | ف | g | ل | b | لا |
| y | غ | h | ا | n | ى |
| u | ع | j | ت | m | ة |
| i | ه | k | ن | , | و |
| o | خ | l | م | . | ز |
| p | ح | ; | ك | / | ظ |
| [ | ج | ' | ط |   |   |
| ] | د |   |    |   |   |

## What this means

- `qwerty` typed on an Arabic layout comes out as `ضصثقفغ`.
- Home-row walks: `شسيبلا` (asdfgh), `صثقفغعهخحجد` (the full top row + home keys).
- The word `لا` is a single key (`b`), so "la"-heavy strings collapse to very few keystrokes.

## Detection approach

1. Build the reverse map (Arabic char -> QWERTY key), including the two-char `لا` case.
2. Translate the candidate password through it.
3. Run standard spatial-walk detection (adjacent keys, rows, diagonals) on the translated sequence.
4. Penalize like an English walk of the same length.

The [auditor's engine](https://zylalabs.com/api-marketplace/other/arabic+and+multilingual+password+auditor+api/15605) implements exactly this and reports `AR Keyboard walks detected (N)` in its findings.
