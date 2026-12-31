# RAG : des fondations à la recherche hybride

Parcours pédagogique pour comprendre les principales briques d'un système de **Retrieval-Augmented Generation (RAG)**. Les notebooks construisent progressivement un pipeline de recherche : préparation des documents, embeddings, recherche vectorielle, recherche lexicale BM25, puis combinaison des résultats.

Le dépôt privilégie des implémentations explicites et lisibles afin de montrer comment fonctionne chaque étape. Les index des exercices sont en mémoire et ne constituent pas une base vectorielle persistante ni un service prêt pour la production.

## Parcours

À suivre dans l'ordre, en exécutant les cellules de chaque notebook de haut en bas :

| Notebook | Sujet | Contenu |
|---|---|---|
| [001_introducing-RAG.ipynb](./001_introducing-RAG.ipynb) | Introduction et découpage | Notions de RAG et comparaison de découpages par taille, phrases et sections. |
| [002_embeddings.ipynb](./002_embeddings.ipynb) | Embeddings | Création d'embeddings avec Voyage AI et préparation des chunks de `report.md`. |
| [003_vectordb.ipynb](./003_vectordb.ipynb) | Recherche vectorielle | Implémentation d'un index en mémoire, avec distances cosinus et euclidienne, puis recherche des chunks proches d'une requête. |
| [004_bm25.ipynb](./004_bm25.ipynb) | Recherche lexicale BM25 | Tokenisation, calcul des scores BM25 et classement des chunks selon les termes de la requête. |
| [005_hybrid.ipynb](./005_hybrid.ipynb) | Recherche hybride | Combinaison des index vectoriel et BM25 avec une fusion des rangs réciproques (RRF). |

Les notebooks `002`, `003` et `005` utilisent Voyage AI pour produire des embeddings. Le notebook BM25 est lexical et n'a pas besoin de cette API.

## Structure du dépôt

```text
.
├── 001_introducing-RAG.ipynb  # Introduction et stratégies de découpage
├── 002_embeddings.ipynb       # Embeddings Voyage AI
├── 003_vectordb.ipynb         # Index vectoriel en mémoire
├── 004_bm25.ipynb             # Recherche lexicale BM25
├── 005_hybrid.ipynb           # Recherche hybride vectorielle + BM25
├── report.md                  # Document d'exemple utilisé par les notebooks
├── pyproject.toml             # Dépendances et configuration du projet
├── uv.lock                    # Versions verrouillées pour reproduire l'environnement
└── README.md
```

## Prérequis

- Python **3.10 ou plus récent**
- [uv](https://docs.astral.sh/uv/getting-started/installation/)
- Git
- Pour ouvrir les notebooks dans VS Code : les extensions **Python** et **Jupyter**

## Installation

Depuis la racine du dépôt, dans PowerShell :

```powershell
uv sync
```

`uv` crée l'environnement `.venv` et installe les dépendances verrouillées dans `uv.lock`, y compris `ipykernel` pour exécuter les notebooks. Dans VS Code, ouvrez le dépôt, choisissez le noyau Python de `.venv` et exécutez les cellules. Si le noyau n'apparaît pas encore, sélectionnez **Python Environments** puis l'interpréteur `.venv`.

Pour lancer JupyterLab depuis le même environnement :

```powershell
uv run jupyter lab
```

Utilisez `uv sync` après une modification des dépendances ou pour reconstruire l'environnement depuis le verrou. Évitez `uv sync --no-dev` si vous avez besoin d'exécuter les notebooks : `ipykernel` et Jupyter sont déclarés dans le groupe de dépendances de développement.

## Clé Voyage AI

Créez un fichier `.env` à la racine du dépôt :

```dotenv
VOYAGE_API_KEY=votre_cle_voyage_ai
```

Les notebooks chargent cette variable avec `python-dotenv`. Le fichier `.env` est ignoré par Git : ne publiez jamais votre clé dans un notebook, un commit ou une capture d'écran. Sans clé valide, les cellules qui appellent l'API Voyage AI ne pourront pas générer d'embeddings ; les exercices BM25 restent indépendants de cette API.

## Stack technique

| Couche | Technologie | Rôle |
|---|---|---|
| Langage | Python `>=3.10` | Code des exercices et implémentation des index. |
| Notebooks | Jupyter `>=1.1.1`, `ipykernel >=7.3.0` | Exécution des notebooks dans JupyterLab ou VS Code. |
| Environnement | `uv`, `pyproject.toml`, `uv.lock` | Gestion de l'environnement et verrouillage des dépendances. |
| Embeddings | SDK `voyageai >=0.6.1`, modèle `voyage-3-large` | Création des vecteurs pour les recherches sémantiques. |
| Configuration | `python-dotenv >=1.2.5`, fichier `.env` | Chargement local de `VOYAGE_API_KEY`. |
| Recherche vectorielle | `VectorIndex`, implémenté dans les notebooks | Index en mémoire utilisant les distances cosinus ou euclidienne ; aucune base vectorielle externe. |
| Recherche lexicale | `BM25Index`, implémenté dans les notebooks | Calcul et classement BM25 avec tokenisation Python. |
| Recherche hybride | `Retriever`, implémenté dans le notebook 005 | Fusion des classements avec Reciprocal Rank Fusion (RRF). |

Les index et le retriever sont du code pédagogique inclus dans les notebooks, pas des dépendances installées depuis un paquet externe.

Pour ajouter une dépendance d'exécution ou un outil de développement :

```powershell
uv add nom-du-paquet
uv add --dev nom-de-l-outil
```

## Portée actuelle

Les exercices couvrent la récupération et le classement de passages. Les index vectoriel et BM25 sont des implémentations pédagogiques stockées en mémoire : ils ne persistent pas après l'arrêt du noyau. Le dépôt ne met pas encore en œuvre une base vectorielle de production, la génération d'une réponse par un LLM, ni une évaluation complète du pipeline.
