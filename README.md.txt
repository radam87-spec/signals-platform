# Crypto Signals Platform

## Features

- Real-time crypto signals (TA + ML ensemble)
- Multi-exchange data ingestion
- Sentiment and on-chain analytics
- REST API (FastAPI)
- User authentication (extensible)
- SQLAlchemy ORM models
- Extensible ML and advanced analytics

## Getting Started

1. Install requirements:  
   `pip install -r requirements.txt`
2. Run API server:  
   `uvicorn api.main:app --reload`
3. Extend modules for more data sources, ML models, and production features!

## Folder Structure

- `api/`: REST API endpoints
- `data/`: Data ingestion (exchanges, sentiment, on-chain)
- `signals/`: Signal generation (TA & ML)
- `ml/`: Machine learning models
- `models/`: Database models
- `auth/`: User authentication
- `utils/`: Utilities