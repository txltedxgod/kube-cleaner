# kube-cleaner

[English](README.md) · [Українська](README.uk.md)

Утиліта та Kubernetes CronJob на **Python** для очищення кластера від `Evicted`, `Succeeded` і `Failed` подів та завершених BatchV1 Job із підтримкою `--dry-run`, фільтрації за віком та Slack-сповіщень через webhook.

---

## Швидкий старт

```bash
pip install -r requirements.txt
pip install -e .
python -m kube_cleaner.main --dry-run
```

### Kubernetes

```bash
kubectl apply -f deploy/rbac.yaml
kubectl apply -f deploy/cronjob.yaml
```

## Тестування та лінтинг

```bash
pip install -r requirements.txt pytest ruff
ruff check kube_cleaner tests
pytest -v
```

## Ліцензія

[MIT](LICENSE)
