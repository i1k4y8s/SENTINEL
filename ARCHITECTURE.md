# SENTINEL — étude d'architecture iPhone et prototype 0.2

Date de l'étude : 22 décembre 2026

## Décision

Architecture cible progressive : **iPhone comme terminal de décision + mécanismes natifs iOS + autorité indépendante hors du terminal + ancrage matériel optionnel**.

Le prototype 0.2 livré est volontairement plus modeste : PWA GitHub Pages qui déclenche un raccourci iOS via x-callback-url. Le raccourci peut créer une note Apple Notes réelle. Ce test valide un canal d'exécution et de retour, pas une autorité de sécurité complète.

## Comparaison des trois architectures

| Architecture | Capacités concrètes | Limites | Coût initial |
|---|---|---|---|
| iPhone seul | PWA HTTPS, Web Crypto, IndexedDB, raccourcis, liens universels | Pas d'interception globale d'apps, pas de contrôle des permissions système, stockage navigateur modifiable/effaçable | 0 CHF |
| iPhone + service externe | Vérification de signatures, nonces à usage unique, révocation, journaux append-only, politiques centralisées | Dépendance réseau et opérateur ; GitHub Pages n'est pas un serveur ; il faut un vrai endpoint backend | 0 CHF possible en quota gratuit, disponibilité non garantie |
| iPhone + matériel | Clé privée protégée dans un secure element, bouton physique, compteur monotone, contrôle indépendant | Achat, intégration électronique, firmware et application/pont natif requis | À chiffrer après choix du matériel |

## Capacités iOS réelles

### 1. Raccourcis iOS : voie de prototype immédiate

Apple permet de lancer un raccourci enregistré avec l'URL shortcuts://run-shortcut?name=...&input=text&text=.... Le schéma x-callback permet au raccourci de renvoyer un paramètre result à l'URL de rappel après exécution.

Dans la PWA, l'onglet « Passerelle iOS » transmet une requête JSON au raccourci nommé SENTINEL EXECUTE. Le raccourci doit être construit manuellement et limité à la création d'une note.

**Ce que cela démontre :** une demande issue de SENTINEL peut déclencher une opération iOS réelle et revenir dans la PWA.

**Ce que cela ne démontre pas :** preuve indépendante de la création de la note, intégrité du raccourci, résistance à la falsification, autorité cryptographique, interception des autres applications.

### 2. Secure Enclave : meilleure racine de confiance sur iPhone

Une application native peut générer une clé P-256 dans la Secure Enclave et demander des signatures sans extraire la clé privée. C'est une excellente racine d'identité matérielle pour SENTINEL. CryptoKit documente les signatures P-256 et les clés Secure Enclave.

Limite décisive : la PWA Safari ne peut pas appeler directement l'API Secure Enclave. Il faut une application native signée et les API Apple correspondantes. Cela n'oblige pas à payer immédiatement un abonnement développeur pour concevoir le code, mais la distribution et l'installation native restent contraintes par les règles Apple.

### 3. Filtrage réseau iOS : capacité puissante mais non immédiate

NetworkExtension permet des VPN, DNS proxy et filtres de contenu. Un filtre de contenu est composé d'un fournisseur de données et d'un fournisseur de contrôle, avec des restrictions de sandbox. Apple précise que les filtres de contenu en version distribuée ne peuvent être configurés que sur des appareils supervisés. Ce n'est donc pas la première étape réaliste pour un iPhone personnel sans application native.

### 4. NFC et matériel externe

Core NFC permet à une application compatible de lire des tags et des protocoles NFC. La lecture d'un tag en arrière-plan sur les iPhone compatibles affiche une notification que l'utilisateur doit toucher ; ce n'est pas une autorisation silencieuse ni une preuve qu'un tag NFC ordinaire est inviolable.

Pour une autorité physique, un tag NFC passif seul est insuffisant : il peut être copié selon sa technologie. Une meilleure architecture utilise un secure element ou un token cryptographique qui signe un défi frais, avec compteur monotone et clé non exportable.

Un composant tel que Microchip ATECC608B documente ECDSA P-256, stockage de clés, RNG matériel et compteur monotone. Attention : Microchip indique que l'ATECC608B est « Not Recommended for new designs ». Il faut choisir une référence actuelle et vérifier son support logiciel avant achat.

## Architecture cible

1. **Policy compiler** : transforme une règle humaine en permission très étroite.
2. **Request broker** : reçoit une action, une ressource, un contexte, un identifiant unique et une expiration.
3. **Independent authority** : valide la politique et exige les signatures à seuil lorsque le niveau de risque le demande.
4. **One-time capability** : émet un jeton signé lié à une seule action, ressource, audience, nonce et date d'expiration.
5. **Enforcement point** : vérifie le jeton au plus près de l'opération réelle. Une IA ne doit pas pouvoir contourner ce point.
6. **Audit witness** : journal append-only, preuves chaînées, ancrages externes périodiques.
7. **Physical authority (optionnelle)** : signature matérielle indépendante ou approbation physique à seuil.
8. **Fail-closed** : si validation, signature, horloge, révocation ou preuve manque, l'action protégée est bloquée.

## Menaces à traiter

- Rejeu d'une ancienne autorisation.
- Modification du contenu après approbation.
- Substitution de ressource ou d'identité.
- Compromission du navigateur ou du raccourci.
- Vol ou restauration d'une sauvegarde locale.
- Indisponibilité de l'autorité distante.
- Collusion de plusieurs agents.
- Compromission d'un administrateur.
- Mise à jour logicielle malveillante.
- Dérive de l'horloge et course entre validation et exécution.

## Prochaines étapes

### Étape A — valider le pont iOS (maintenant)
- Configurer manuellement SENTINEL EXECUTE.
- Créer une note via l'onglet Passerelle iOS.
- Vérifier le retour SENTINEL_OK dans la PWA.
- Tester annulation, raccourci absent et réponse inattendue.

### Étape B — moteur de permissions cryptographiques (PWA)
- Générer une paire ECDSA P-256 Web Crypto.
- Stocker la clé privée localement dans IndexedDB avec les limites explicites du navigateur.
- Signer des demandes canoniques incluant action, ressource, nonce et expiration.
- Vérifier les signatures côté service indépendant ; ne jamais mettre une clé secrète d'autorité dans le code public.

Cette étape ne doit pas être confondue avec Secure Enclave : une clé Web Crypto de navigateur n'est pas une clé matérielle Apple garantie.

### Étape C — autorité indépendante
- Déployer un endpoint minimal sur un hébergement serveur adapté.
- Valider les signatures, l'expiration, la révocation et l'anti-rejeu.
- Utiliser des permissions à usage unique.
- Journal append-only répliqué vers un second domaine administratif.

GitHub Pages ne prend pas en charge le code serveur PHP, Ruby ou Python et doit rester le front-end statique.

### Étape D — application native
- Construire un client iOS avec Secure Enclave, Keychain, App Intents et éventuellement Core NFC.
- Étudier NetworkExtension uniquement pour un besoin explicite de filtrage réseau.
- Définir les contraintes de signature et de distribution avant de s'engager.

### Étape E — autorité matérielle
- Évaluer un secure element actuel, un microcontrôleur avec secure boot et un bouton physique.
- Exiger un défi aléatoire frais, une signature vérifiable et un compteur monotone.
- Ne pas considérer un QR code statique, un tag NFC simple ou un bouton logiciel comme une autorité matérielle.

## Critères d'acceptation du prototype 0.2

- La PWA s'ouvre depuis GitHub Pages sur Safari.
- Le raccourci iOS reçoit une demande structurée.
- Une note réelle est créée uniquement par le raccourci configuré.
- Le résultat du raccourci revient à la PWA via x-callback.
- Le journal affiche la demande et le résultat déclaré.
- La documentation indique clairement que le marqueur de retour n'est pas une preuve indépendante.

## Références primaires

- Apple Shortcuts URL scheme : https://support.apple.com/en-euro/guide/shortcuts/apd624386f42/10.0/ios/27
- Apple Shortcuts x-callback : https://support.apple.com/en-ie/guide/shortcuts/apdcd7f20a6f/ios
- Apple Secure Enclave : https://developer.apple.com/documentation/security/protecting-keys-with-the-secure-enclave
- Apple Network Extensions : https://developer.apple.com/documentation/networkextension
- Apple Content Filter : https://developer.apple.com/documentation/networkextension/content-filter-providers
- Apple Core NFC : https://developer.apple.com/documentation/corenfc
- Microchip ATECC608B : https://www.microchip.com/en-us/product/ATECC608B
- GitHub Pages : https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages
