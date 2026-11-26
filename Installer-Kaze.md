*[English version](Installation)*

## Configuration requise

Windows 10 ou 11, 64 bits.

## Installer

1. Téléchargez **`Kaze-Setup-x.y.z.exe`** depuis la [dernière version](https://github.com/KobeStars/kaze/releases/latest).
2. Lancez-le. L'installateur parle français ou anglais selon la langue de Windows.
3. Lisez la page licence et confidentialité, choisissez le dossier d'installation, puis terminez.

Kaze s'installe pour votre compte Windows seulement (pas besoin des droits d'administrateur) et crée un raccourci sur le bureau et dans le menu Démarrer.

### « Windows a protégé votre ordinateur »

L'installateur n'est pas encore signé : Windows SmartScreen ne le connaît pas et affiche un écran bleu. Cliquez sur **Informations complémentaires**, puis sur **Exécuter quand même**. Une seule fois.

Le code source est public : vous pouvez vérifier ce que contient l'installateur, ou [le compiler vous-même](Compiler-Kaze).

## Premier lancement

Une page de bienvenue demande quatre choses : votre prénom (facultatif, pour vous saluer sur l'accueil), un thème, la place des onglets et votre moteur de recherche. Tout se change ensuite dans les **Paramètres**, et la page reste disponible dans Souffle (<kbd>Ctrl</kbd> + <kbd>K</kbd>, puis « Bienvenue »).

La première fois que vous ouvrez une vidéo protégée (Netflix, Spotify…), Kaze télécharge en arrière-plan le module Widevine de Google. Cela peut prendre quelques secondes.

## Mises à jour

Kaze cherche une nouvelle version quelques secondes après le démarrage, puis toutes les 4 heures. Il la télécharge en arrière-plan et l'installe au prochain redémarrage ; vos onglets sont rouverts.

La version installée, la vérification immédiate et l'arrêt des mises à jour automatiques sont dans **Paramètres → À propos**.

## Navigateur par défaut et « Ouvrir avec »

L'installateur ajoute Kaze au menu **Ouvrir avec** des fichiers `.html` et `.htm`. Kaze ne s'enregistre pas encore comme navigateur par défaut de Windows.

## Désinstaller

**Paramètres Windows → Applications → Applications installées → Kaze → Désinstaller**. Vos données (favoris, historique, réglages) restent dans `%APPDATA%\Kaze` : supprimez aussi ce dossier pour tout effacer.
