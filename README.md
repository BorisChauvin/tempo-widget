# Tempo Widget

Widget Android qui affiche la couleur Tempo (EDF) **d'aujourd'hui** et **de demain**, avec le nombre de jours rouges restants dans la saison.

- Mise à jour automatique : au changement de jour, vers 6 h, après l'annonce de la couleur du lendemain (11 h – 13 h), puis toutes les heures.
- Touchez le widget pour le rafraîchir.
- Sans connexion, il garde la dernière couleur connue (et décale « demain » en « aujourd'hui » après minuit).
- Données : RTE via [jourtempo.fr](https://jourtempo.fr/api/), avec [api-couleur-tempo.fr](https://www.api-couleur-tempo.fr/) en secours. Aucune clé ni compte nécessaire.
- Android 8.0 minimum.

## Obtenir l'APK

### Option 1 — GitHub (rien à installer)

1. Créez un dépôt sur github.com (privé ou public) et envoyez-y tout le contenu de ce dossier
   (bouton « uploading an existing file », en gardant le dossier `.github`).
2. La compilation démarre toute seule (onglet **Actions**, environ 3 à 5 minutes).
3. L'APK apparaît dans l'onglet **Releases** sous le nom `TempoWidget.apk`.
   Depuis le téléphone : `https://github.com/<votre-compte>/<dépôt>/releases/download/latest/TempoWidget.apk`

> Le dossier `.github` est masqué sur certains ordinateurs : vérifiez qu'il a bien été envoyé,
> sinon créez à la main le fichier `.github/workflows/build.yml` sur GitHub et collez-y son contenu.

### Option 2 — Android Studio

Ouvrez le dossier dans Android Studio, puis **Build › Build App Bundle(s) / APK(s) › Build APK(s)**.
L'APK se trouve dans `app/build/outputs/apk/debug/`.

## Installer sur le téléphone

1. Ouvrez le fichier `TempoWidget.apk` téléchargé.
2. Android demande d'autoriser l'installation depuis cette source (navigateur ou gestionnaire de fichiers) : acceptez.
3. Play Protect peut avertir que l'application est inconnue : choisissez « Installer quand même ».
4. Appui long sur l'écran d'accueil › **Widgets** › **Tempo Widget**, faites-le glisser.

## Bon à savoir

Un « jour Tempo » va de 6 h à 6 h le lendemain. Entre minuit et 6 h, c'est donc encore la couleur
de la veille qui s'applique à votre facture, même si le widget affiche déjà la nouvelle date.
