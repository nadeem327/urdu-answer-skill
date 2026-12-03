# Urdu Answer Skill

A [Claude Code](https://claude.com/claude-code) skill that makes Claude **always answer the user in pure Urdu script (اردو رسم الخط / نستعلیق)** — never Roman Urdu or English, unless the user explicitly asks otherwise.

## کیا کرتا ہے (What it does)

- **ہر جواب خالص اردو رسم الخط میں** — ہاں، نہیں، بتائیں، کروں گا (نہ کہ `haan`, `nahi`, `batao`)
- **تکنیکی چیزیں ویسے رہتی ہیں** — فائل کے راستے، کمانڈز، کوڈ، URLs، ماڈل/پرووائیڈر نام (جیسے `KernelSU Next v3.4.2`, `Noto Nastaliq Urdu`)
- **خود بخود لاگو** — ہر گفتگو میں، صارف کی مرضی تک

## Why it matters

Urdu speakers often type in Roman Urdu (Latin script) for convenience, but prefer to **read** in the beautiful Nastaliq script. This skill ensures the AI replies in the script the reader actually wants — while keeping technical identifiers (paths, commands, code) in their original Latin form so they stay clickable and copyable.

## Installation

### From GitHub (recommended)

```bash
claude skill install nadeem327/urdu-answer-skill
```

### Manual

Copy the `urdu-answer` folder into:

- **Personal** (only you): `~/.claude/skills/urdu-answer/`
- **Project** (shared via git): `.claude/skills/urdu-answer/`

## Usage

Once installed, the skill applies automatically. It triggers on every conversation with this user.

### Example

User asks (in Roman Urdu): `1DM mein download kaisay karoon?`

Claude replies (pure Urdu script):

> **1DM میں ڈاؤن لوڈ کرنے کے لیے یہ کمانڈ چلائیں:**
> ```bash
> su -c "am start -n idm.internet.download.manager.plus/idm.internet.download.manager.UrlHandlerDownloader -a android.intent.action.VIEW -d 'https://example.com/file.zip'"
> ```

## License

MIT — free to use, modify, and redistribute. See [LICENSE](LICENSE).

## Author

- **GitHub**: [nadeem327](https://github.com/nadeem327)
