# Extrating-Exploring-Converting-Data

Implémentation en Python des tutoriels tirés de *Natural Language Processing Recipes* (A. Kulkarni et A. Shivananda, Apress, 2019), appliqués aux données ouvertes du Maroc : [data.gov.ma](https://data.gov.ma/).

## Contenu

| Notebook | Sujet | Techniques |
|---|---|---|
| `Tuto_1_Data_extraction.ipynb` | Extraction des données | API, PDF, Word, JSON, HTML, expressions régulières, chaînes, web scraping |
| `Tuto_2_Data_exploring.ipynb` | Exploration et prétraitement | minuscules, ponctuation, mots vides, standardisation, orthographe, tokenisation, stemming, lemmatisation, nuage de mots, pipeline |
| `Tuto_3_Converting_Features.ipynb` | Texte vers caractéristiques | One Hot, CountVectorizer, N-grammes, co-occurrence, Hashing, TF-IDF, Word2Vec, FastText |

## Données

- Source : API CKAN du portail data.gov.ma (titres et descriptions des jeux de données), licence ODbL.
- Si l'API est inaccessible, les notebooks utilisent un petit extrait du portail intégré au code (copie dans `data/secours.csv`).
- La première cellule de chargement affiche la source réellement utilisée (`Source : ...`).

## Installation et exécution

```bash
pip install -r requirements.txt
jupyter notebook
```

Les notebooks peuvent aussi être ouverts dans Google Colab (« Exécution » puis « Tout exécuter »).

## Adaptations par rapport au livre

- L'API de data.gov.ma remplace l'API Twitter, et le portail remplace IMDB.
- Les textes étant en français : mots vides, correcteur, stemming et lemmatisation en français.
- Le modèle pré-entraîné Google News et l'étude de cas sur l'ebook Gutenberg ne sont pas repris.
- Le corpus étant petit, les résultats de Word2Vec et FastText sont illustratifs.

## Structure

```
.
├── Tuto_1_Data_extraction.ipynb
├── Tuto_2_Data_exploring.ipynb
├── Tuto_3_Converting_Features.ipynb
├── requirements.txt
└── README.md
```
