# Languages

Pogue speaks 15 languages:

| Language | Shown as |
|---|---|
| English | English |
| Māori | Te Reo Māori |
| Chinese (Simplified) | 简体中文 |
| French | Français |
| Russian | Русский |
| Spanish | Español |
| Portuguese (Brazil) | Português (Brasil) |
| German | Deutsch |
| Japanese | 日本語 |
| Korean | 한국어 |
| Italian | Italiano |
| Polish | Polski |
| Ukrainian | Українська |
| Turkish | Türkçe |
| Pirate English | Pirate |

## Changing the language

Pogue starts in your system's language when it has it, and in English otherwise.

1. Open **Settings** (the gear at the top right).
2. In **General**, choose from the **Language** list. **The system's (…)** follows your system's language again.

The change is immediate.

Chinese, Japanese and Korean need a font of their own. Most desktops have one, and Pogue uses it; if yours doesn't, Pogue downloads one once (it's checked before use), showing English until it's ready.

Some text always stays in English: crash reports, analytics and logs, which are read by the developer.

## Helping translate

Corrections and better wording are very welcome, especially from native speakers.

Pogue's text lives in the [`i18n`](https://github.com/geoffwoollams/pogue/tree/main/i18n) folder of its repository:

- `pogue.pot` lists every piece of English text Pogue shows.
- One `.po` file per language: `mi.po` (Māori), `zh-CN.po`, `fr.po`, `ru.po`, `es.po`, `pt-BR.po`, `de.po`, `ja.po`, `ko.po`, `it.po`, `pl.po`, `uk.po`, `tr.po` and `en-x-pirate.po`.

Each entry is the English (`msgid`) and its translation (`msgstr`). They're plain text files, and any `.po` editor (Poedit, Lokalize, GNOME Translation Editor) opens them.

A few things to keep:

- Words in braces, such as `{title}` or `{n}`, are filled in by Pogue. Keep them exactly as they are (translated sentences can put them in any order).
- Entries with a count have a form for each plural your language uses (`msgstr[0]`, `msgstr[1]` ...).
- Translate whole sentences naturally, the way your language would say them, rather than word for word.
- Leave product names as they are: Pogue, wine-pogue, Wine, Proton, DOSBox-X, Steam, Xbox ...

Then open a pull request on [Pogue's repository](https://github.com/geoffwoollams/pogue), or an issue with your suggestions if that's easier.

If you build Pogue yourself, `cargo test i18n` checks every language: it reports missing translations and any `{names}` that don't match the English.

### Māori

The Māori translation follows a glossary, [`i18n/GLOSSARY-mi.md`](https://github.com/geoffwoollams/pogue/blob/main/i18n/GLOSSARY-mi.md): one term per idea, with where each comes from (Te Taura Whiri i te Reo Māori's terms, Te Aka Māori Dictionary, Microsoft's Māori Windows), and the conventions used: macrons always, verb-first sentences, and which names stay in English. Terms marked **[check]** are coinages with no established word yet: a native speaker's view on those is especially valuable.
