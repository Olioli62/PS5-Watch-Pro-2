# PS5 Watch Pro

Application locale de surveillance de prix pour une PS5 Standard neuve.

## Démarrage

1. Installez Node.js 18 ou plus récent.
2. Décompressez l’archive.
3. Ouvrez un terminal dans le dossier.
4. Lancez `npm start`.
5. Ouvrez `http://localhost:3175`.

Aucune dépendance npm externe n’est nécessaire.

## Fonctions

- seuil personnalisable avec boutons rapides ;
- ajout et suppression de sources HTTPS ;
- scan côté serveur ;
- historique des 30 derniers scans dans `data/config.json` ;
- notification navigateur lorsqu’une offre disponible passe sous le seuil.

## Important

La détection repose sur le contenu HTML public des pages. Une boutique peut modifier sa page, bloquer les requêtes automatisées ou mélanger offres neuves, reconditionnées et vendeurs tiers. Vérifiez toujours l’offre sur le site marchand. Pour un fonctionnement permanent, déployez l’application sur un serveur autorisé et privilégiez les API ou flux officiels des marchands.
