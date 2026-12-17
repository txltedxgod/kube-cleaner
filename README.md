# kube-cleaner

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/kube-cleaner/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/kube-cleaner/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

- **Evicted & Failed Pod Reaper:** Automatically removes pods stuck in `Evicted`, `CrashLoopBackOff` dead phases to keep nodes clean.

## Highlights

- **Focused Python codebase** — structured around `.ruff_cache/ (0.17.5, CACHEDIR.TAG)`.
- **Automated verification** — includes local checks and GitHub Actions CI.

---

## Architecture

```mermaid
flowchart LR
    CLI[Client / HTTP] --> API[FastAPI / App Entrypoint]
    API --> SVC[Core Logic & Storage]
```

## Project layout

```text
.ruff_cache/ (0.17.5, CACHEDIR.TAG)
Dockerfile
deploy/ (cronjob.yaml, rbac.yaml)
kube_cleaner/ (main.py, notifier.py, reaper.py)
pyproject.toml
requirements.txt
tests/ (test_reaper.py)
```

## Quick start

```bash
pip install -r requirements.txt && pip install -e .
python -m kube_cleaner.main --dry-run
```

### Docker

```bash
docker build -t kube-cleaner .
```

## Testing

```bash
ruff check .
pytest -v tests/
```

## License

[MIT](LICENSE)
