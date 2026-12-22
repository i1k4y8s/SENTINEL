# SENTINEL Mobile 0.1

Prototype PWA conçu pour être piloté depuis un iPhone, sans abonnement Apple Developer et sans Cloudflare.

## Fonctionnalités
- Interface mobile.
- Évaluation locale des demandes avec refus par défaut.
- Une seule lecture de démonstration autorisée : `sandbox/document-demo.txt`.
- Journal local et export JSON.
- Cache hors ligne après le premier chargement HTTPS.

## Limites
Ce prototype n'intercepte pas les autres applications iOS et n'exécute aucune opération réelle sur les fichiers ou le réseau. Le journal local peut être modifié ou effacé. Ce n'est pas encore une autorité cryptographique indépendante.

## Installation
Après activation de GitHub Pages, ouvrir le site dans Safari, bouton Partager, puis Ajouter à l'écran d'accueil.

## Fichiers
- `index.html` : interface.
- `app.js` : moteur de démonstration.
- `manifest.webmanifest` : configuration PWA.
- `sw.js` : cache hors ligne.
- `icons/sentinel.svg` : icône vectorielle.
