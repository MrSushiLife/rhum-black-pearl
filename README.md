# Le Rhum du Black Pearl

Appli de la chasse au trésor pirate (2 équipages, Rouge et Bleu, chacun avec son Perroquet).

- **Jouer** : l'équipage scanne le QR de son premier parchemin (celui du chien) : l'appli le range dans sa couleur. Ensuite, chaque QR scanné ouvre l'énigme suivante.
- **Perroquets** : chacun scanne son QR secret avec son propre téléphone. Il voit l'énigme en cours et la réponse. Il ne donne pas d'indice : il répond par oui ou par non, 5 fois dans toute la partie.
- **Maître du jeu** : depuis l'accueil, « Maître du jeu », puis le code. Les Perroquets ont les mêmes commandes dans leur onglet « Trône ». « Nouvelle partie » remet tout à zéro.
- **Mode test** : depuis l'accueil, « Mode test » pour parcourir toutes les énigmes sans rien enregistrer.
- **Réglages** : en haut du script dans `index.html` (`CONFIG`) : codes secrets, message sonore, coordonnées GPS.
- **Message sonore (lieu 4)** : `audio/lieu4.mp3`, diffusé avec l'accord de son auteur.

## Relier les téléphones (obligatoire pour jouer à plusieurs)

Sans cette étape, chaque téléphone joue dans son coin.

1. Sur [console.firebase.google.com](https://console.firebase.google.com), créer un projet (Google Analytics inutile).
2. Menu de gauche : « Firestore » (rubrique « Databases & Storage », ou « Build » selon la version) → « Créer une base de données » → édition Standard → emplacement en Europe → « Démarrer en mode test ».
3. Roue dentée → « Paramètres du projet » → « Vos applications » → icône Web `</>` → enregistrer l'appli, puis copier le bloc `firebaseConfig`.
4. Le coller dans `config.js` à la place de `null` : `window.BP_FIREBASE = { apiKey: "…", authDomain: "…", projectId: "…", … };`

Le mode test de Firestore laisse lire et écrire pendant 30 jours : la partie doit avoir lieu avant.
