## PS5 Watch Pro V3.0

### Correction réelle des connecteurs Boulanger et Cdiscount
Les deux sites bloquent les requêtes provenant des serveurs cloud. La V3.0 essaie d’abord l’accès direct, puis utilise ScraperAPI pour obtenir la page rendue.

### Variable Railway obligatoire
Ajoutez `SCRAPERAPI_API_KEY` dans Railway > Variables. Sans cette variable, Boulanger et Cdiscount afficheront clairement « Clé absente » au lieu d’un faux prix.

### Contrôles
- Boulanger Standard : ignore le prix reconditionné et ne conserve que « offre neuve ».
- Cdiscount : exclut crédit, mensualités, garanties et prix de comparaison.
- Migration automatique vers la configuration 3.0 sans perdre les seuils et l’historique.
