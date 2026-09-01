# MetroFlow Train Station Management System

**COM5013 Algorithms & Data Structures - CW1 Project**

MetroFlow is an object-oriented Python application that models train-station data using custom data structures and processes that data with explicit algorithms. It is designed around the assessment requirement to compare Big O performance, justify contextual choices, implement the chosen structures/algorithms, test them rigorously, document development in GitHub and explain the project in an in-class demonstration.

> **Data note:** the included station names are real London locations, but the route weights, Demo Express and timetable events are synthetic teaching data. They are not official TfL timetable information.

## What makes this project strong for the brief

- **Custom separate-chaining hash table** for station lookup: average O(1), worst O(n).
- **Sparse adjacency-list graph** for station connectivity: O(V+E) space.
- **Dijkstra + custom binary min-heap** for fastest positive-weight routes: O((V+E) log V).
- **BFS + custom circular queue** for the distinct fewest-stops objective: O(V+E).
- **Disruption-aware routing**: close/reopen an edge and recompute without rebuilding the graph.
- **Custom binary min-heap** for next train event: O(log n) insert/pop and O(1) peek.
- **Stable merge sort** for a complete chronological timetable: O(n log n) in best/average/worst cases.
- **34 passing unit tests + one opt-in million-value stress test** in the supplied version.
- **GitHub Wiki source pages, issue templates, benchmark tooling and demonstration guide**.

## Project layout

```text
metroflow_project/
├── src/metroflow/
│   ├── algorithms/
│   │   ├── graph.py
│   │   └── sorting.py
│   ├── data_structures/
│   │   ├── circular_queue.py
│   │   ├── hash_table.py
│   │   └── min_heap.py
│   ├── cli.py
│   ├── loader.py
│   ├── models.py
│   └── service.py
├── data/sample_network.json
├── tests/
├── benchmarks/benchmark.py
├── docs/wiki/
├── docs/DEMO_GUIDE.md
├── BIG_O_TABLE.md
└── pyproject.toml
```

## Run in VSCode

### 1. Open the folder

Open the extracted `metroflow_project` folder in VSCode.

### 2. Create and activate a virtual environment

Windows PowerShell:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

macOS/Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install the project and test tools

```bash
python -m pip install --upgrade pip
pip install -e ".[dev]"
```

### 4. Run the application

```bash
metroflow
```

or:

```bash
python -m metroflow.cli
```

Interactive route queries:

```bash
metroflow --interactive
```

The default demonstration shows a useful algorithmic contrast: Dijkstra selects a 13-minute multi-edge KX -> WAT path, while BFS selects the one-edge 25-minute Demo Express because BFS is minimizing stops, not travel time.

### 5. Run tests

```bash
pytest -q
```

Expected result for the supplied version:

```text
34 passed, 1 skipped
```

The skipped test is deliberately the million-value stress test. Run it explicitly with:

Windows PowerShell:

```powershell
$env:RUN_PERFORMANCE_TESTS="1"
pytest -m performance -q
```

macOS/Linux:

```bash
RUN_PERFORMANCE_TESTS=1 pytest -m performance -q
```

### 6. Generate coverage evidence

```bash
pytest --cov=metroflow --cov-report=term-missing --cov-report=html
```

### 7. Run benchmarks

```bash
python benchmarks/benchmark.py --sizes 1000 10000 50000
```

Million-value hash-table benchmark:

```bash
python benchmarks/benchmark.py --sizes 1000000 --hash-only
```
