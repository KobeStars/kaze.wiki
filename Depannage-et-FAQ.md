*[English version](Troubleshooting-and-FAQ)*

## Dépannage

**Windows affiche « Windows a protégé votre ordinateur » à l'installation.**
L'installateur n'est pas encore signé. Cliquez sur **Informations complémentaires**, puis **Exécuter quand même**. Voir [Installer Kaze](Installer-Kaze).

**Netflix ou Spotify ne se lance pas.**
À la première utilisation, Kaze télécharge le module Widevine de Google : attendez quelques secondes et rechargez la page. Vérifiez que vous avez la dernière version (*Paramètres → À propos*).

**Un site ne marche pas bien.**
Désactivez le Bouclier de vent pour ce site (clic sur l'icône du bouclier), puis rechargez. Si Brume est active, essayez sans : certains sites bloquent le réseau Tor.

**Brume est lente, ou Google me demande si je suis un robot.**
C'est le fonctionnement de Tor : vos échanges passent par trois relais dans le monde, et les sites voient une adresse partagée par beaucoup de monde. Utilisez **Nouvelle adresse** dans la fenêtre de Brume, ou désactivez Brume pour ce site.

**Une extension Chrome ne marche pas.**
Kaze prend en charge les extensions qui agissent dans les pages (thème sombre, traduction, outils de développement…). Certaines API avancées de Chrome ne sont pas encore disponibles. Vous pouvez [ouvrir une issue](https://github.com/KobeStars/kaze/issues) avec le nom de l'extension.

**Une mise à jour ne s'installe pas.**
Les mises à jour s'installent au redémarrage de Kaze. *Paramètres → À propos* indique où en est la mise à jour, ou l'erreur si la vérification a échoué.

**Où sont mes données ?**
Dans `%APPDATA%\Kaze` (bouton **Ouvrir le dossier des données** dans *Paramètres → À propos*).

## Questions fréquentes

**Kaze est-il gratuit ?** Oui, entièrement, et sans publicité.

**Est-il open source ?** Oui, sous [licence MIT](https://github.com/KobeStars/kaze/blob/main/LICENSE). Seuls le nom « Kaze » et le logo sont réservés : une version modifiée doit prendre un autre nom et un autre logo.

**Sur quoi est-il construit ?** Electron (version castLabs, pour Widevine) : c'est Chromium qui affiche les pages, les sites marchent comme dans Chrome. L'interface est écrite en TypeScript et React.

**Existe-t-il en anglais ?** Oui : Kaze suit la langue de Windows (français ou anglais) ; elle se change dans *Paramètres → Général → Langue*.

**Y a-t-il une version macOS ou Linux ?** Pas pour l'instant : Kaze est fait pour Windows 10 et 11.

**Peut-on importer ses favoris de Chrome ou Firefox ?** Pas encore.

**Comment signaler un problème ou proposer une idée ?** Ouvrez une [issue](https://github.com/KobeStars/kaze/issues) en décrivant ce qui se passe et votre version de Kaze (*Paramètres → À propos*).
