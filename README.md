# Adversarial Search — Connect Four

## Overview
A 6×7 Connect Four game implemented in Python. The project demonstrates game-state representation, legal actions, gravity-based moves, terminal-state detection, heuristic evaluation, depth-limited Minimax, and Alpha-Beta pruning.

## Features
- 6×7 Connect Four environment
- Human vs Human interactive game
- Heuristic evaluation from Red's perspective
- Depth-limited Minimax search
- Alpha-Beta pruning with centre-first move ordering
- Human vs AI interactive game

## Requirements
- Python 3.9+
- NumPy
- Matplotlib
- ipympl
- Jupyter Notebook

## Installation

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd connect_four_adversarial_search
python -m venv venv
```

Activate the environment:

**Windows PowerShell**
```powershell
venv\Scripts\Activate.ps1
```

**macOS / Linux**
```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Start Jupyter:

```bash
jupyter notebook
```

Open `connect_four_adversarial_search.ipynb` and run all cells from top to bottom.

## How to play
- In Human vs Human, click a column (0–6) to drop a piece.
- In Human vs AI, the AI plays Red and moves first. The human plays Yellow.
- Change `AI_DEPTH` in the notebook to adjust search depth. Higher depths may take longer.

## Algorithm
- Red (`1`) is the maximizing player.
- Yellow (`-1`) is the minimizing player.
- Terminal wins/losses are evaluated exactly.
- Non-terminal states at the depth limit are evaluated using a heuristic.
- Alpha-Beta pruning cuts off branches when `alpha >= beta`.

## Project files
- `connect_four_adversarial_search.ipynb` — complete notebook
- `requirements.txt` — Python dependencies

## Note
Interactive board clicking requires the Jupyter Matplotlib widget backend (`%matplotlib widget`) and `ipympl`.
