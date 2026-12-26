<div align="center">

<img src="static/favicon.svg" alt="N-Puzzle Search Visualizer logo" width="64" height="64" />

# N-Puzzle Search Visualizer

**Interactive N-Puzzle Solver & Search Workbench**

Sliding-tile puzzle solver and Flask web workbench comparing BFS, DFS, Iterative Deepening, and A*.

<p>
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python 3.10+" />
  <img src="https://img.shields.io/badge/Flask-3.1%2B-000000?style=flat-square&logo=flask&logoColor=white" alt="Flask 3.1+" />
  <img src="https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="Vanilla JavaScript" />
  <img src="https://img.shields.io/badge/Search-BFS%20%7C%20DFS%20%7C%20IDS%20%7C%20A*-4A6B4E?style=flat-square" alt="BFS, DFS, IDS, and A*" />
</p>

<p>
  <a href="#screenshots">Screenshots</a> ·
  <a href="#architecture-and-stack">Architecture</a> ·
  <a href="#algorithms-and-limits">Algorithms</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#api-overview">API</a> ·
  <a href="#sample-runs">Sample runs</a> ·
  <a href="#verification">Verification</a> ·
  <a href="#documentation">Docs</a>
</p>

</div>

Solve and inspect sliding-tile puzzles from **2×2 through 5×5** (**3×3** by default) with the blank (`0`) in the **top-left corner** of the goal board (`0 1 2 / 3 4 5 / 6 7 8`). Edit starting states, generate solvable shuffles, animate solutions on a procedural wooden board, compare all five search configurations side by side, inspect the search tree and expansion order, and export solved runs as JSON. The web interface serves no remote scripts or font services; the console solver uses only the Python standard library.

## Screenshots

<p align="center">
  <img src="docs/images/workbench.jpg" alt="N-Puzzle workbench showing the wooden board, solution playback controls, and A* search results" width="820" />
</p>

<p align="center">
  <img src="docs/images/search-tree.jpg" alt="Search tree for the lab example with the solution branch highlighted" width="405" />
  <img src="docs/images/expansion-order.jpg" alt="Expansion-order viewer showing a processed board, previous and next controls, and its heuristic value" width="405" />
</p>

## Architecture and stack

The browser workbench communicates with a single Flask server over `GET /` and `POST /api/solve`. Request validation, solvability checks, budget enforcement, and tree/trace serialization live in `npuzzle/web_service.py`, while the four search modules share board utilities, Zobrist hashing, heuristics, and path reconstruction inside `npuzzle/`.

| Layer | Technology |
| :--- | :--- |
| Solver core | Python 3.10+ standard library (`collections.deque`, `heapq`, 64-bit Zobrist hashing) |
| Web backend | Flask `>=3.1,<4` (`app.py`, `16 KB` max JSON payload, local development server) |
| Frontend | HTML5, CSS3, vanilla JavaScript (`static/app.js`, `static/tree.js`), self-hosted DM Sans |
| Console CLI | `main.py` and `npuzzle/display.py` with zero external dependencies |

<details>
<summary>Repository layout</summary>

```text
Lab1/
├── app.py                   Flask page and /api/solve endpoint
├── main.py                  Console example runner
├── algorithms.py            Compatibility re-exports for solveNPuzzle
├── requirements.txt         Python dependencies (Flask>=3.1,<4)
├── npuzzle/
│   ├── solver.py            Algorithm dispatcher (bfs, dfs, ids, a*)
│   ├── puzzle.py            Board state, legal moves, solvability parity, Zobrist hashing
│   ├── heuristics.py        Manhattan and Euclidean distance functions
│   ├── output.py            Result wrapper and path reconstruction
│   ├── display.py           Console board formatting
│   ├── web_service.py       Input validation, search execution, JSON serialization
│   └── search/
│       ├── bfs.py           Breadth-first search
│       ├── dfs.py           Depth-first search
│       ├── ids.py           Iterative deepening search
│       ├── astar.py         A* search
│       └── limits.py        SearchBudget (5 s / 1,000,000 nodes) and 300-node tree recorder
├── templates/
│   └── index.html           Workbench markup
├── static/
│   ├── app.js               Tile movement, playback, comparison table, JSON export
│   ├── tree.js              Search-tree rendering, zoom, and fit controls
│   ├── style.css            Responsive layout and procedural wood-board styling
│   ├── favicon.svg          App icon
│   └── fonts/               Self-hosted DM Sans font and SIL Open Font License
└── docs/
    ├── report.md            Technical report and analysis
    ├── report-results.json  Saved sample-run measurements
    └── images/              Workbench, search-tree, and expansion-order screenshots
```

</details>

## Algorithms and limits

| Algorithm | Search strategy | Options | Optimal path |
| :--- | :--- | :--- | :---: |
| BFS | FIFO queue (`deque`); searches level by level | — | Yes |
| DFS | LIFO stack; mutable board with undo entries | `depth_limit` | No |
| Iterative deepening (`ids`) | Repeats depth-limited DFS at limits `0, 1, 2, ...` | `max_depth` | Yes (with depth-tracked revisits) |
| A* (`a*`) | Min-heap (`heapq`) ordered by `f = g + h` | Manhattan or Euclidean | Yes |

Every slide moves the blank (`0`) up, down, left, or right at unit cost (`1`). Both heuristics ignore the blank tile and are admissible and consistent.

### Metrics reported

- **Path cost:** number of moves in the returned solution.
- **Nodes expanded:** processed entries after stale-entry checks, including the goal and depth-cutoff entries. Iterative deepening sums all passes.
- **Search depth:** maximum processed depth, which can exceed the returned solution length.
- **Running time:** search elapsed time via `time.perf_counter()`, excluding HTTP overhead and JSON formatting.

### Implementation notes and budgets

- **Web search budget:** `SearchBudget` in `npuzzle/search/limits.py` stops runs at **5 seconds** or **1,000,000 processed nodes**. Budget stops (`limited`), depth cutoffs (`not_found`), and unsolvable boards (`unsolvable`) are returned as distinct statuses.
- **Expansion trace:** completed runs return the full recorded processing order with no display or export cap. Unsolved or budget-limited runs omit the full trace.
- **Search-tree preview:** capped at **300 accepted entries** with discovery parents; rejected duplicate routes are omitted and truncation is flagged. For IDS, the tree shows the final attempted pass while metrics and expansion traces cover all passes.
- **DFS depth tracking:** when a depth cutoff is set (including inside IDS), DFS records explored depths and allows revisiting a state if reached via a shallower route (`seen_at > depth + 1`).
- **State identity:** 64-bit Zobrist hashing updated incrementally on tile swaps, assuming no hash collisions.

## Quick start

Requires **Python 3.10+**.

### 1. Create a virtual environment and install dependencies

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

On Windows PowerShell:

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

### 2. Run the web workbench

```bash
python app.py
```

Open [http://127.0.0.1:5000](http://127.0.0.1:5000). Stop the server with `Ctrl+C`. Automatic reloading is disabled, so restart after editing Python files or templates.

Workbench features include editable boards (`0` to `N² − 1`), solvable shuffles, **Lab example** preset, animated playback (`Next`, `Back`, `Play`, slider, arrow keys), manual legal tile moves, side-by-side **Compare algorithms**, zoomable **Search tree**, step-by-step **Expansion order**, and JSON export.

### 3. Console and Python usage

Run the standalone console example (standard library only):

```bash
python3 main.py
```

Call the solver directly from Python (`"bfs"`, `"dfs"`, `"ids"`, or `"a*"`):

```python
from npuzzle import solveNPuzzle, dfs, ids

start = (1, 2, 5, 3, 4, 0, 6, 7, 8)
result = solveNPuzzle(start, "a*")

if result is not None:
    print("Moves:", result.getPath())
    print("Cost:", result.getCost())
    print("Time (seconds):", result.getTime())

# Optional depth limits (no time/node budget unless SearchBudget is passed)
dfs_result = dfs(start, depth_limit=20)
ids_result = ids(start, max_depth=20)
```

The compatibility import `from algorithms import solveNPuzzle` is also supported.

## API overview

| Method & path | Description |
| :--- | :--- |
| `GET /` | Serves the HTML workbench (`templates/index.html`) |
| `POST /api/solve` | Validates the board, checks solvability, runs the selected algorithm, and returns JSON |

`POST /api/solve` request body (max `16 KB`):

| Field | Type | Default | Notes |
| :--- | :--- | :--- | :--- |
| `state` | `int[]` | Required | Row-major square board (`2×2` to `5×5`) containing `0`..`N²−1` once |
| `algorithm` | `string` | `"astar"` | One of `"bfs"`, `"dfs"`, `"ids"`, `"astar"` |
| `heuristic` | `string` | `"manhattan"` | `"manhattan"` or `"euclidean"` |
| `depth_limit` | `int \| null` | `null` | Non-negative depth limit for `dfs` or `max_depth` for `ids` |

Invalid input returns HTTP `400` with `{ "error": "..." }`. Valid requests return HTTP `200` with `status` set to `"solved"`, `"unsolvable"`, `"limited"`, or `"not_found"`, along with metrics (`nodes_expanded`, `search_depth`, `running_time`), `tree`, and (when solved) `path`, `states`, `cost`, `expansions`, and `path_heuristics`.

## Sample runs

Single-run measurements recorded in [docs/report.md](docs/report.md) (5 s / 1,000,000-node budget; DFS and IDS capped at depth 32; goal is `0 1 2 / 3 4 5 / 6 7 8`).

### Sample A — Lab example (`1 2 5 / 3 4 0 / 6 7 8`)

| Algorithm | Status | Path cost | Nodes expanded | Search depth | Time (ms) |
| :--- | :---: | ---: | ---: | ---: | ---: |
| BFS | solved | 3 | 11 | 3 | 0.0894 |
| DFS (limit 32) | solved | 31 | 11,765 | 32 | 30.0911 |
| Iterative deepening | solved | 3 | 32 | 3 | 0.1106 |
| A* — Manhattan | solved | 3 | 4 | 3 | 0.0451 |
| A* — Euclidean | solved | 3 | 4 | 3 | 0.0469 |

### Sample B — Four-move arrangement (`1 4 2 / 3 7 5 / 6 8 0`)

| Algorithm | Status | Path cost | Nodes expanded | Search depth | Time (ms) |
| :--- | :---: | ---: | ---: | ---: | ---: |
| BFS | solved | 4 | 24 | 4 | 0.0773 |
| DFS (limit 32) | solved | 16 | 34,299 | 32 | 84.2373 |
| Iterative deepening | solved | 4 | 42 | 4 | 0.1338 |
| A* — Manhattan | solved | 4 | 5 | 4 | 0.0544 |
| A* — Euclidean | solved | 4 | 5 | 4 | 0.0401 |

## Verification

```bash
# Run the console solver example
python3 main.py

# Check JavaScript syntax (requires Node.js)
node --check static/app.js
node --check static/tree.js
```

## Documentation

| Document | Contents |
| :--- | :--- |
| [Technical report](docs/report.md) | Algorithm walkthroughs, data structures, hashing, heuristics, and full sample-run analysis |
| [Sample-run data](docs/report-results.json) | Raw JSON output for the recorded sample runs |
| [Font license](static/fonts/OFL.txt) | SIL Open Font License for bundled DM Sans |
