# Projet 1 : prédire la discipline d'un preprint

Les auteurs choisissent eux-mêmes la discipline de leur preprint au moment du dépôt sur medRxiv.
L'objectif est de la prédire à partir de l'abstract seul (`category_grp`, **16 disciplines**), pour
suggérer une catégorie aux auteurs ou vérifier les choix faits.

![Exploration](figures/exploration.png)

## Script 1 : machine learning classique

[`script1_ml_classique.ipynb`](script1_ml_classique.ipynb)

- **Nettoyage** : balises de scraping retirées, doublons supprimés. Avec les doublons, le F1 macro serait
  gonflé de 0,567 à 0,680. Prétraitement spaCy : tokenisation, minuscules, mots vides, lemmatisation.
- **Validation croisée stratifiée à 5 plis**, utilisée pour tous les choix.
- **Représentations comparées** : sac de mots (0,465), TF-IDF mots (0,565), TF-IDF 1-2 grammes (**0,577**)
  et TF-IDF de caractères (0,561). Réduction de dimension testée : chi2 (0,557) et LSA (0,515).
- **Déséquilibre** : pondération des classes (0,577), sous-échantillonnage (0,538), sur-échantillonnage (0,577).
- **Modèles** réglés par recherche sur grille :

| Modèle | F1 macro | Exactitude |
|---|---|---|
| **Super-learner (NB + SVM)** | **0,577** | 0,590 |
| SVM linéaire | 0,575 | 0,591 |
| Régression logistique | 0,569 | 0,586 |
| Naive Bayes | 0,535 | 0,571 |
| Random forest | 0,510 | 0,530 |
| Gradient boosting | 0,490 | 0,517 |
| Hasard | 0,063 | 0,073 |

La bonne discipline est parmi les 3 premières propositions du modèle pour **88 %** des abstracts.

![Matrice de confusion du script 1](figures/script1_matrice_confusion.png)

## Script 2 : PubMedBERT

[`script2_pubmedbert.ipynb`](script2_pubmedbert.ipynb)

- Encodeur biomédical `microsoft/BiomedNLP-BiomedBERT-base-uncased-abstract` (PubMedBERT), appliqué au
  texte nettoyé non lemmatisé. Troncature à 256 tokens, en gardant le début et la fin des abstracts longs.
- Deux usages : **plongements gelés** + régression logistique, et **ajustement fin** avec une tête de
  classification et une perte pondérée. Les deux sont combinés avec le SVM du script 1.
- Un jeu de validation sert aux choix (époque, C, poids de la combinaison), et un test interne de
  1 860 abstracts sert à la mesure finale.

| Modèle (test interne, mêmes abstracts) | F1 macro | Exactitude |
|---|---|---|
| Script 1 (TF-IDF + SVM) | 0,569 | 0,586 |
| PubMedBERT gelé + LR | 0,548 | 0,562 |
| PubMedBERT ajusté | **0,613** | 0,624 |
| **Combinaison PubMedBERT + SVM (final)** | 0,612 | 0,623 |

![Courbe d'apprentissage](figures/script2_courbe_apprentissage.png)

Le gain par rapport au script 1 (environ 4 points) porte surtout sur l'appareil locomoteur, les
systèmes de santé, la chirurgie et l'imagerie, des disciplines où le contexte et les synonymes comptent.

![F1 par discipline](figures/f1_par_discipline.png)

![Matrice de confusion du script 2](figures/script2_matrice_confusion.png)

## Limites

- L'étiquette est déclarée par les auteurs et un même sujet peut relever de deux disciplines.
  C'est pour ça que les disciplines transversales (épidémiologie, santé publique, soins primaires)
  restent mal reconnues.
- Un tiers des abstracts du test sont vides. Ils reçoivent la discipline la plus fréquente.

## Sorties

`predictions_projet1.csv` (script 1) et `predictions_projet1_script2.csv` (script 2), avec deux
colonnes `ID` et `pred`.
