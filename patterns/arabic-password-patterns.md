# Arabic & Egyptian Password Pattern Catalog

Each pattern: what it looks like, why it is weak, and how to detect it. These are the habits the [Arabic and Multilingual Password Auditor](https://zylalabs.com/api-marketplace/other/arabic+and+multilingual+password+auditor+api/15605) scores against. Tools like zxcvbn (English-only, unmaintained since ~2017) miss most of them.

## 1. Egyptian mobile numbers

`01012345678`, `01198765432`, `01234567890`, `01555555555`

Egyptian mobiles are 11 digits starting `010`, `011`, `012` or `015`. Using your own number as a password is extremely common, and it is the first thing a targeted attacker tries.

```regex
^(01[0125][0-9]{8})$
```

Detection should also trigger when the number is embedded with separators or a country prefix (`+20`, `0020`).

## 2. Arabic-Indic digits

`١٢٣٤٥٦٧٨٩`, `٠١٠١٢٣٤٥٦٧٨`, `١٩٩٠`

Unicode Eastern Arabic digits `U+0660..U+0669` (٠١٢٣٤٥٦٧٨٩) and Extended Arabic-Indic `U+06F0..U+06F9` (۰۱۲۳۴۵۶۷۸۹). Users type their PIN or birth date with an Arabic keyboard and believe it is "different". Normalize to ASCII digits before any analysis - `١٢٣٤٥٦` is `123456`.

## 3. Arabizi (Arabic chat alphabet)

`m7md`, `a7med`, `7ossam`, `3omar`, `5aled`, `3abdallah`

Arabic sounds written with Latin letters and digits: `7`=ح, `3`=ع, `5`=خ, `2`=ء/أ, `7`/`h` variants, `8`=غ in some conventions. An English-only dictionary never sees these, so `m7md_2020` scores "moderate" in most tools while being a name plus a year.

## 4. Arabic keyboard walks

`صثقفغع`, `شسيبلا`, `قفغعهخح`, `ضصثقفغعهخحجد`

The Arabic (101) layout equivalent of `qwerty` - runs of adjacent keys on the Arabic home/top rows. See [../keyboard/arabic-101-layout.md](../keyboard/arabic-101-layout.md) for the full key map. Detection: map Arabic characters back through the layout and run the same spatial-walk detection used for QWERTY.

## 5. Arabic names, both scripts

`محمد123`, `mohamed2020`, `محمود1995`, `7ossam1234`

Given names in Arabic script, Latin transliteration, and Arabizi, usually glued to a digit run or a year. A serious Arabic-aware dictionary needs all three forms per name, plus common transliteration variants (mohamed/mohammed/muhammad/mohammad).

## 6. Dates

`01011990`, `19900101`, `01/01/1990`, `15031985`

DDMMYYYY and YYYYMMDD with years 1950-2029, with or without separators. Not Arabic-specific, but the dominant pattern in regional breaches is name+DDMMYYYY.

```regex
(0[1-9]|[12][0-9]|3[01])(0[1-9]|1[0-2])(19[0-9]{2}|20[0-3][0-9])
(19[0-9]{2}|20[0-3][0-9])(0[1-9]|1[0-2])(0[1-9]|[12][0-9]|3[01])
```

## 7. Diacritics and tatweel

`مُحَمَّد`, `محـــمد`

Arabic diacritics (U+064B..U+0652) and tatweel/kashida (U+0640) added to a name to "make it unique". Strip them during normalization; the base word is what matters.

## 8. Leetspeak on top of all of the above

`P@ssw0rd`, `m0h@m3d`, `@hmed1990`

The usual `@`→a, `0`→o, `3`→e, `$`/`5`→s, `7`→t substitutions apply to transliterated Arabic names too. Detection: map substitutions back, then run dictionary segmentation (longest match first) over the result.

---

*Samples to test against live in [`../lists/`](../lists/). If you maintain a password strength tool or a security wordlist, pull requests with more regional patterns are welcome.*
