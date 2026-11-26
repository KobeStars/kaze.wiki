*[English version](Kaze-Studio)*

Kaze Studio est un éditeur de code intégré au navigateur. Il s'ouvre avec <kbd>Ctrl</kbd> + <kbd>Maj</kbd> + <kbd>E</kbd>, l'icône `</>` de la barre latérale ou Souffle.

<img src="https://kobestars.github.io/kaze/images/kaze-studio.jpg" alt="Kaze Studio : arborescence, éditeur et aperçu avec la console" width="760">

## Projets

- **Nouveau projet** : crée un dossier dans `Documents\Kaze Studio` avec un `index.html`, un `style.css` et un `script.js`.
- **Ouvrir un dossier ou un fichier** de votre PC ; les projets récents sont listés sur l'écran d'accueil.
- **Ouvrir dans Kaze Studio** : clic droit sur une page web (ou bouton Studio) pour la copier dans un projet local et l'expérimenter. Les scripts sont retirés ; images et liens pointent vers le site d'origine.
- **Exporter** le projet en `.zip`.

L'arborescence permet de créer, renommer (double-clic), déplacer (glisser-déposer) et mettre à la Corbeille.

## L'éditeur

Kaze Studio utilise **Monaco**, l'éditeur de VS Code : coloration, autocomplétion, Emmet, multi-curseurs, et toutes les commandes de VS Code avec <kbd>F1</kbd>.

- <kbd>Ctrl</kbd> + <kbd>S</kbd> enregistre, <kbd>Ctrl</kbd> + <kbd>W</kbd> ferme le fichier.
- **Formater** le fichier avec Prettier, ou activer *Formater à la sauvegarde*.
- **Snippets** : des blocs prêts à l'emploi (barre de navigation, grille de cartes, formulaire de contact, centrage flexbox, thème sombre…). Sélectionnez du code pour en faire votre propre snippet ; ils apparaissent aussi dans l'autocomplétion avec le préfixe 風.

## Aperçu en direct

- L'aperçu se met à jour **pendant la frappe** (délai réglable) ou **à la sauvegarde**. Le CSS se recharge à chaud, sans recharger la page.
- Il est servi par un mini serveur local (127.0.0.1, protégé par un jeton) : chemins relatifs, `fetch` et modules ES marchent comme sur un vrai site.
- Tailles bureau, tablette, mobile ou perso, avec rotation.
- Aperçu à droite, en bas ou dans une fenêtre séparée.
- La **console** affiche les messages et erreurs de la page.

## Réglages

**Paramètres → Kaze Studio** : mode et délai de l'aperçu, disposition, thème de l'éditeur (comme Kaze, Encre, Washi, VS Code sombre ou clair, contraste élevé), minimap, retour à la ligne, formatage à la sauvegarde. La police de l'éditeur se règle dans **Paramètres → Polices**.
