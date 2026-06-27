# House Price Prediction API

This project serves a trained machine learning model using FastAPI.

## Files

- app.py: FastAPI application
- house_price_model.pkl: saved machine learning model (trained with scikit-learn 1.6.1)
- requirements.txt: Python dependencies (`scikit-learn` is pinned to match the saved model)
- Dockerfile: instructions to containerize the app
- test_request.json: sample input for prediction

## Run locally

pip install -r requirements.txt
uvicorn app:app --reload

Open:
http://127.0.0.1:8000/docs

## Run with Docker

docker build -t housing-price-api .
docker run -p 8000:8000 housing-price-api

Open:
http://localhost:8000/docs
