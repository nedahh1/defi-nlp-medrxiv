# Données

Les fichiers de données ne sont **pas inclus** dans ce dépôt. Ce sont des abstracts de preprints
medRxiv fournis dans le cadre du défi.

| Projet | Fichiers attendus |
|---|---|
| Projet 1 : discipline | `ClassificationsMedicales_AbstractsTrainingSet.csv.gz`, `ClassificationsMedicales_AbstractsTestSet.csv.gz` |
| Projet 2 : humain ou IA | `ClassificationsHumanAI_AbstractsTrainSet.csv.gz`, `ClassificationsHumanAI_AbstractsTestSet.csv.gz` |

Les fichiers sont séparés par des points-virgules. Place chaque paire de fichiers dans le dossier
du projet correspondant, à côté des notebooks.

Pour le projet 2, le script 2 lit aussi `probas_hors_pli_script1.csv`, produit par le script 1 du
même dossier, pour comparer les deux scripts. Il fonctionne aussi sans ce fichier.
