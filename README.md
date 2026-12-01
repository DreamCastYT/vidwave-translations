# VidWave translations

These files translate the VidWave interface. Anyone can help: fix a translation, finish a language, or add a new one.

| File | Language |
|---|---|
| `en.json` | English – the source list of every text on the site (do not translate this one) |
| `de.json` | Deutsch |
| `es.json` | Español |
| `pl.json` | Polski |

## How the files work

Each file is a JSON object. The **key** (left) is the original English text, the **value** (right) is the translation:

```json
"Add to Favorites": "Agregar a favoritos",
```

- Change only the value on the right. Never change the key: it must match `en.json` exactly.
- A text that is missing (or left empty) is shown in English, so a partly translated language is fine.
- Keys that start with `_` (like `_meta`) are notes, not site text.

### Placeholders

Keep everything in curly braces exactly as it is. You can move it inside the sentence:

```json
"Hello, {user}": "Hola, {user}",
"{link}Log in{/link} to create playlists.": "{link}Inicia sesión{/link} para crear listas.",
```

- `{user}`, `{site}`, `{n}`, `{date}`… are replaced by a value (a name, a number, a date).
- `{link}…{/link}` (and `{join}`, `{login}`, `{terms}`, `{privacy}`…) mark the part of the sentence that becomes a link. Keep both the opening and the closing tag.
- Do not add HTML. It is shown as plain text.

### Plurals

Some keys contain `|` and their value is a list of forms:

```json
"{n} rating|{n} ratings": ["{n} ocena", "{n} oceny", "{n} ocen"]
```

- English, German, Spanish and most languages: 2 forms – `[one, other]`.
- Polish: 3 forms – `[1, 2–4 (also 22–24, 32–34…), 5+ (also 0, 11–19, 25–31…)]`.
- For a new language with different plural rules, say so in your pull request.

### Dates

Month and day names (`"November"`, `"Mon"`…) are used in dates. In Polish they are in the genitive case (`"listopada"`), because dates read "29 listopada 2026".

## Adding a new language

1. Copy `en.json` to `<code>.json`, using a two-letter [ISO 639-1](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) code (for example `de.json`, `fr.json`).
2. Translate the values (you do not have to finish everything at once).
3. Change `_meta` to a short note in your language.
4. Open a pull request. The language is switched on in the site's code when it is added.

## Checking your file

- The file must be valid JSON (no trailing comma after the last line, straight `"` quotes). Paste it into any JSON validator if unsure.
- Keep the same placeholders as the key.
- Use the site's tone: short, friendly, the classic late-2000s video-site style.

Not translated: user content (video titles, descriptions, comments), the administration panel and the legal pages (Terms of Use, Privacy Policy), where the English version applies.
