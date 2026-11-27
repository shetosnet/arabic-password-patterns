# Arabic & Egyptian Password Patterns

Research notes and wordlist samples on how Arabic-speaking users actually build passwords: Arabizi, Arabic-Indic digits, Egyptian mobile numbers, Arabic keyboard walks, local names and date habits.

Maintained by [Abdallah Ibrahim](https://github.com/shetosnet), author of the **[Arabic and Multilingual Password Auditor](https://zylalabs.com/api-marketplace/other/arabic+and+multilingual+password+auditor+api/15605)** API (10,000 requests/month for $24.99 on Zyla API Hub). The auditor's engine applies every pattern documented here; this repo is the open research layer around it, not the product itself.

**[Live scored examples](https://shetosnet.github.io/arabic-password-patterns/)** - real outputs of the auditor on the habits below.

## What's inside

- [`patterns/arabic-password-patterns.md`](patterns/arabic-password-patterns.md) - the pattern catalog: what each habit looks like, why it is weak, and detection regexes you can reuse.
- [`keyboard/arabic-101-layout.md`](keyboard/arabic-101-layout.md) - the Arabic (101) keyboard layout mapped to QWERTY, and why "صثقفغع" is the Arabic "qwerty".
- [`lists/egyptian-password-habits.txt`](lists/egyptian-password-habits.txt) - constructed examples of the documented habits (mobile numbers, name+year, walks). Useful for testing password strength tools for Arabic blind spots.
- [`lists/arabic-names-sample.txt`](lists/arabic-names-sample.txt) - a 60-entry sample of the auditor's 237-variant Arabic/Egyptian name dictionary (Latin, Arabizi and Arabic script). The full curated list ships inside the product.

## Quick test for your own tool

Feed these to any password strength checker. If most of them score "strong", the tool has an Arabic blind spot:

| Password | Habit |
|---|---|
| `m7md_2020` | Arabizi name + year |
| `01012345678` | Egyptian mobile number |
| `صثقفغعهخحجد` | Arabic keyboard walk |
| `١٢٣٤٥٦٧٨٩` | Arabic-Indic digits (123456789) |
| `محمد12345` | Arabic name + digit run |
| `ahmed1990` | Name + birth year |

## ملخص بالعربي

الريبو ده بيوثّق أنماط كلمات السر الشائعة عند المستخدمين العرب والمصريين: أرقام الموبايل، الأسماء بالعربيزي، مشيات الكيبورد العربي، والأرقام العربية (١٢٣). القوائم هنا عينات مفتوحة للباحثين، والأداة الكاملة متاحة كـ API على [Zyla](https://zylalabs.com/api-marketplace/other/arabic+and+multilingual+password+auditor+api/15605).

## License

MIT (see [LICENSE](LICENSE)). Detection regexes and the habits list: use them anywhere, attribution appreciated.
