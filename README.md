# AI381 Churn Prediction Service

![CI](https://github.com/kareemdag-uni/ai381-churn-service/actions/workflows/ci.yml/badge.svg?branch=main)

A churn prediction model served as a tested FastAPI service in a Docker container,
built, scanned with Trivy and pushed to GHCR by GitHub Actions on every merge to main.

## Run it (one command)

```bash
docker run -p 8000:8000 ghcr.io/kareemdag-uni/ai381-churn-service:YOUR_COMMIT_SHA
```

Then:

```bash
curl localhost:8000/health
curl -X POST localhost:8000/predict -H "Content-Type: application/json" \
  -d '{"tenure_months": 5, "monthly_charges": 89.9, "contract": "month-to-month", "internet_service": "fiber", "support_calls": 3}'
```

## Develop locally

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements-dev.txt
python -m src.train.train
python -m pytest -v
```

## Image digest

`ghcr.io/kareemdag-uni/ai381-churn-service@sha256:YOUR_IMAGE_DIGEST`
