# PS5 Watch Pro - Railway

Projet pret pour un deploiement Railway.

## Configuration Railway

- Le serveur ecoute automatiquement `PORT` et `0.0.0.0`.
- Healthcheck : `/health`.
- Pour conserver le seuil et l'historique, attachez un Volume Railway au service.
- Le code utilise automatiquement `RAILWAY_VOLUME_MOUNT_PATH` quand Railway fournit cette variable.
- Recommandation de montage du volume : `/app/data`.

Au premier demarrage sur un volume vide, `data.default.json` est copie comme configuration initiale.

## Deploiement depuis GitHub

Placez ce dossier dans un depot GitHub puis creez un nouveau projet Railway depuis ce depot. Railway detectera `package.json` et utilisera `railway.toml`.

## PWA iPhone

Une fois le domaine HTTPS Railway disponible, ouvrez-le sur l'iPhone puis ajoutez l'application a l'ecran d'accueil.

## Important

Le service worker et le manifeste rendent l'interface installable. Les vraies notifications push distantes necessitent encore un abonnement Push cote client et un emetteur Web Push/VAPID cote serveur.
