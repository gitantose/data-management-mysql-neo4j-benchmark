<h1 align="center">MySQL vs Neo4j Movie Benchmark</h1>

<p align="center">
  Benchmarking relational and graph database models on MovieLens-style recommendation queries.
</p>

<p align="center">
  <img src="docs/ermodel.jpg" width="700" alt="Movie benchmark ER model">
</p>

## Overview

This university exam project compares a relational MySQL implementation and a Neo4j graph implementation on MovieLens-style data. The project focuses on data modeling, import preparation, query design, indexing and performance comparison.

The benchmark executes equivalent recommendation-oriented queries on both database systems, validates output differences and compares execution time with and without indexes.

## Key Features

- MovieLens-style dataset preparation for relational and graph import.
- MySQL and Neo4j query execution from Python.
- Indexed and non-indexed benchmark runs.
- Output comparison reports between the two database models.
- Plots and benchmark summaries included for reproducibility.
- Environment-based database configuration with no committed credentials.

## Repository Structure

- `src/`: Python benchmark and plotting code.
- `data/original_dataset/`: original input CSV files.
- `data/clean_dataset/`: cleaned import-ready CSV files.
- `results/`: plots and summaries without indexes.
- `results_with_indexes/`: plots and summaries with indexes.
- `docs/`: final presentation, ER model and Neo4j import notes.

## Installation

```bash
python -m pip install -r requirements.txt
```

Copy the environment template:

```bash
cp .env.example .env
```

On Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

## Run

Load the included datasets into MySQL and Neo4j, then run:

```bash
python src/Application.py --run
python src/Application.py --run --use_index
python src/Application.py
```

The final command recomputes comparisons from existing benchmark outputs.

## Documentation

The final presentation and import notes are included in `docs/`. The generated benchmark plots are included in `results/` and `results_with_indexes/`.
