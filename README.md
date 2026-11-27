# Polars par la pratique

Reprise du cours Pandas (chapitres 0 à 8) avec Polars : un notebook de comparaison, puis trois exercices.

## Installation

Il faut [uv](https://docs.astral.sh/uv/). Depuis ce dossier :

```bash
uv sync
uv run jupyter lab
```

`uv sync` crée l'environnement `.venv` avec les versions exactes du fichier `uv.lock` (Python 3.13, Polars, Pandas, JupyterLab).

## Contenu

| Fichier | Rôle |
|---|---|
| `01_pandas_vs_polars.ipynb` | Chaque notion du cours Pandas et son équivalent Polars, sur les mêmes données, avec les différences de comportement à connaître. À garder ouvert pendant les exercices. |
| `exercices/exercice_1_prise_en_main.ipynb` | Sélection, filtres, tri, création de colonnes (JO) |
| `exercices/exercice_2_manipulation.ipynb` | Nettoyage d'un export de commandes, agrégations et regroupements |
| `exercices/exercice_3_mise_en_situation.ipynb` | Bilan annuel d'une boutique et médailles par continent : concaténation et jointures |
| `corrections/` | Une correction par exercice, exécutée |
| `donnees/` | Les jeux de données |

Les exercices se font dans l'ordre. Chacun se termine par des questions « Pour aller plus loin ».
