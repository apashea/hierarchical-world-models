
| Path | Purpose |
|---|---|
| `README.md` | This file: repository overview, structure and setup. |
| `LICENSE` | MIT License. Only MIT-compatible code may be added (see `CONTRIBUTING.md`). |
| `CONTRIBUTING.md` | Contribution policy (branches, folder ownership), AI-use policy and licensing rules. Read before your first push. |
| `requirements.txt` | Installation requirements. The library set is still under discussion, so changes should be agreed with the group. |
| `.gitignore` | Files that are not pushed: caches, virtual environments, experiment outputs, large binaries and the contents of `visualizations/`. |
| `references.bib` | Copy of the shared bibliography maintained in Overleaf. Model READMEs cite entries by key. |
| `models/` | One subfolder per model (see below). |
| `environments/` | Environments and any wrappers, with a README listing all of them. |
| `scripts/` | Simulation scripts that run models from `models/` on environments from `environments/`. |
| `visualizations/` | Output figures produced by scripts. Ignored by git except its README. |
| `notebooks/` | Notebooks for testing and demonstrating models. |
| `tests/` | Optional tests. To be added as the code stabilises. |

## `models/<model>/`

Each model gets its own subfolder. This is the main way we work asynchronously without merge or logical conflicts: **edit only your own folder.** Copy `models/_template/` to start.

Each model folder contains:
- The model code.
- A `README.md` with these sections:
  - Description of the model.
  - How to use it, including details of the inference and learning algorithms.
  - How parameters are structured.
  - Relevance to the project, for example whether it is an existing published model.
  - Relevant literature, and how it relates to entries in `references.bib`.
  - Environments and tasks it was tested on, with the full file paths of the scripts, helpers and visualizations involved.
  - A brief summary of results.
- An `AGENTS.md` (or similar file) **only if** AI tools were used, recording how.

## `environments/`

Holds the environments we use and any necessary wrappers, each in its own subfolder (`environments/<environment>/`). `environments/README.md` identifies every environment, including where it comes from and any wrapper or modification we apply.

## `scripts/<script_folder>/`

Scripts that run simulations using models from `models/`. Each contributor keeps their scripts in their own subfolder. Copy `scripts/_template/` to start. Scripts write figures to `visualizations/<script>/`.

## `visualizations/<script>/`

Figures produced by scripts. The folder is git-ignored to keep the repository small. Only finalized or important interim results are pushed. If you want a specific visualization committed, tell the repository maintainer, who will add it (`git add -f`).

## `notebooks/`

Notebooks for testing models. They are not required at the start. Over time, key models will move from `scripts/` into notebooks as code demonstrations, ideally runnable on Google Colab with links.

## Setup

1. Clone the repository and create a virtual environment:
   ```bash
   git clone <repository-url>
   cd hierarchical-world-models
   python -m venv .venv
   source .venv/bin/activate      # Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   ```
2. Run scripts and notebooks **from the repository root** so that imports such as `from models.<model> import ...` resolve. Run scripts as modules, for example `python -m scripts.<script_folder>.<script>`.

Hardware and library requirements for specific models should be recorded in that model's README.

## Contributing

- Push to `dev` or your own branch. The maintainer consolidates into `main`.
- Keep your work inside your own subfolders: `models/<your_model>/`, `environments/<environment>/`, `scripts/<your_script_folder>/`.
- AI services must not push directly. Note any AI use in the relevant `models/<model>/` folder.
- Do not copy code from libraries that lack a compatible open-source license.

Full details are in [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT. See [LICENSE](LICENSE).
