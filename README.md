# tekworks-fastapi

FastAPI service that serves a simple KMeans clustering model. The model is trained on a small sample dataset (annual income and spending score) and the API returns the predicted cluster for a given input.

## Project structure

- backend/ - FastAPI app, training script, and saved model
- frontend/ - placeholder for UI work (currently empty)

## Setup

Create and activate a virtual environment, then install dependencies:

```bash
pip install fastapi uvicorn pandas scikit-learn joblib
```

## Train the model

Run the training script to generate model.pkl:

```bash
python backend/train_model.py
```

## Run the API

```bash
uvicorn backend.app:app --reload
```

The API will be available at http://127.0.0.1:8000.

## Predict endpoint

`POST /predict`

Example request:

```bash
curl -X POST "http://127.0.0.1:8000/predict" \
	-H "Content-Type: application/json" \
	-d "{\"annual_income\": 35, \"spending_score\": 60}"
```

Example response:

```json
{"cluster": 1}
```