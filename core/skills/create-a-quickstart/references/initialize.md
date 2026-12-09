# Initialize a Quickstart

- Initialize Git on `main`. Include an MIT `LICENSE`, a Quickstart `README.md` with catalog tags, and a root `Makefile` for formatting, tests, and OpenShift install, verification, and removal.
- Use a Python `uv` project with `pyproject.toml`, `uv.lock`, `.python-version`, `src/<package>/`, and `tests/`. Configure Ruff in `pyproject.toml` and expose formatting and lint checks through the Makefile.
- Put the OpenShift Helm chart under `deploy/helm/`. Set the project slug and maintainer in `Chart.yaml`. Pin the dependencies the project needs from the [Quickstart Helm repository](https://rh-ai-quickstart.github.io/ai-architecture-charts) and other upstream chart repositories as needed. Track the resulting `Chart.lock` in Git when the chart has dependencies.
