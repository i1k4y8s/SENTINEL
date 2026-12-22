# SENTINEL Mobile 0.3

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

## Passerelle iOS expérimentale (0.2)

L'onglet **Passerelle iOS** transmet une demande JSON au raccourci iOS nommé `SENTINEL EXECUTE` via `shortcuts://x-callback-url/run-shortcut`. Le raccourci configuré par l'utilisateur peut créer une note Apple Notes, puis renvoyer `SENTINEL_OK` à la PWA.

Configuration et limites :
- Créer manuellement le raccourci et le nommer exactement `SENTINEL EXECUTE`.
- Le raccourci doit lire les clés `title` et `body`, créer une note, puis renvoyer le texte `SENTINEL_OK`.
- Le marqueur prouve uniquement que le raccourci a renvoyé ce texte ; il ne prouve pas indépendamment que la note existe ni que le raccourci n'a pas été modifié.
- N'ajouter au raccourci que l'action de création de note. iOS peut afficher des demandes de permission.
- Cette passerelle ne permet pas de contrôler les autres apps ou le système iOS.

GitHub Pages héberge uniquement les fichiers statiques de la PWA : aucune clé secrète ni autorité serveur ne doit y être placée.


## Bridge 0.3
The iOS Shortcuts bridge sends two plain-text lines (title then body) instead of JSON. Configure the shortcut with Split Text by new lines, retrieve list item 1 and item 2, create the note, then return SENTINEL_OK.
