# Notebooks

Notebooks for testing and demonstrating models.

## Status

Notebooks are not required at the start. As models mature, key models will move from `scripts/` into notebooks as code demonstrations.

## Conventions

- Name each notebook after the model it demonstrates, for example `<model>_demo.ipynb`.
- Make notebooks runnable on Google Colab where possible, and add a Colab link at the top of the notebook.
- Import from the repository root, as in the scripts (`from models.<model> import ...`).
- Clear outputs before committing (or keep them reasonable for demonstrative purposes), to keep the repository lean.
- Keep each notebook short and focused on one model or one demonstration.