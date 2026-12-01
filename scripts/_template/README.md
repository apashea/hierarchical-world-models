# Script folder template

Copy this folder to `scripts/<your_script_folder>/` and edit only your own folder.

## Contents

Put simulation scripts here that run models from `models/` on environments from `environments/`.

## Conventions

- Run scripts from the repository root, as modules:
  ```bash
  python -m scripts.<your_script_folder>.<script>
  ```
- Import models and environments from the repository root, for example `from models.<model> import ...`.
- Write figures to `visualizations/<script>/`. That folder is git-ignored. To push a specific figure, tell the maintainer.
- Do not commit large outputs, checkpoints or logs (see `.gitignore`).

## What to record for each script

- Which model and environment it runs.
- The command to run it.
- Hardware used and execution time.
- Whether it succeeded, and any incomplete aspects or open questions.

Reference your scripts, with full file paths, in the corresponding `models/<model>/README.md`.