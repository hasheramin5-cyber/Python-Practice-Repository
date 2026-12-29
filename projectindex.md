# Projects Index (Section 18)

This index documents the practical CLI applications inside [`18. Projects/`](./18.%20Projects/).

## Projects Catalog

| Project Name | Category | Path | Entry Point | Overview |
| :--- | :--- | :--- | :--- | :--- |
| **RepoLens** | Developer Tools | [`18. Projects/01. Developer Tools/a. RepoLens/`](./18.%20Projects/01.%20Developer%20Tools/a.%20RepoLens/) | `src/repolens/__main__.py` | Lightweight Python repository intelligence CLI using AST analysis |
| **FileIntel** | File Data & Document Systems | [`18. Projects/02. File Data and Document Systems/a. FileIntel/`](./18.%20Projects/02.%20File%20Data%20and%20Document%20Systems/a.%20FileIntel/) | `src/fileintel/__main__.py` | Lightweight Python CLI for file, directory, storage, and duplicate analysis |

## Detailed Notes

### 1. RepoLens
* **Location:** [`18. Projects/01. Developer Tools/a. RepoLens/`](./18.%20Projects/01.%20Developer%20Tools/a.%20RepoLens/)
* **Documentation:** [RepoLens README](./18.%20Projects/01.%20Developer%20Tools/a.%20RepoLens/README.md)
* **Purpose:** Scans a local Python repository and extracts structural information—file counts, modules, imports, functions, async functions, classes, methods, line counts, and syntax errors—without external services.
* **Key Modules:** `cli.py`, `models.py`, `scanner.py`, `analyzer.py`, `reporter.py` (with automated tests in `src/tests/`).
* **Features:** Terminal and JSON report export, zero runtime dependencies.

### 2. FileIntel
* **Location:** [`18. Projects/02. File Data and Document Systems/a. FileIntel/`](./18.%20Projects/02.%20File%20Data%20and%20Document%20Systems/a.%20FileIntel/)
* **Documentation:** [FileIntel README](./18.%20Projects/02.%20File%20Data%20and%20Document%20Systems/a.%20FileIntel/README.md)
* **Purpose:** Scans directories to analyze file types, storage usage, largest files, empty files, and duplicate files using file hashes.
* **Key Modules:** `cli.py`, `models.py`, `scanner.py`, `analyzer.py`, `hashing.py`, `reporter.py` (with automated tests in `tests/`).
* **Requirements:** Python 3.10+ (standard-library based).
* **Install (editable):**
  ```bash
  cd "18. Projects/02. File Data and Document Systems/a. FileIntel"
  pip install -e .
  ```

## Adding a New Project

1. Create a clear subfolder inside `18. Projects/` with a `README.md`, `pyproject.toml`, and tests.
2. Add a row to the table above with an accurate relative link.
3. Cross-check against [Learning Roadmap](./LEARNING_ROADMAP.md) and [Contributing Guide](./CONTRIBUTING.md).
