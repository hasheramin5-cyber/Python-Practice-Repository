# Getting Started with Python Practice Repository

Welcome! This guide walks you through setting up Python, getting a local copy of **Python-Practice-Repository**, running your first script, and knowing where to go next.

## Prerequisites

* **Git** (optional if you only download a ZIP, recommended for contributing)
* **Python 3.x** installed from [python.org](https://www.python.org/downloads/) (Python 3.10+ recommended for Section 18 projects such as **FileIntel**)
* A code editor such as **Visual Studio Code** (with the official Python extension)

## 1. Fork and Clone the Repository

1. Fork `hasheramin5-cyber/Python-Practice-Repository` on GitHub so you have your own copy.
2. Clone your fork to your computer (replace `<your-username>` with your GitHub username):

   ```bash
   git clone https://github.com/<your-username>/Python-Practice-Repository.git
   cd Python-Practice-Repository
   ```

## 2. Verify Python Installation

Open your terminal or command prompt and check your Python version:

```bash
python --version
```

*(On some macOS/Linux systems, use `python3 --version`.)*

On Windows, if `python` is not recognized, reinstall or repair Python and make sure **Add Python to PATH** is checked.

## 3. Recommended Workflow

1. Start in `01. Basics/` and move sequentially through `02. Conditions/`, `03. Loops/`, `04. Functions/`, and the rest of the numbered modules.
2. Check if the folder has notes or sample files (for example, `sample.txt` is in the root for file-handling reference).
3. Write your solution, run it, and test edge cases before moving on.
4. Once comfortable with core modules, explore `18. Projects/` for larger CLI tools (**RepoLens** and **FileIntel**).

## 4. Running Python Programs

Change into a module directory and run a script:

```bash
cd "01. Basics/a. Easy"
python "01. Hello World .py"
```

*(Use `python3` if your environment maps `python` to Python 2 or requires `python3`.)*

In VS Code, you can also open the `.py` file and click **Run Python File** in the top-right corner.

## 5. Other Helpful Docs in This Repo

* [Main README](./README.md) — Overview, repository tree, and section links
* [Learning Roadmap](./LEARNING_ROADMAP.md) — Suggested `01`–`18` study progression
* [Projects Index](./PROJECTS.md) — Summary of practical builds in `18. Projects/`
* [Resources](./Resources/README.md) — External docs, tutorials, and practice platforms
* [Contributing Guide](./CONTRIBUTING.md) and [Code of Conduct](./CODE_OF_CONDUCT.md)
* [License](./LICENSE) — MIT License
