*[Version française](Traduire-Kaze)*

Kaze is available in **English** and **French**. Users pick the language in *Settings → General → Language* (*Like Windows* by default); changing it reloads the interface and Kaze's internal pages.

## How it works

French is the source language. Every text is written in French in the code, wrapped in `t('…')`, and that French text is the key in the English dictionary.

| File | Role |
|---|---|
| [`src/shared/i18n.ts`](https://github.com/KobeStars/kaze/blob/main/src/shared/i18n.ts) | `t()`, `N_()`, `setLang()`, `locale()` |
| [`src/shared/i18n-en.ts`](https://github.com/KobeStars/kaze/blob/main/src/shared/i18n-en.ts) | French text → English text (about 820 entries) |
| [`scripts/i18n.mjs`](https://github.com/KobeStars/kaze/blob/main/scripts/i18n.mjs) | Check run by `npm run i18n` and every build |
| `build/license_en.txt`, `build/license_fr.txt` | The installer's license page in each language |

```ts
t('Nouvel onglet')                                  // "New tab"
t('{n} onglet(s) en veille', { n: 3 })              // variables: {name}, same in both languages
```

## Adding or changing a text

1. Write it in French in the code, inside `t('…')`. Use `{name}` for variables instead of building the sentence with `+` or template strings.
2. Add the English version to `src/shared/i18n-en.ts`, with exactly the same `{variables}`.
3. Run `npm run i18n`. It reports:
   - `MANQUANT`: a text without translation;
   - `VARIABLES`: variables that differ between French and English;
   - `GABARIT`: a `t(\`…\`)` template string the script can't read;
   - `INUTILE`: a dictionary entry nobody uses anymore.

## Lists defined when a module loads

- **In pages** (interface, home, Studio), `t()` works anywhere: `src/renderer/src/commun/langue.ts` is imported first and sets the language before any other module runs.
- **In the main process**, the language is only known after Electron is ready. Mark texts in module-level lists with `N_('…')` and translate them where they're used with `t(text)`.

## Checking the result

Create a test profile with a `parametres.json` containing `{"language":"en"}`, then run Kaze with `KAZE_PROFIL=<profile>`, `KAZE_AUTOTEST=<folder>` and `KAZE_AUTOTEST_LANGUE=1`. Kaze opens the home page, the welcome page, Studio, Souffle, the drawers and every settings section, collects all visible text, lists the lines that look French and checks that switching language live works.

## Adding another language

The code is ready for more languages: add a dictionary next to `i18n-en.ts`, extend `Lang`, `LANGUAGES` and `resolveLang()` in `i18n.ts`, add the option in *Settings → General*, and add the installer language in `electron-builder.yml` with its `build/license_<lang>.txt`. Open an issue first if you'd like to help with a translation.
