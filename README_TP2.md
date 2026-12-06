1. Architecture de serving : Pydantic vérifie les contraintes des données d'entrée. Pour une prédiction correcte, ces données d'entrée doivent etre validées par 
   pydantic s'ils respectent le contrat l'interface sinon il bloque la requete avec une erreur 422.  
   On sépare l’export de l’artefact (models/production_model) du registre d’expérimentation (mlruns/) lors de la construction de l’image Docker parce que ce registre 
   stocke le chemin absolu de l'artefact sur la machine sur laquelle il a été entrainé dont le conteneur Docker n'a pas accès. C'est pour cela, on exporte l'artefact 
   validé dans le répertoire autonome (models/production_model/) qui contient tous les fichiers nécessaires au chargement de l'artefact. Docker embarque directement 
   l'artéfact validé avec son application sans dépendre du registre d’expérimentation (mlruns/).
2. Analyse du Data Drift : D’après le rapport drift_report.html, les variables qui ont subi une dérive significative sont facture_mensuelle et type_contrat.
   Pour les variables numériques, Evidently AI a utilisé le test statistique distance de Wasserstein normalisée et pour les variables catégorielles elle a utilisé 
   le test statistique distance de Jensen-Shannon.
3. Boucle de rétroaction (CT – Continuous Training) : Si dataset_drift == True de src/monitor.py, un réentrainement de modèle sera réalisé avec src/train.py qui sera 
   enregistré dans le registre MLflow s'il est validé et une image Docker sera construite.
4. Preuves de validation : ![Capture de data drift](data_drift.png) ![Capture d'actions](actions.png) 
