# Contributing

This repository serves two ATOM research projects: Natural Building Blocks and Principled Hierarchies. This document sets out how we work in it. Please read it before your first push.

## 1. Branches

- Push to `dev` or to your own feature branch. **Do not push to `main`.**
- The maintainer (Andrew) consolidates work into `main` as agreed by the group.
- Pull `dev` before you start work, and keep commits focused with clear messages.

## 2. Folder ownership

To avoid merge and logical conflicts, **isolate your work in your own subfolders and do not edit files that belong to someone else.**

| Kind of work | Location |
|---|---|
| Models | `models/<your_model>/` |
| Environments and wrappers | `environments/<environment>/<your_helpers>/` |
| Simulation scripts | `scripts/<your_script_folder>/` |

- Copy `models/_template/` and `scripts/_template/` to start a new folder.
- If you need to change shared files (`README.md`, `CONTRIBUTING.md`, `requirements.txt`, `.gitignore`, `references.bib`, `environments/README.md`), raise it with the group first.
- Add new environments to `environments/README.md`.

## 3. Model documentation

Each `models/<model>/README.md` must contain:

- Description of the model.
- How to use the model, with details of the inference and learning algorithms.
- How parameters are structured.
- Statement of relevance to the project, for example whether it is an existing published model.
- Relevant literature and its relation to `references.bib`.
- Environments and tasks tested, with the full file paths of the scripts, helpers and visualizations involved.
- A brief summary of results.

## 4. AI use policy

- **AI services must not push to the repository directly.** All commits are made by a contributor.
- If you use AI tools, note it in the relevant `models/<model>/` folder. Add an `AGENTS.md` (or similar file) there if reasonable.
- AI use does not replace understanding. You must be able to explain, test and take responsibility for everything you submit.
- Do not submit unreviewed, untested or unclear AI output ("AI slop"). Code must be tested and clearly written.

## 5. Quality expectations

- Code should run from the repository root, and your README should say how.
- Report results at a minimum as success or failure, with code execution time and the hardware used. Also report what is incomplete and any open questions.
- Record any prior knowledge or task information given to an agent, since this must be documented.
- Tests are welcome. A `tests/` folder will be added as the code stabilises.

## 6. Licensing

The repository is MIT licensed. **Do not copy code from any library that lacks a compatible open-source license.** Doing so risks legal problems at worst, and at best forces us to change our own license away from permissive open source.

Examples from the group's current discussion:

| Source | Status |
|---|---|
| pymdp | MIT. Reuse is permitted with attribution. |
| SPM | GPL. It is open source but requires reuse to remain GPL, so we cannot incorporate its code. |
| VERSES AI's AXIOM | Restricted to academic use, which conflicts with our open-source aim. Reading the paper is fine. Do not copy its code. |
| Creative Commons licenses | Not necessarily applicable to software. Check before reusing. |

If you are unsure about a source's license, ask before including any of its code. Reading a paper and reimplementing the idea independently is acceptable. Credit sources in your model README and in `references.bib`.

## 7. Dependencies and environments

- Use a virtual environment and install from `requirements.txt` (see the root `README.md`).
- Discuss additions to `requirements.txt` with the group, since the library set is still being agreed.
- Record any extra hardware or library needs for your model in its README.

## 8. Repository size and visualizations

- Keep the repository lean. Do not commit large files, checkpoints or experiment outputs (see `.gitignore`).
- `visualizations/` is ignored by git except its README. Only finalized or important interim figures are pushed. If you want a specific visualization pushed, tell Andrew, who will add it.
- Clear notebook outputs before committing.

## 9. Questions

Raise questions or issues on the project Slack, or contact the maintainer.
