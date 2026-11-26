*[English version](Creating-your-theme)*

Ce tutoriel vous guide de l'idée au fichier `.kazetheme` partagé : choisir ses couleurs, les régler dans le créateur de thème, soigner la lisibilité, puis aller plus loin avec les formes, les polices, l'accueil et le CSS.

Comptez 10 minutes pour un premier thème. Tout se passe dans **Paramètres** (<kbd>Ctrl</kbd> + <kbd>,</kbd>).

## Sommaire

1. [Avant de commencer : thème ou template ?](#1-avant-de-commencer--thème-ou-template-)
2. [Trouver son idée](#2-trouver-son-idée)
3. [Ouvrir le créateur de thème](#3-ouvrir-le-créateur-de-thème)
4. [Les 9 couleurs, une par une](#4-les-9-couleurs-une-par-une)
5. [Prendre des couleurs ailleurs](#5-prendre-des-couleurs-ailleurs)
6. [Vérifier la lisibilité](#6-vérifier-la-lisibilité)
7. [Enregistrer, modifier, supprimer](#7-enregistrer-modifier-supprimer)
8. [Un thème clair et un thème sombre qui vont ensemble](#8-un-thème-clair-et-un-thème-sombre-qui-vont-ensemble)
9. [Formes, flou et icônes](#9-formes-flou-et-icônes)
10. [Polices](#10-polices)
11. [Accorder la page d'accueil](#11-accorder-la-page-daccueil)
12. [Aller plus loin avec le CSS](#12-aller-plus-loin-avec-le-css)
13. [Partager son thème](#13-partager-son-thème)
14. [Deux palettes complètes à recopier](#14-deux-palettes-complètes-à-recopier)

---

## 1. Avant de commencer : thème ou template ?

Kaze sépare deux choses :

| | Ce que ça change | Où |
|---|---|---|
| **Thème** | Les 9 couleurs de l'interface | Paramètres → Thèmes |
| **Template** | Un style complet : un thème, plus les formes, le flou, les polices et un peu de CSS | Paramètres → Templates |

Un template est donc un bon point de départ : appliquez celui qui ressemble le plus à votre idée (Sumi-e, Néon Tokyo, Verre givré, Synthwave…), puis retouchez ses couleurs dans le créateur de thème. Si le résultat ne vous plaît pas, **Revenir à mon style d'avant** dans Templates annule tout.

## 2. Trouver son idée

Avant de toucher aux couleurs, décidez trois choses :

- **Clair ou sombre ?** Kaze le déduit tout seul de la couleur de fond, et le transmet aux sites : ceux qui ont un mode sombre le suivront.
- **Une ambiance** : un mot suffit (« thé matcha », « nuit d'été », « papier kraft », « terminal »).
- **Une seule couleur forte** : ce sera l'accent. Le reste de la palette doit rester calme, sinon l'œil ne sait plus où regarder.

Une photo, une affiche ou un fond d'écran que vous aimez est la meilleure source : le créateur de thème sait y prendre des couleurs (étape 5).

## 3. Ouvrir le créateur de thème

1. **Paramètres → Thèmes**.
2. Dans **Choix du thème**, prenez le thème le plus proche de votre idée : il servira de base (Encre et Nuit de Tokyo pour un thème sombre, Washi et Sakura pour un clair).
3. Cliquez sur **Créer un thème** (ou **Modifier ce thème** si c'est déjà l'un des vôtres).

Le créateur s'ouvre avec un champ pour le nom et les 9 couleurs. **L'aperçu est immédiat** : toute l'interface de Kaze change pendant que vous réglez, et reprend son thème si vous annulez.

## 4. Les 9 couleurs, une par une

Cliquez sur une case pour la choisir, puis réglez sa couleur.

| Couleur | Où elle apparaît | Conseil |
|---|---|---|
| **Fond des pages** | Derrière les pages et les grandes zones | Choisissez-la en premier : elle décide si le thème est clair ou sombre. |
| **Barre latérale et titre** | Barre latérale, barre de titre, bandeau d'onglets | Un cran plus sombre que le fond (thème sombre) ou un peu plus soutenu (thème clair). |
| **Panneaux** | Paramètres, Souffle, tiroirs, menus | Légèrement différent du fond, pour que les fenêtres flottantes se détachent. |
| **Onglet actif** | L'onglet sélectionné | Plus clair que la barre latérale en sombre, blanc ou presque en clair. |
| **Barre d'adresse** | Le champ d'adresse et de recherche | Souvent la même que les panneaux. |
| **Bordures** | Séparations et contours | Très proche du fond : on doit la deviner, pas la voir. |
| **Texte** | Tout le texte principal | Le plus contrasté possible avec le fond. |
| **Texte secondaire** | Indications, raccourcis, dates | Entre le texte et le fond, mais encore lisible (voir l'étape 6). |
| **Accent** | Boutons principaux, interrupteurs, sélection, onglet actif | Votre couleur forte. Kaze choisit seul du blanc ou du noir pour le texte posé dessus. |

**Ordre conseillé** : fond → texte → texte secondaire → barre latérale → panneaux → onglet actif → barre d'adresse → bordures → accent. On règle d'abord les grandes surfaces, puis les détails.

> **Astuce** : pour un thème harmonieux, gardez la même teinte pour le fond, la barre latérale, les panneaux et les bordures, en ne changeant que la luminosité. Par exemple, un vert très sombre pour la barre latérale, un peu moins sombre pour le fond, encore un peu moins pour les panneaux.

## 5. Prendre des couleurs ailleurs

- **La pipette** : à côté de chaque couleur, elle prend une couleur **n'importe où à l'écran** (un site, une photo ouverte dans une autre fenêtre…).
- **Couleurs d'une image…** : choisissez une image sur votre PC ; elle s'affiche dans le créateur. Sélectionnez une case (par exemple *Accent*), puis cliquez sur l'image à l'endroit voulu : la case prend cette couleur.

Méthode rapide à partir d'une photo : la zone la plus grande et la plus calme donne le **fond**, la plus sombre la **barre latérale**, le détail le plus vif l'**accent**.

## 6. Vérifier la lisibilité

Un beau thème qu'on ne peut pas lire ne sert à rien. Repères (règles d'accessibilité WCAG) :

| Paire | Rapport de contraste minimum |
|---|---|
| Texte / fond | **4,5:1** (visez 7:1 ou plus) |
| Texte secondaire / fond et panneaux | **4,5:1** |
| Accent / fond (quand l'accent sert de texte : liens, sélection) | **3:1** |

Pour mesurer, collez vos deux couleurs dans un vérificateur de contraste (par exemple celui de WebAIM, en cherchant « WebAIM contrast checker »).

À vérifier aussi, en vrai :

- ouvrez **Souffle** (<kbd>Ctrl</kbd> + <kbd>K</kbd>) et les **Paramètres** : les panneaux se détachent-ils du fond ?
- survolez les onglets : l'onglet actif se distingue-t-il clairement ?
- regardez une page web claire : la barre latérale ne doit pas éblouir à côté.

## 7. Enregistrer, modifier, supprimer

- **Enregistrer et appliquer** sauvegarde le thème sous son nom et l'applique. Il apparaît ensuite dans **Choix du thème**, avec les thèmes fournis.
- Pour le retoucher : sélectionnez-le, puis **Modifier ce thème**.
- Pour le supprimer : la petite corbeille à côté de son nom (**Supprimer ce thème**).

## 8. Un thème clair et un thème sombre qui vont ensemble

Dans **Paramètres → Thèmes → Choix du thème** :

- **Selon l'heure** : un thème clair le jour, un thème sombre la nuit, aux heures que vous choisissez.
- **Comme Windows** : suit le mode clair ou sombre de Windows.

Dans les deux cas, vous choisissez un **Thème clair** et un **Thème sombre**. Pour une vraie paire, créez d'abord la version sombre, puis repartez-en pour la claire en gardant **le même accent** (éventuellement un peu plus foncé en clair pour rester lisible) et la même teinte de fond.

L'option **Couleur d'accent par Courant** remplace l'accent par la couleur de chaque espace de travail : pratique pour savoir d'un coup d'œil dans quel Courant on est.

## 9. Formes, flou et icônes

**Paramètres → Interface** complète les couleurs :

- **Arrondi des coins** : 0 pour un style net (Terminal, Brutaliste), grand pour un style doux (Verre givré, Pastel).
- **Intensité du flou** et **Transparence des panneaux** : les panneaux deviennent translucides et laissent deviner la page derrière. Avec beaucoup de transparence, gardez des couleurs de panneaux contrastées avec le texte.
- **Ombres** : aucune, douces ou marquées.
- **Densité** : compacte, normale ou aérée.
- **Taille** et **style des icônes** : trait, plein ou pinceau.

## 10. Polices

**Paramètres → Polices** règle trois polices : **Interface**, **Titres** et **Éditeur de code (Kaze Studio)**, avec taille, graisse, interlignage et espacement.

- Importez un fichier `.ttf`, `.otf` ou `.woff2`, ou tapez le nom exact d'une police **Google Fonts** (par exemple « Noto Sans JP ») : elle est téléchargée et gardée sur votre PC.
- Une bonne règle : une police sobre pour l'interface, une police avec du caractère pour les titres.

## 11. Accorder la page d'accueil

**Paramètres → Page d'accueil** :

- choisissez un fond qui va avec vos couleurs : un des 20 fonds de la galerie, une couleur unie, un dégradé (deux couleurs de votre palette), votre image ou votre vidéo ;
- réglez **Assombrir le fond** pour que l'horloge et les widgets restent lisibles ;
- adaptez le **style de la barre de recherche** (verre, plein, contour, souligné).

## 12. Aller plus loin avec le CSS

**Paramètres → Avancé → CSS personnalisé de Kaze** applique votre propre CSS à l'interface du navigateur (pas aux sites, ni à la page d'accueil). Les couleurs du thème y sont disponibles sous forme de variables :

| Variable | Contenu |
|---|---|
| `--accent`, `--bg`, `--chrome`, `--surface`, `--text`, `--muted`, `--border`, `--tab`, `--address` | Les 9 couleurs du thème |
| `--on-accent` | Blanc ou noir, lisible sur l'accent |
| `--accent-soft` | L'accent, très transparent (fonds de sélection) |
| `--radius`, `--radius-s`, `--radius-l` | Les arrondis |
| `--ui-family`, `--titres-family`, `--code-family` | Les polices |

Le thème actif est aussi indiqué par `:root[data-theme='sombre']` ou `:root[data-theme='clair']`.

Quelques éléments utiles : `.sidebar` (barre latérale), `.tab` et `.tab.is-active` (onglets), `.address__field` (barre d'adresse), `.toolbar` (barre d'outils), `.titlebar` (barre de titre), `.page-slot__frame` (cadre de la page).

**Exemple** : un onglet actif souligné par l'accent et une barre d'adresse en pilule.

```css
.tab.is-active {
  box-shadow: inset 0 -2px 0 var(--accent);
}
.address__field {
  border-radius: 999px;
  border: 1px solid var(--border);
}
:root[data-theme='sombre'] .sidebar {
  background: color-mix(in srgb, var(--chrome) 88%, var(--accent));
}
```

Inspirez-vous des templates : quand vous en appliquez un, son CSS est copié dans ce champ, avec des commentaires.

> Pour modifier l'apparence d'un **site** (et non de Kaze), utilisez **CSS / JS par site**, juste en dessous.

## 13. Partager son thème

**Paramètres → Partage → Exporter…** crée un fichier `.kazetheme` qui contient :

- les couleurs du thème actif ;
- le choix des polices, l'interface (formes, flou, icônes, barre d'outils), les animations ;
- la page d'accueil (sauf votre image ou vidéo perso) et le CSS personnalisé.

Ne sont **pas** inclus : les fichiers de polices importées, vos images, votre curseur perso et vos règles par site. Si votre thème utilise une police importée, dites à ceux qui l'installent laquelle ajouter (de préférence une police Google Fonts, facile à retrouver).

Pour installer un thème reçu : **Paramètres → Partage → Importer…**, puis choisissez le fichier. Le thème est ajouté à votre liste et appliqué.

Vous pouvez partager vos créations dans une [issue](https://github.com/KobeStars/kaze/issues) : les plus réussies pourraient devenir des templates.

## 14. Deux palettes complètes à recopier

Créez un thème, puis recopiez les valeurs dans chaque case. Les contrastes ont été vérifiés.

**Matcha (clair)** : papier crème et vert thé.

| Couleur | Valeur |
|---|---|
| Accent | `#4F6E24` |
| Fond des pages | `#F3F1E7` |
| Barre latérale et titre | `#E7E4D3` |
| Panneaux | `#FBFAF4` |
| Texte | `#1E2419` |
| Texte secondaire | `#5E6655` |
| Bordures | `#D6D2BE` |
| Onglet actif | `#FFFFFF` |
| Barre d'adresse | `#FBFAF4` |

Texte sur fond 14:1, texte secondaire 5,3:1, accent 5,2:1.

**Yoru (sombre)** : nuit bleutée et lanterne ambrée.

| Couleur | Valeur |
|---|---|
| Accent | `#E0A43A` |
| Fond des pages | `#10131A` |
| Barre latérale et titre | `#0C0F14` |
| Panneaux | `#171B24` |
| Texte | `#E8ECF2` |
| Texte secondaire | `#8B93A3` |
| Bordures | `#252B37` |
| Onglet actif | `#1E2430` |
| Barre d'adresse | `#171B24` |

Texte sur fond 15,7:1, texte secondaire 6:1, accent 8,4:1.

Ces deux palettes forment une paire possible pour le mode **Selon l'heure** : Matcha le jour, Yoru la nuit.
