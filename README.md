## PS5 Watch Pro V3.6

Surveillance automatique de la PS5 Pro reconditionnee certifiee PlayStation Direct.

### Railway
Ajoutez la variable `NTFY_TOPIC` avec un nom de topic prive et difficile a deviner.
Optionnel: `MONITOR_INTERVAL_MS` (120000 par defaut, minimum 60000).

Le service surveille la fiche en arriere-plan. Une notification ntfy urgente est envoyee uniquement lors du passage de indisponible a disponible. Le clic ouvre directement la fiche PlayStation.

Endpoints de verification :
- `/health`
- `/api/monitor`
- POST `/api/monitor/test` pour tester la notification.
