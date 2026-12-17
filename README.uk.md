# kube-cleaner

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/kube-cleaner/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/kube-cleaner/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

Утиліта та Kubernetes CronJob на **Python** для очищення кластера від `Evicted`, `Succeeded` і `Failed` подів та завершених BatchV1 Job із підтримкою `--dry-run`, фільтрації за віком та Slack-сповіщень через webhook.

## Ключові особливості

- **Чітка структура на Python** — основні компоненти зосереджені в `.ruff_cache/ (0.17.5, CACHEDIR.TAG)`.
- **Автоматична перевірка** — локальні тести та GitHub Actions CI.

---

## Архітектура

```mermaid
flowchart LR
    CLI[Клієнт / HTTP] --> API[FastAPI / Точка входу]
    API --> SVC[Основна логіка та сховище]
```

## Структура проєкту

```text
.ruff_cache/ (0.17.5, CACHEDIR.TAG)
Dockerfile
deploy/ (cronjob.yaml, rbac.yaml)
kube_cleaner/ (main.py, notifier.py, reaper.py)
pyproject.toml
requirements.txt
tests/ (test_reaper.py)
```

## Швидкий старт

```bash
pip install -r requirements.txt && pip install -e .
python -m kube_cleaner.main --dry-run
```

### Docker

```bash
docker build -t kube-cleaner .
```

## Тестування

```bash
ruff check .
pytest -v tests/
```

## Ліцензія

[MIT](LICENSE)
