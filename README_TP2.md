1. Architecture de serving : Pydantic vérifie les contraintes des données d'entrée. Pour une prédiction correcte, ces données d'entrée doivent etre validées par 
   pydantic s'ils respectent le contrat l'interface sinon il bloque la requete avec une erreur 422.  
   On sépare l’export de l’artefact (models/production_model) du registre d’expérimentation (mlruns/) lors de la construction de l’image Docker parce que ce registre 
   stocke le chemin absolu de l'artefact sur la machine sur laquelle il a été entrainé dont le conteneur Docker n'a pas accès. C'est pour cela, on exporte l'artefact 
   validé dans le répertoire autonome (models/production_model/) qui contient tous les fichiers nécessaires au chargement de l'artefact. Docker embarque directement 
   l'artéfact validé avec son application sans dépendre du registre d’expérimentation (mlruns/).
2. Analyse du Data Drift : 
