# RAG et recherche agentique

Parcours pratique pour comprendre et construire, étape par étape, un système de **Retrieval-Augmented Generation (RAG)**. Les notebooks servent de support aux expérimentations : on part du découpage de documents, puis on avance vers la recherche et l'assemblage d'un flux RAG complet.

> **État du dépôt :** l'introduction au RAG et les premières stratégies de découpage sont présentées dans le notebook. Les autres étapes ci-dessous constituent la feuille de route du cours ; elles ne sont pas toutes implémentées à ce stade.

## Objectifs

- Comprendre pourquoi et comment donner à un modèle de langage du contexte pertinent issu de documents.
- Comparer les stratégies de découpage et leur effet sur la qualité de la recherche.
- Transformer des passages de texte en représentations vectorielles et retrouver les passages utiles.
- Assembler et évaluer un pipeline RAG, de l'ingestion des documents à la réponse.
- Comparer la recherche sémantique à la recherche lexicale BM25 et explorer une approche multi-index.
- Comprendre les bases de la recherche agentique et les choix de conception associés.

## Parcours et concepts

| Étape | Sujet | Concepts abordés | État |
|---|---|---|---|
| 1 | Introduction au RAG | Limites du contexte d'un LLM, récupération de passages, génération conditionnée par le contexte | Présentée |
| 2 | Stratégies de découpage | Découpage par taille, phrases/structure et sections, taille des chunks, chevauchement | Présentée |
| 3 | Embeddings de texte | Représentation vectorielle, similarité sémantique et récupération de passages | À explorer |
| 4 | Flux RAG complet | Ingestion, préparation, indexation, récupération, construction du prompt et génération | À explorer |
| 5 | Implémentation du flux RAG | Mise en œuvre des composants et expérimentation de bout en bout | À explorer |
| 6 | Recherche lexicale BM25 | Correspondance lexicale, classement des résultats et comparaison avec la recherche sémantique | À explorer |
| 7 | Pipeline RAG multi-index | Combinaison de plusieurs index et stratégies de récupération | À explorer |

### Pourquoi le découpage compte

Un chunk trop grand peut apporter du contexte inutile ; un chunk trop petit peut perdre le sens d'un passage. Le découpage par taille est une base robuste, le découpage par phrases préserve davantage la forme du texte, et le découpage par sections exploite la structure d'un document. Le choix dépend des documents et de l'usage visé ; le chevauchement aide à conserver le contexte entre deux chunks.

### Vue d'ensemble d'un pipeline RAG

Un pipeline typique prépare les documents, les découpe, indexe leurs représentations, récupère les passages pertinents pour une question, puis fournit ces passages à un modèle de langage afin qu'il formule une réponse ancrée dans les sources. La recherche lexicale BM25 et les embeddings répondent à des besoins différents ; une architecture multi-index permet d'étudier leur combinaison.

## Stack technique

- **Python** pour les exercices et l'implémentation des composants.
- **Jupyter Notebook** (`.ipynb`) pour expliquer, exécuter et comparer les expériences.
- **uv** pour gérer le projet Python, ses dépendances et son environnement virtuel.
- **Git** pour suivre les étapes du cours.
- **Markdown** comme format de document d'exemple dans `report.md`.
- Les bibliothèques de modèles, d'embeddings et d'index seront choisies et ajoutées au fur et à mesure des étapes ; aucune bibliothèque RAG particulière n'est imposée par la configuration initiale.

## Structure du dépôt

```text
.
├── 001_introducing-RAG.ipynb  # Introduction et exercices de découpage
├── report.md                  # Document d'exemple utilisé par le notebook
├── .env.example               # Modèle local des variables de configuration
├── pyproject.toml             # Métadonnées du projet et dépendances uv
├── uv.lock                    # Verrouillage reproductible des dépendances
└── README.md
```

Le fichier `.env` local est volontairement ignoré par Git. Le notebook actuel lit directement le document d'exemple et ne charge pas encore de variables d'environnement.

## Installation

Prérequis : Python **3.10 ou plus récent** et Git. Installez `uv` selon la [documentation officielle](https://docs.astral.sh/uv/getting-started/installation/) si la commande n'est pas déjà disponible.

Depuis la racine du dépôt, dans PowerShell :

```powershell
uv sync --inexact
Copy-Item .env.example .env
```

`uv sync --inexact` crée ou synchronise l'environnement du projet à partir de `pyproject.toml` et `uv.lock` sans supprimer les paquets supplémentaires d'un `.venv` préexistant. C'est utile ici, car l'environnement local contenait déjà des outils Jupyter. Dans un environnement neuf, `uv sync` suffit. L'environnement se trouve dans `.venv/`, qui n'est pas suivi par Git. Le projet commence sans dépendance applicative ; les outils et bibliothèques nécessaires seront ajoutés aux étapes correspondantes.

Pour ouvrir le notebook, installez Jupyter dans l'environnement du projet puis lancez-le :

```powershell
uv add --dev jupyter ipykernel
uv run jupyter lab
```

Vous pouvez aussi ouvrir `001_introducing-RAG.ipynb` dans VS Code et sélectionner l'interpréteur Python du dossier `.venv`.

## Configuration et secrets

Renseignez uniquement les variables nécessaires dans `.env` pour les exercices qui utiliseront un fournisseur de modèles :

```dotenv
LLM_API_KEY=
LLM_BASE_URL=
LLM_MODEL=
EMBEDDING_MODEL=
```

Ces noms sont des exemples génériques à adapter au fournisseur retenu. Ne renseignez jamais une vraie clé dans `.env.example`, dans un notebook ou dans un commit Git. Le notebook actuel n'a pas encore besoin de ces variables.

## Commandes uv utiles

```powershell
uv sync                         # Synchroniser l'environnement avec le verrou
uv add nom-du-paquet            # Ajouter une dépendance d'exécution
uv add --dev nom-de-l-outil     # Ajouter un outil de développement
uv run python --version         # Exécuter une commande dans l'environnement du projet
uv lock --check                 # Vérifier que le verrou correspond au projet
```

## Progression

Chaque partie du cours pourra être ajoutée sous forme de notebook ou de module Python dédié, accompagnée de ses exemples et, lorsque pertinent, de tests. Les étapes terminées, dépendances et commandes seront actualisées ici à mesure de l'avancement.
