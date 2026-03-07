# 📋 Student Instructions — Smart Food Ordering

---

## 1. Project Overview

This is a **FastAPI backend** with 4 AI-powered food ordering APIs. The basic rule-based logic is already working. **Your job**: implement the AI/ML logic and provide your trained `.pkl` model files.

| # | API | Endpoint | What It Does |
|---|-----|----------|--------------|
| 1 | Delivery Time | `POST /order/delivery-time` | Predicts delivery time in minutes |
| 2 | Menu Recommendation | `POST /menu/recommend` | Recommends a menu item based on past orders |
| 3 | Review Classification | `POST /review/fake-or-real` | Detects if a review is genuine or fake |
| 4 | Cuisine Classification | `POST /restaurant/cuisine-classifier` | Identifies cuisine type from menu items |

---

## 2. How the Project is Structured

```
student-version/
├── STUDENT_INSTRUCTIONS.md          ← You are here
├── requirements.txt                 ← Python packages needed
├── .env.example                     ← Config template (copy to .env)
│
├── app/
│   ├── main.py                      ← FastAPI entry point (starts the server)
│   ├── config.py                    ← Reads settings from .env file
│   │
│   ├── api/                         ← API route handlers (receive HTTP requests)
│   │   ├── delivery.py              ← Calls DeliveryService
│   │   ├── recommendation.py        ← Calls RecommendationService
│   │   ├── review.py                ← Calls ReviewService
│   │   └── cuisine.py               ← Calls CuisineService
│   │
│   ├── services/                    ← Service layer (connects API to model)
│   │   ├── delivery_service.py
│   │   ├── recommendation_service.py
│   │   ├── review_service.py
│   │   └── cuisine_service.py
│   │
│   ├── models/
│   │   ├── schemas.py               ← Pydantic models (defines input/output fields)
│   │   └── ml_models.py             ← ⭐ YOUR TODO STUBS ARE HERE
│   │
│   └── ml/models/                   ← Drop your .pkl files here
│
├── frontend/                        ← HTML/CSS/JS dashboard (calls the APIs)
   ├── index.html
   ├── index.css
   └── index.js
```

### How a Request Flows

```
User/Frontend → API Route → Service → ML Model Class → Returns Response
                  (api/)    (services/)  (models/ml_models.py)
```

**Example**: When someone hits `POST /order/delivery-time`:
1. `api/delivery.py` receives the request and validates input
2. `services/delivery_service.py` calls the model's predict method
3. `models/ml_models.py` → `DeliveryTimeModel.predict()` runs your AI logic (or basic fallback)
4. Response is sent back

---

## 3. Setup Instructions

### Step 1: Create a Virtual Environment

```bash
# Open terminal in the student-version folder

# Create virtual environment
python -m venv venv

# Activate it:
# On Windows (Command Prompt):
venv\Scripts\activate

# On Windows (PowerShell):
venv\Scripts\Activate.ps1

# On Mac/Linux:
source venv/bin/activate
```

> ⚠️ **Always activate your virtual environment** before running any commands below.

### Step 2: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 3: Create Your .env File

```bash
# Copy the example config
copy .env.example .env
```

The `.env` file controls whether AI models or basic logic is used:
```
USE_AI_MODELS=False    ← Keep this False until you've added your .pkl files
USE_AI_MODELS=True     ← Switch to True after adding .pkl files
```

### Step 4: Start the Server

```bash
python -m uvicorn app.main:app --reload
```

- Backend docs: http://localhost:8000/docs (test APIs here)
- Frontend dashboard: Open `frontend/index.html` in your browser

---

## 4. What You Need to Implement

### In `app/models/ml_models.py` (search for `# TODO`)

| Class | Method | What to Implement | Hint |
|-------|--------|-------------------|------|
| `DeliveryTimeModel` | `predict()` | Use `self.model.predict()` with encoded features | Linear Regression
| `DeliveryTimeModel` | `_encode_features()` | Convert strings like "Rainy" to numbers |
| `RecommendationModel` | `_ai_recommend()` | Find similar items using `self.item_embeddings` | small RNN
| `ReviewClassifierModel` | `classify()` | Use `self.vectorizer.transform()` then `self.model.predict()` | Decision tree/random forest
| `CuisineClassifierModel` | `classify()` | Use `self.vectorizer.transform()` then `self.model.predict()` | Neural Networks

Each TODO block has step-by-step hints and the exact return format expected.



## 5. .pkl File Formats

Place your trained model files in `app/ml/models/`:

| File Name | What's Inside | How It's Loaded |
|-----------|---------------|-----------------|
| `delivery_model.pkl` | Trained sklearn model (e.g., `LinearRegression`) | `self.model = pickle.load(f)` |
| `recommendation_model.pkl` | Dict: `{"embeddings": {"pizza": {"pasta": 0.8}}}` | `self.item_embeddings = data['embeddings']` |
| `review_model.pkl` | Dict: `{"model": classifier, "vectorizer": tfidf}` | `self.model = data['model']`, `self.vectorizer = data['vectorizer']` |
| `cuisine_model.pkl` | Dict: `{"model": classifier, "vectorizer": tfidf}` | `self.model = data['model']`, `self.vectorizer = data['vectorizer']` |

---

## 6. ⚠️ Using a Different Dataset? Read This!

If your dataset has **different features** (e.g., different columns, different categories), you'll need to update **multiple files** — not just `ml_models.py`. Here's exactly what to change:

### File-by-File Change Guide

| File | What to Update | Why |
|------|---------------|-----|
| `app/models/schemas.py` | Add/remove/rename fields in the Pydantic request/response models. Update the `Enum` classes if your categories are different (e.g., different weather types, cuisine types). | This defines what the API accepts and returns. If your dataset has different columns, these must match. |
| `app/models/ml_models.py` | Update `_encode_features()` to match your new features. Update the basic fallback logic if needed. Update keyword lists in `CuisineClassifierModel.KEYWORDS`. | Your model expects specific features — this is where you map them. |
| `app/services/*.py` | Update which fields from the request are passed to the model. | Services connect the schema fields to the model's parameters. |
| `app/api/*.py` | Update the docstrings/examples in the API endpoints. | So the `/docs` page shows correct examples. |
| `frontend/index.html` | Update form fields (add/remove dropdowns, inputs). Update `<option>` values if your categories changed. | The form must match your API's expected input. |
| `frontend/index.js` | Update the `data` object in each form submit handler to send the correct field names. Update how results are displayed. | Must send the right field names that match your schema. |

### Example: If Your Delivery Dataset Uses Different Features

Say your dataset has `order_size` instead of `vehicle_type`:

1. **`schemas.py`** — Remove `vehicle_type: VehicleType` field, add `order_size: int`
2. **`ml_models.py`** — Update `predict()` and `_encode_features()` parameters
3. **`delivery_service.py`** — Change `vehicle_type=request.vehicle_type` to `order_size=request.order_size`
4. **`api/delivery.py`** — Update the docstring example
5. **`frontend/index.html`** — Replace the Vehicle Type dropdown with an Order Size input
6. **`frontend/index.js`** — Change `vehicle_type: ...` to `order_size: ...` in the data object

### Example: If Your Cuisine Dataset Has Different Categories

Say your dataset has `Thai` and `Japanese` instead of `Mexican` and `Italian`:

1. **`schemas.py`** — Update `CuisineType` enum: replace `MEXICAN = "Mexican"` with `THAI = "Thai"`, etc.
2. **`ml_models.py`** — Update `CuisineClassifierModel.KEYWORDS` dict with Thai/Japanese keywords
3. **`frontend/index.js`** — Update the `flagEmoji` mapping to include new cuisine flags

---

## 7. Testing Your Implementation

### Quick Test (use the interactive docs)

1. Start server: `python -m uvicorn app.main:app --reload`
2. Open http://localhost:8000/docs
3. Click any endpoint → "Try it out" → Send request
4. Check response: `"model_used": "basic"` (before) → `"model_used": "ai"` (after your implementation)

### Test with Frontend

1. Start the backend server (step above)
2. Open `frontend/index.html` in your browser
3. Fill in the forms and submit — results appear live

### Test with PowerShell

```powershell
# Delivery Time
Invoke-RestMethod -Uri "http://localhost:8000/order/delivery-time" -Method POST -ContentType "application/json" -Body '{"distance_km": 5.5, "weather": "Rainy", "traffic_level": "Medium", "time_of_day": "Evening", "vehicle_type": "Scooter", "preparation_time_min": 15, "courier_experience_yrs": 2.5}'

# Menu Recommendation
Invoke-RestMethod -Uri "http://localhost:8000/menu/recommend" -Method POST -ContentType "application/json" -Body '{"past_orders": ["pizza", "burger", "pizza"]}'

# Review Classification
Invoke-RestMethod -Uri "http://localhost:8000/review/fake-or-real" -Method POST -ContentType "application/json" -Body '{"rating": 4.5, "review_text": "Amazing food! Quick delivery."}'

# Cuisine Classification
Invoke-RestMethod -Uri "http://localhost:8000/restaurant/cuisine-classifier" -Method POST -ContentType "application/json" -Body '{"menu_items": ["paneer tikka", "naan", "biryani"]}'
```

---

## 8. Common Errors & Fixes

| Error | Cause | Fix |
|-------|-------|-----|
| `ModuleNotFoundError` | Virtual environment not activated or packages not installed | Run `venv\Scripts\activate` then `pip install -r requirements.txt` |
| `Server error 422` | Request body doesn't match schema | Check field names and types in `schemas.py` match what you're sending |
| `"model_used": "basic"` even with `USE_AI_MODELS=True` | `.pkl` file missing or wrong format | Check file exists in `app/ml/models/` with correct name |
| `Cannot reach server` on frontend | Server not running | Start server first with `python -m uvicorn app.main:app --reload` |
| `.env` changes not working | Server didn't restart | Stop server (Ctrl+C) and start again |

---

## 9. Summary Checklist

- [ ] Create virtual environment and install dependencies
- [ ] Copy `.env.example` to `.env`
- [ ] Run server and test basic logic works
- [ ] Implement TODO stubs in `app/models/ml_models.py`
- [ ] Train models and place `.pkl` files in `app/ml/models/`
- [ ] Set `USE_AI_MODELS=True` in `.env`
- [ ] Restart server and verify `"model_used": "ai"` in responses
- [ ] If using different dataset: update schemas, services, API docs, and frontend
