# Tableau de bord Power BI

Le rapport Power BI du projet est versionné au format **PBIP** (projet Power BI). Contrairement au `.pbix`, qui est un binaire, un PBIP est un dossier de fichiers texte : le modèle sémantique est décrit en TMDL et le rapport en PBIR (JSON). Les changements se lisent donc dans un diff Git comme n'importe quel code, et aucune donnée ni aucun identifiant n'est enregistré dans le dépôt.

Le rapport est branché **sur SQL Server**, sur les mêmes trois bases que le backend FastAPI (`TemperatureDB`, `PrecipitationDB`, `PollutionDB`) : les chiffres affichés sont identiques à ceux du site.

![Page Températures du rapport Power BI](../docs/screenshots/powerbi_temperatures.jpg)

## Contenu du dossier

```
PowerBI/
├── ClimateCanada.pbip                 Fichier à ouvrir dans Power BI Desktop
├── ClimateCanada.SemanticModel/       Modèle : tables, relations et mesures (TMDL)
├── ClimateCanada.Report/              Rapport : pages et visuels (PBIR) + thème
└── dax/measures.dax                   Copie lisible des mesures, générée depuis le modèle
```

## Ouvrir le rapport

1. **Créer les bases** si ce n'est pas déjà fait (voir le README principal) :

   ```powershell
   .\Database\setup.ps1 -Server ".\SQLEXPRESS"
   ```

   Le script crée aussi les vues utilisées par Power BI (`Database/Views/create_views.sql`).

2. **Ouvrir** `PowerBI/ClimateCanada.pbip` dans Power BI Desktop. Les visuels sont vides au départ, car les données ne sont pas versionnées.

3. Cliquer sur **Actualiser maintenant**. Au premier chargement, Power BI demande :
   - les informations d'identification : choisir **Windows → Utiliser mes informations d'identification actuelles** ;
   - une connexion non chiffrée : répondre **OK**. L'instance locale utilise un certificat auto-signé ; cela ne concerne que `localhost`.

Le serveur est un paramètre du modèle, `Serveur`, qui vaut `localhost\SQLEXPRESS` par défaut. Pour une autre instance : **Transformer les données → Modifier les paramètres**.

Lors d'un enregistrement, Power BI écrit un cache des données (`.pbi/cache.abf`) et des réglages locaux ; ces fichiers sont exclus par `PowerBI/.gitignore`.

## Modèle de données

Schéma en étoile autour de deux dimensions partagées par les trois thèmes :

- **Region** : les 13 provinces et territoires, plus une ligne `CA` pour le Canada (colonne `Niveau` = « Canada » ou « Province »). Elle est construite à partir de `vw_TemperatureAnomalie`, car les tables `Province` des bases n'ont pas de ligne Canada.
- **Annee** : 2000 à 2025, importée de `TemperatureDB`.

Faits, reliés à `Region` par `CodeProvince` et à `Annee` par l'année :

| Table | Base | Contenu |
|---|---|---|
| `vw_Temperature` | TemperatureDB | Moyenne brute par province et par année |
| `vw_TemperatureAnomalie` | TemperatureDB | Anomalies (stations de longue durée, toutes stations) |
| `vw_TemperatureTendance` | TemperatureDB | Pente 2000-2025 et intervalle de confiance à 95 % |
| `vw_Precipitation` | PrecipitationDB | Cumul brut par province et par année |
| `vw_PrecipitationAnomalie` | PrecipitationDB | Anomalies en % de la normale |
| `vw_PrecipitationTendance` | PrecipitationDB | Pente en % par décennie et intervalle de confiance |
| `vw_Pollution` | PollutionDB | Émissions de GES (Mt éq. CO2), inventaire ECCC |

Les mesures lisent la région choisie dans le segment ; **sans sélection, elles retournent le Canada**. Les mesures de température et de précipitations n'utilisent que les **anomalies des stations de longue durée** : la moyenne brute décrit les stations actives une année donnée et n'est pas comparable d'une année à l'autre (voir `Data/README.md`). Les mesures brutes restent disponibles dans le dossier d'affichage « Non comparable entre années ».

## Pages du rapport

| Page | Indicateurs | Graphiques |
|---|---|---|
| **Températures** | Tendance par décennie, intervalle de confiance, conclusion, anomalie 2025 | Anomalie annuelle ; tendance par région |
| **Précipitations** | Mêmes indicateurs, en % de la normale | Anomalie annuelle ; tendance par région |
| **Émissions de GES** | Dernière année publiée, émissions, variation depuis 2005, émissions 2005 | Émissions annuelles ; émissions par province |

Le segment **Région** de chaque page filtre les indicateurs et la courbe ; le graphique en barres garde toujours toutes les régions pour la comparaison.

![Page Précipitations](../docs/screenshots/powerbi_precipitations.jpg)

![Page Émissions de GES](../docs/screenshots/powerbi_pollution.jpg)

## Modifier le rapport

Travailler directement dans Power BI Desktop, puis **Fichier → Enregistrer** : Desktop réécrit les fichiers TMDL et PBIR, et le diff Git montre exactement ce qui a changé. Après une modification des mesures, régénérer `dax/measures.dax` pour garder la copie de référence à jour.

## Pourquoi Power BI en plus du site React

Le site couvre la présentation (démo, navigation guidée). Power BI sert à l'exploration libre : filtrer par région sans coder de nouvelle page, croiser les thèmes, exporter vers Excel. Les deux lisent les mêmes bases, donc les chiffres ne peuvent pas diverger.
