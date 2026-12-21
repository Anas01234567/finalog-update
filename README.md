# Finalog — mise à jour de l'application

Ce dépôt ne contient que l'écran et le code de l'application FINALOG.
Aucune donnée de production, aucun chiffre, aucun lien de classeur.

- `shell.html` — l'application sans données. Les chiffres déjà présents sur
  l'appareil sont réinjectés au moment de l'affichage.
- `manifest.json` — la dernière version publiée : numéro de version, adresse
  du fichier, empreinte SHA-256 et signature.

L'application installée lit `manifest.json` à une adresse fixe, vérifie la
signature avec la clé qu'elle porte, vérifie l'empreinte du fichier
téléchargé, puis applique la nouvelle version à l'ouverture suivante. Un
fichier qui ne correspond pas est refusé ; la version précédente reste
disponible depuis les Réglages.
