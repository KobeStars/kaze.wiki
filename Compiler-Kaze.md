*[English version](Building-from-source)*

Kaze est construit avec Electron (version castLabs, pour Widevine), TypeScript, Vite (electron-vite) et React. Il se développe et se compile sous **Windows 10 ou 11**, avec **Node.js 22** ou plus récent. Le guide complet est dans [docs/DEVELOPPEMENT.md](https://github.com/KobeStars/kaze/blob/main/docs/DEVELOPPEMENT.md).

## Démarrer

```bash
git clone https://github.com/KobeStars/kaze.git
cd kaze
npm install          # installe aussi le binaire Electron (postinstall)
npm run dev          # interface avec rechargement à chaud
```

| Commande | Rôle |
|---|---|
| `npm run dev` | Kaze avec rechargement à chaud |
| `npm run build` | Vérification des traductions et des types, puis compilation dans `out/` |
| `npm run preview` | Lance la version compilée |
| `npm run dist` | Installateur Windows : `dist/Kaze-Setup-<version>.exe` |
| `npm run typecheck` | Traductions, puis types (processus principal, preloads, interface) |
| `npm run i18n` | Vérifie que chaque texte de l'interface a sa traduction anglaise |
| `npm run tor` | Télécharge le Tor Expert Bundle officiel (version et SHA-256 figées) |
| `npm run logo` | Génère toutes les icônes à partir du logo |
| `npm run polices` | Ne garde de Shippori Mincho que les kanji utilisés (≈ 500 Ko au lieu de 11 Mo) |

Pour tester sans toucher à votre profil : `KAZE_PROFIL=C:\chemin\profil-test` envoie favoris, historique et cookies dans ce dossier.

Si `npm run dist` échoue sur un `!include` de NSIS, placez le projet dans un dossier au chemin court.

## Netflix, Spotify et la signature VMP

Widevine est fourni par l'Electron de castLabs, mais Netflix et Spotify exigent en plus une **signature VMP**. Après la compilation, `scripts/vmp.cjs` signe l'application avec `castlabs-evs` s'il le trouve (compte gratuit chez castLabs : `py -m pip install castlabs-evs`, puis `py -m castlabs_evs.account signup`). Sans lui, l'installateur se construit quand même ; seuls les contenus protégés refuseront de se lire.

## Architecture

```
src/
  main/        processus principal : onglets, sessions, services (Bouclier, Brume, Brise,
               Tempête, mode responsive, extensions, mises à jour…), serveur de Kaze Studio, IPC typé
  preload/     ponts entre les pages et Electron (contextBridge)
  shared/      types, contrat IPC (zod), paramètres, thèmes, templates, traductions
  renderer/    l'interface (React), les pages internes (accueil, bienvenue) et Kaze Studio
site/          le site de présentation (GitHub Pages)
```

- **Le processus principal est la source de vérité** : il diffuse l'état complet, l'interface l'affiche et envoie des commandes.
- Les pages sont des `WebContentsView` placées dans les zones que l'interface mesure.
- **Sécurité** : `contextIsolation`, `sandbox`, pas de `nodeIntegration`, CSP stricte, protocole `kaze://` au lieu de `file://`, chaque message IPC vérifié (expéditeur + arguments zod).

## Tests automatiques

`KAZE_AUTOTEST=<dossier>` lance Kaze dans une fenêtre cachée, déroule un scénario et écrit des captures et un `rapport.txt` dans ce dossier (version de développement uniquement). Scénarios : ajouter `KAZE_AUTOTEST_VPN=1`, `_DRM`, `_RESPONSIVE`, `_OUVRIR`, `_TEMPLATES`, `_FONDS`, `_EXT`, `_LANGUE` ou `_VITRINE` ; `KAZE_AUTOTEST_VISIBLE=1` affiche la fenêtre.

## Versions

Les versions publiques sont publiées sur [GitHub Releases](https://github.com/KobeStars/kaze/releases), où les Kaze installés vont chercher leurs mises à jour. Le workflow [`.github/workflows/publier.yml`](https://github.com/KobeStars/kaze/blob/main/.github/workflows/publier.yml) peut aussi construire Kaze sur les machines Windows de GitHub.

## Contribuer

Signalements de bugs et pull requests sont bienvenus. Le code est sous licence MIT ; le nom « Kaze » et le logo sont réservés : une version modifiée publiée doit prendre un autre nom et un autre logo.
