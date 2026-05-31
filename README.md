
# Weather ML Full Deployment Project

## Run backend
cd backend
uvicorn main:app --reload

## Run frontend
cd frontend
streamlit run app.py

## Train model
cd training
python train_model.py
