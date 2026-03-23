# DSA Assignment 3

This repository contains the work for Assignment 3 (Data Structures and Algorithms), including:

- A full notebook implementation and empirical analysis for Question 8.
- A LaTeX report source and compiled PDF for the assignment write-up.
- Generated figures for experimental results.

## Question 8 Summary

Question 8 evaluates the empirical behavior of three search structures under multiple input patterns and dataset scales:

- Binary Search Tree (BST)
- Red-Black Tree (RBTree)
- Hash Table (separate chaining)

Operations analyzed:

- `Insert(x)`
- `Search(x)`

Experimental settings:

- Dataset sizes: `10^3`, `10^4`, `10^5`
- Input patterns: random, sorted, adversarial

Measured outputs:

- Insertion time
- Search time
- Tree height (BST, RBTree)
- Hash collision metrics and average chain behavior

## Repository Structure

- `notebooks/Assignment3_Q8.ipynb`
	Main notebook for Question 8 implementation, benchmarking, plotting, and discussion.

- `graphs/`
	Generated plot outputs from the notebook:
	- `01_insert_search_performance.png`
	- `02_tree_heights_vs_bounds.png`

- `latex/Assignment_3.tex`
	Main assignment report source.

- `latex/q8.tex`
	Question 8 LaTeX fragment integrated into the main report.

- `latex/Assignment_3.pdf`
	Compiled assignment report.

- `pyproject.toml`
	Python project metadata and dependencies.

- `uv.lock`
	Locked dependency set for reproducible environment setup with `uv`.

## Environment and Dependencies

This project targets:

- Python `>= 3.12`

Core Python dependencies:

- `jupyter`
- `ipykernel`
- `pandas`
- `matplotlib`

## Setup

### Option 1: Using uv (recommended, lockfile present)

From the repository root:

```powershell
uv sync
```

### Option 2: Using pip in a virtual environment

From the repository root:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -U pip
pip install jupyter ipykernel pandas matplotlib
```

## Running the Notebook

1. Start Jupyter from the repository root.

```powershell
jupyter notebook
```

2. Open `notebooks/Assignment3_Q8.ipynb`.

3. Run all cells from top to bottom.

4. The plotting cells export figures to `graphs/`.

Important path note:

- The notebook sets `GRAPHS_DIR = "../graphs"`.
- This is correct when running the notebook from inside the `notebooks/` directory context.

## Reproducing LaTeX Report

The report files are in `latex/` and include Question 8 via `\input{q8}` in `Assignment_3.tex`.

Compile from inside the `latex` folder:

```powershell
cd latex
pdflatex Assignment_3.tex
pdflatex Assignment_3.tex
```

Running `pdflatex` twice ensures references and layout are fully resolved.

## Outputs and Interpretation (High-Level)

Typical observed trends (as expected from theory):

- BST performs well on random input but degrades significantly on sorted/adversarial insertion order.
- RBTree maintains near-logarithmic behavior across all tested input patterns.
- Hash Table shows near-constant average behavior on random/sorted data and increased collision effects under adversarial keys.

See notebook tables and generated graphs for exact values from your execution environment.

## Notes

- Runtime values vary by machine, interpreter version, and current system load.
- The repository includes both implementation artifacts (notebook, graphs) and report artifacts (LaTeX source and PDF) for end-to-end reproducibility.

