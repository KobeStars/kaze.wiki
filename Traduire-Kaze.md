*[English version](Translating-Kaze)*

Kaze existe en **français** et en **anglais**. On choisit la langue dans *Paramètres → Général → Langue* (*Comme Windows* par défaut) ; en changer recharge l'interface et les pages internes.

## Fonctionnement

Le français est la langue source. Chaque texte s'écrit en français dans le code, entouré de `t('…')`, et ce texte français sert de clé dans le dictionnaire anglais.

| Fichier | Rôle |
|---|---|
| [`src/shared/i18n.ts`](https://github.com/KobeStars/kaze/blob/main/src/shared/i18n.ts) | `t()`, `N_()`, `setLang()`, `locale()` |
| [`src/shared/i18n-en.ts`](https://github.com/KobeStars/kaze/blob/main/src/shared/i18n-en.ts) | Texte français → texte anglais (environ 820 entrées) |
| [`scripts/i18n.mjs`](https://github.com/KobeStars/kaze/blob/main/scripts/i18n.mjs) | Vérification lancée par `npm run i18n` et à chaque compilation |
| `build/license_en.txt`, `build/license_fr.txt` | La page de licence de l'installateur dans chaque langue |

```ts
t('Nouvel onglet')                                  // "New tab"
t('{n} onglet(s) en veille', { n: 3 })              // variables : {nom}, identiques dans les deux langues
```

## Ajouter ou modifier un texte

1. Écrivez-le en français dans le code, dans `t('…')`. Utilisez `{nom}` pour les variables au lieu de construire la phrase avec `+` ou un gabarit.
2. Ajoutez sa version anglaise dans `src/shared/i18n-en.ts`, avec exactement les mêmes `{variables}`.
3. Lancez `npm run i18n`. Il signale :
   - `MANQUANT` : un texte sans traduction ;
   - `VARIABLES` : des variables différentes entre le français et l'anglais ;
   - `GABARIT` : un `t(\`…\`)` que le script ne peut pas lire ;
   - `INUTILE` : une entrée du dictionnaire qui ne sert plus.

## Listes définies au chargement d'un module

- **Dans les pages** (interface, accueil, Studio), `t()` marche partout : `src/renderer/src/commun/langue.ts` est importé en premier et règle la langue avant tous les autres modules.
- **Dans le processus principal**, la langue n'est connue qu'une fois Electron prêt. Marquez les textes des listes définies au niveau du module avec `N_('…')` et traduisez-les à l'usage avec `t(texte)`.

## Vérifier le résultat

Créez un profil de test avec un `parametres.json` contenant `{"language":"en"}`, puis lancez Kaze avec `KAZE_PROFIL=<profil>`, `KAZE_AUTOTEST=<dossier>` et `KAZE_AUTOTEST_LANGUE=1`. Kaze ouvre l'accueil, la bienvenue, Studio, Souffle, les tiroirs et chaque section des paramètres, relève tous les textes affichés, liste les lignes qui ont l'air françaises et vérifie que le changement de langue en direct fonctionne.

## Ajouter une autre langue

Le code est prêt pour d'autres langues : ajoutez un dictionnaire à côté de `i18n-en.ts`, complétez `Lang`, `LANGUAGES` et `resolveLang()` dans `i18n.ts`, ajoutez l'option dans *Paramètres → Général*, puis la langue de l'installateur dans `electron-builder.yml` avec son `build/license_<langue>.txt`. Ouvrez d'abord une issue si vous voulez aider à traduire.
