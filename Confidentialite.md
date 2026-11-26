*[English version](Privacy)*

## Ce qui reste sur votre PC

Kaze n'a **ni compte, ni publicité, ni télémétrie, ni statistiques d'utilisation**. Vos favoris, votre historique, vos cookies, vos paramètres et vos onglets sont rangés dans `%APPDATA%\Kaze` et ne sont jamais envoyés à Kordix Studio.

## Ce à quoi Kaze se connecte tout seul

| Service | Pourquoi | Quand |
|---|---|---|
| GitHub | Vérifier et télécharger les mises à jour de Kaze | Quelques secondes après le démarrage, puis toutes les 4 heures (à couper dans *Paramètres → À propos*) |
| Ghostery | Télécharger les listes de filtres du Bouclier de vent | Au plus une fois par semaine |
| Google | Télécharger le module Widevine (Netflix, Spotify…) | À la première utilisation, puis pour le tenir à jour |

## Ce qui ne se fait que si vous le demandez

Visiter des sites et chercher, Brume (Tor, plus `check.torproject.org` et Onionoo pour afficher le pays de sortie), le widget météo (Open-Meteo), l'image du jour de Bing, Google Fonts, les extensions du Chrome Web Store.

## Comment Kaze vous protège

- **Pages isolées** : chaque site tourne dans le bac à sable de Chromium, sans accès à Windows ni à vos fichiers.
- **Permissions demandées** : caméra, micro, position, notifications, presse-papiers, capture d'écran… Kaze vous demande pour chaque site et retient votre choix si vous le voulez.
- **Brume** pose le proxy Tor *avant* le démarrage de Tor : si Tor n'est pas prêt ou décroche, rien ne sort avec votre vraie adresse.
- **Effacez vos données** dans *Paramètres → Confidentialité* : historique (dernière heure, 24 h ou tout) et données de navigation (cookies, cache, stockage des sites, autorisations).

## Ce que l'installateur change

Il installe Kaze pour votre compte Windows, crée les raccourcis et ajoute Kaze au menu **Ouvrir avec** des fichiers `.html` et `.htm`. Il ne change pas votre navigateur par défaut.

La politique complète, avec la politique de signature du code, est sur le [site](https://kobestars.github.io/kaze/politique.html).
