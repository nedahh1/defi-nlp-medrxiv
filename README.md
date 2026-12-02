# Défi NLP medRxiv

Deux problèmes de classification de textes sur des abstracts de preprints médicaux
déposés sur [medRxiv](https://www.medrxiv.org/). Pour chacun, on compare une approche de
machine learning classique (script 1) et une approche par modèle de langage neuronal (script 2).

| | Projet 1 : discipline | Projet 2 : humain ou IA |
|---|---|---|
| Question | Dans quelle discipline (16 classes) le preprint a-t-il été déposé ? | L'abstract a-t-il été écrit par un humain ou généré par un LLM ? |
| Métrique | F1 macro | F1 |
| Script 1 (ML classique) | TF-IDF + super-learner (Naive Bayes + SVM) : **0,577** | Stacking TF-IDF + stylométrie : **0,865** |
| Script 2 (deep learning) | PubMedBERT ajusté + SVM : **0,612** | RoBERTa ajusté : **0,892** |
| Dossier | [`projet1-discipline/`](projet1-discipline/) | [`projet2-detection-ia/`](projet2-detection-ia/) |

Les scores des deux scripts d'un même projet ne sont pas mesurés sur les mêmes abstracts. La
comparaison à jeu égal se trouve dans chaque script 2 (voir les README des projets).

## Contenu du dépôt

```
.
├── projet1-discipline/
│   ├── script1_ml_classique.ipynb
│   ├── script2_pubmedbert.ipynb
│   └── figures/
├── projet2-detection-ia/
│   ├── script1_ml_classique.ipynb
│   ├── script2_roberta.ipynb
│   └── figures/
├── data/README.md        # données attendues (non incluses)
└── requirements.txt
```

## Consulter les notebooks

Les notebooks sont enregistrés avec leurs résultats : les tableaux, les graphiques et les scores
s'affichent directement sur GitHub, sans rien exécuter.

Les données du défi ne sont pas partagées dans ce dépôt (voir [`data/README.md`](data/README.md)),
donc les notebooks ne peuvent pas être réexécutés tels quels. Ils ont été exécutés sur Google Colab,
avec un GPU pour les scripts 2. Les bibliothèques utilisées sont listées dans
[`requirements.txt`](requirements.txt).
