# kube-cleaner

[English](README.md) · [Українська](README.uk.md)

Kubernetes cluster housekeeping daemon for reaping evicted pods, completed jobs and stale resources in Python

## Швидкий старт

```bash
docker build -t kube-cleaner .
docker run --rm kube-cleaner
```

```bash
pip install -r requirements.txt
pytest
```

## Ліцензія

[MIT](LICENSE)
