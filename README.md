# ml-model-rest-api

A machine learning REST API that predicts California housing prices using a Random Forest model, served with FastAPI.

## What This Project Does

This project trains a `RandomForestRegressor` on the California Housing dataset and deploys it as a REST API endpoint. You send house feature data as a JSON request, and the API returns a predicted median house value.

---

## Project Structure

```
ml-model-rest-api/
├── train.py   # Trains the ML model and saves it as a .joblib file
├── main.py    # FastAPI app that loads the model and serves predictions
└── README.md
```

---

## Requirements

Make sure you have Python 3.8+ installed, then install the dependencies:

```bash
pip install fastapi uvicorn scikit-learn pandas joblib
```

---

## How to Run

### Step 1 — Train the Model

Run the training script first. This will train a Random Forest model on the California Housing dataset and save it as `california_housing_model.joblib`.

```bash
python train.py
```

You should see output like:
```
Starting the training script...
Dataset loaded successfully.
Data split into training and testing sets.
Training the RandomForestRegressor model...
Model training complete.
Model saved as california_housing_model.joblib. Training script finished.
```

### Step 2 — Start the API

Once the model file is saved, start the FastAPI server:

```bash
uvicorn main:app --reload
```

The API will be running at: `http://127.0.0.1:8000`

---

## Using the API

### Check the API is running

Visit `http://127.0.0.1:8000` in your browser. You should see:

```json
{"message": "Welcome to the Housing Price Prediction API!"}
```

### Make a Prediction

Send a `POST` request to `/predict` with house feature data:

```bash
curl -X POST "http://127.0.0.1:8000/predict" \
  -H "Content-Type: application/json" \
  -d '{
    "MedInc": 8.3252,
    "HouseAge": 41.0,
    "AveRooms": 6.9841,
    "AveBedrms": 1.0238,
    "Population": 322.0
  }'
```

**Response:**

```json
{"predicted_median_house_value": 4.15}
```

### Interactive API Docs

FastAPI comes with built-in interactive docs. Visit:

- Swagger UI: `http://127.0.0.1:8000/docs`
- - ReDoc: `http://127.0.0.1:8000/redoc`
 
  - ---

  ## Input Features

  | Feature | Description |
  |---|---|
  | `MedInc` | Median income in the block group |
  | `HouseAge` | Median house age in the block group |
  | `AveRooms` | Average number of rooms per household |
  | `AveBedrms` | Average number of bedrooms per household |
  | `Population` | Block group population |

  ---

  ## Tech Stack

  - **Python** — core language
  - - **scikit-learn** — RandomForestRegressor model
    - - **FastAPI** — REST API framework
      - - **Uvicorn** — ASGI server
        - - **Pandas** — data handling
          - - **Joblib** — model serialization
