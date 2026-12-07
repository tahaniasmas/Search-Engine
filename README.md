# Moteur de recherche Reuters-21578 (Phases 1 et 2)

Application de bureau PyQt6 : indexation d'un corpus, moteur de recherche pour invités et
utilisateurs connectés, évaluation des modèles. Les algorithmes (prétraitement, stemming de Porter,
pondérations, index, fonctions de matching, mesures d'évaluation) sont codés à la main :
ni NLTK, ni spaCy, ni scikit-learn, ni pandas. Seul matplotlib sert à tracer les courbes.

## Installation

```
pip install -r requirements.txt        # PyQt6 et matplotlib
```

Python 3.10 ou plus récent. Placez ensuite les fichiers `reut2-000.sgm` à `reut2-021.sgm` dans
`../dataset/reuters` (ou choisissez le dossier depuis l'application).

## Lancement

```
python main.py            # petit lanceur : Administrateur ou Utilisateur
python main.py --admin    # interface administrateur
python main.py --user     # interface utilisateur
```

## Parcours conseillé

**Administrateur** (barre latérale à gauche)

| Page | Ce qu'on y fait |
|---|---|
| Indexation | Choisir le dossier, cliquer sur « Analyser », vérifier la sélection (10 classes, 100 documents par classe, au moins 1 000 documents), choisir et ordonner les étapes du pipeline, cliquer sur « Générer les index ». |
| Index et mémoire | Vocabulaire, nombre de documents, RAM de chaque structure, sauvegarde et rechargement des index. Explorateur des matrices et des listes inversées. |
| Paramètres de recherche | Index de travail, pondération, fonction de matching, taille maximale de requête (troncature ou refus), K. Test rapide. |
| Évaluation | Requêtes Q-nom et Q-desc, qrels, grille de configurations, fichiers `.run` au format TREC, tableaux et courbes. |
| Validation | Tests obligatoires : mini-corpus d1, d2, d3 et exercice du TD 3. |

**Utilisateur** : recherche en invité, ou connexion pour sauvegarder les recherches, cocher les
documents pertinents (ligne verte), télécharger les listes en CSV ou JSON et consulter son profil.
Les réglages viennent de l'administrateur : le bouton « Actualiser les paramètres » les relit.

## Fichiers produits

```
saved_indexes/<nom>/            index sauvegardé (JSON + matrices binaires)
app_data/search_config.json     paramètres de recherche
app_data/users/                 comptes (mots de passe hachés) et profils
app_data/evaluation/            queries.json, qrels.txt, results.json, runs/*.run (format TREC)
app_data/exports/               listes téléchargées par les utilisateurs
```

## Tests

```
python validation_tests.py                 # 17 tests attendus : 0 échec
python tests/test_preprocessing.py         # stemmer, lemmatiseur, pipeline
python tests/test_end_to_end.py            # corpus -> index -> sauvegarde -> recherche -> évaluation
python tests/verifier_trec_eval.py app_data/evaluation/qrels.txt app_data/evaluation/runs/TF-IDF_cosinus_desc.run
```

## Organisation du code

| Fichier | Rôle |
|---|---|
| `../corpus_loader.py` | Lecture des `.sgm`, comptage des classes, sélection du corpus de travail |
| `../preprocessing.py`, `stemmer.py`, `lemmatizer.py` | Pipeline dynamique, Porter, lemmatisation |
| `../indexing.py` | Pondérations (BoW, F, TF, TF-IDF) et structures (2 matrices, liste inversée) |
| `../performance.py`, `serializer.py` | Mesure de la RAM, sauvegarde et rechargement |
| `../matching.py`, `search_engine.py` | Fonctions de matching et moteur de recherche |
| `../evaluation.py` | qrels, runs TREC, mesures, courbes |
| `../accounts.py` | Comptes (PBKDF2), historique, profil |
| `../validation_tests.py` | Tests de validation de l'énoncé |
| `../admin_dashboard.py`, `user_interface.py`, `main.py` | Fenêtres et point d'entrée |
| `../gui` | Thème, icônes, composants, graphiques, pages d'évaluation, de paramètres et de validation |

## Limites connues

- La Phase 3 (LSI, profil exploité pour personnaliser les résultats) n'est pas incluse : le profil est
  construit et affiché, pas encore utilisé.
- La variante du corpus sans balises (Kaggle) n'est pas gérée : le lecteur attend le format SGML de l'UCI.
- Le lemmatiseur repose sur des règles et une liste de formes irrégulières : il couvre les cas courants,
  pas tout l'anglais.
- Les 8 matrices denses d'un index de 1 000 documents occupent environ 170 Mo en RAM et sur disque.
  Elles sont ignorées si leur estimation dépasse la limite de mémoire choisie (1 500 Mo par défaut).
  
## Author

**Tahani Asma Sellam**
