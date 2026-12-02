# Projet 2 : abstract écrit par un humain ou par une IA ?

Le jeu de données mélange de vrais abstracts medRxiv (mars à septembre 2026) et des abstracts générés
par plusieurs LLM à partir du titre et de l'abstract d'un vrai preprint. L'objectif est de prédire
**humain (0)** ou **IA (1)**. 28,7 % des abstracts sont générés par une IA.

## Script 1 : TF-IDF, stylométrie et stacking

[`script1_ml_classique.ipynb`](script1_ml_classique.ipynb)

- **Nettoyage volontairement léger** : on garde la casse, la ponctuation et la mise en forme, qui
  portent le style. Le prétraitement classique (mots vides, racinisation) fait baisser le F1 de
  0,769 à 0,736. Les abstracts vides, tous IA dans le jeu d'entraînement, sont classés IA par une règle.
  Les doublons sont retirés.
- **32 variables stylométriques** : longueur et régularité des phrases, richesse du vocabulaire,
  mots typiques des LLM, lisibilité de Flesch, ponctuation et typographie.
- **Validation croisée stratifiée à 5 plis**, avec un seuil choisi pour maximiser le F1.

| Modèle | F1 | Précision | Rappel | AUC |
|---|---|---|---|---|
| Naive Bayes (mots) | 0,417 | 0,699 | 0,297 | 0,810 |
| TF-IDF mots + LR | 0,769 | 0,757 | 0,782 | 0,937 |
| TF-IDF caractères + LR | 0,813 | 0,814 | 0,812 | 0,956 |
| Stylométrie + boosting | 0,822 | 0,952 | 0,723 | 0,960 |
| **Stacking (final)** | **0,865** | 0,885 | 0,845 | 0,979 |

![Comparaison des modèles](figures/script1_comparaison_modeles.png)

- Une **validation croisée imbriquée** donne aussi 0,865 : le stacking et le choix du seuil ne
  rendent pas le score optimiste.
- En comptant les abstracts vides (classés IA sans erreur), le F1 estimé est d'**environ 0,90**.
- **Robustesse** : si l'on efface les indices de mise en forme (titres collés, tirets longs,
  apostrophes…), le F1 tombe à 0,661. Une bonne partie du signal vient donc de la façon dont les
  textes ont été collectés.

![Variables stylométriques](figures/script1_variables_stylometriques.png)

## Script 2 : GPT-2 et RoBERTa

[`script2_roberta.ipynb`](script2_roberta.ipynb)

- **A. Perplexité GPT-2** : 5 variables de surprise (inspirées de GLTR), données à une régression logistique.
- **B. Fine-tuning de `roberta-base`** : perte pondérée, AdamW avec warm-up, 3 époques, troncature à
  512 tokens.
- Le jeu de validation (20 %) sert uniquement à l'évaluation. L'époque et les seuils sont choisis sur
  un jeu de réglage séparé (10 %).

| Modèle (même jeu de validation) | F1 | Précision | Rappel | AUC |
|---|---|---|---|---|
| A. Perplexité GPT-2 + LR | 0,407 | 0,297 | 0,644 | 0,604 |
| Script 1 (stacking) | 0,843 | 0,843 | 0,843 | 0,977 |
| **B. RoBERTa ajusté (final)** | **0,892** | 0,942 | 0,848 | 0,989 |

![Comparaison script 2](figures/script2_comparaison.png)

![Matrice de confusion RoBERTa](figures/script2_matrice_confusion.png)

Le deep learning apporte environ 5 points de F1. En comptant les abstracts vides, le F1 estimé sur
le test est d'**environ 0,92**.

## Limites

- Les deux scripts profitent en partie d'artefacts de collecte (mise en forme des abstracts medRxiv).
- La généralisation à des LLM absents de l'entraînement n'est pas garantie.
- 1,2 % des abstracts « humains » sont classés IA avec une forte probabilité. Une partie peut venir de
  textes rédigés avec l'aide d'une IA (bruit d'étiquetage).

## Sorties

`predictions_script1.csv` et `predictions_script2.csv`, avec deux colonnes `ID` et `pred`.
