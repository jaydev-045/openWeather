# OpenWeather Application - Complete Workflow Guide

## 🎯 Project Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                     FRONTEND (React + Vite)                     │
│  - Dashboard, Search, Chat UI, Notifications, Auth Forms        │
└──────────────────────────────┬──────────────────────────────────┘
                               │ REST API + WebSocket
┌──────────────────────────────▼──────────────────────────────────┐
│                    BACKEND (Python + FastAPI)                   │
│  ┌──────────────────┬─────────────────┬──────────────────────┐  │
│  │ API Routes       │ Real-time Chat  │ Notification System  │  │
│  │ - Auth           │ - Socket.IO     │ - Push Alerts        │  │
│  │ - Weather        │ - Room Mgmt     │ - Preferences        │  │
│  │ - User Profile   │ - Message Log   │                      │  │
│  └──────────────────┴─────────────────┴──────────────────────┘  │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │           ML/LLM Services Layer                          │   │
│  │  ┌────────────────┬──────────────┬──────────────────┐   │   │
│  │  │ Weather        │ NLP Chat     │ Predictive       │   │   │
│  │  │ Forecasting    │ - Sentiment  │ Analytics        │   │   │
│  │  │ (ARIMA, LSTM)  │ - Intent     │ - Trend Analysis │   │   │
│  │  │                │ - LLM Response│ - Anomalies      │   │   │
│  │  │                │ (GPT/Llama)  │                  │   │   │
│  │  └────────────────┴──────────────┴──────────────────┘   │   │
│  └──────────────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │    External Service Integration                          │   │
│  │  - OpenWeatherMap API - Weather Data Collection          │   │
│  └──────────────────────────────────────────────────────────┘   │
└──────────────────────────┬───────────────────────────────────────┘
                           │
┌──────────────────────────▼───────────────────────────────────────┐
│              Database Layer (PostgreSQL + Redis)                 │
│  ┌────────────────────┬──────────────┬──────────────────────┐   │
│  │ PostgreSQL (SQL)   │ Redis Cache  │ Time-Series DB       │   │
│  │ - Users            │ - Sessions   │ - Weather History    │   │
│  │ - Chat History     │ - Chat Queue │ - Metrics            │   │
│  │ - Preferences      │ - Rate Limit │                      │   │
│  │ - Locations        │              │                      │   │
│  │ - Notifications    │              │                      │   │
│  └────────────────────┴──────────────┴──────────────────────┘   │
└──────────────────────────────────────────────────────────────────┘
```

---

## 📊 Tech Stack (Updated)

### Frontend
- **React 18** (Vite)
- **TypeScript**
- **Tailwind CSS** + Material UI
- **Socket.IO Client**
- **Zustand** (State Management)

### Backend
- **Python 3.10+**
- **FastAPI** (Web Framework)
- **Uvicorn** (ASGI Server)
- **SQLAlchemy** (ORM)
- **Pydantic** (Data Validation)

### Database
- **PostgreSQL** (Primary - Users, Chat, Preferences)
- **Redis** (Cache, Sessions, Real-time Data)
- **InfluxDB/TimescaleDB** (Time-Series Weather Data)

### ML/LLM Services
- **Scikit-learn** (Data Processing, Anomaly Detection)
- **TensorFlow/PyTorch** (Weather Forecasting - LSTM/ARIMA)
- **LangChain** (LLM Orchestration - OpenAI/Llama 2)
- **Transformers** (NLP - Sentiment, Intent Detection)
- **Prophet** (Time-Series Forecasting)

### Real-time & Cache
- **Socket.IO + Python-SocketIO**
- **Celery** (Async Tasks)
- **Redis** (Message Broker, Cache)

### DevOps & Deployment
- **Docker & Docker Compose**
- **GitHub Actions** (CI/CD)
- **PostgreSQL Atlas** (Managed Database)

---

## 🔄 Complete Development Workflow

### Phase 1: Project Setup & Infrastructure
**Duration: 2-3 days**

#### 1.1 Repository Structure
```
openWeather/
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── store/
│   │   └── utils/
│   ├── package.json
│   └── vite.config.ts
│
├── backend/
│   ├── app/
│   │   ├── api/
│   │   │   ├── auth.py
│   │   │   ├── weather.py
│   │   │   ├── user.py
│   │   │   └── chat.py
│   │   ├── models/
│   │   │   ├── user.py
│   │   │   ├── chat.py
│   │   │   └── notification.py
│   │   ├── schemas/
│   │   ├── services/
│   │   │   ├── weather_service.py
│   │   │   ├── auth_service.py
│   │   │   ├── notification_service.py
│   │   │   └── chat_service.py
│   │   ├── ml/
│   │   │   ├── weather_forecaster.py
│   │   │   ├── nlp_processor.py
│   │   │   ├── anomaly_detector.py
│   │   │   └── models/
│   │   │       ├── weather_lstm.pkl
│   │   │       └── sentiment_model.pkl
│   │   ├── websocket/
│   │   │   ├── manager.py
│   │   │   └── handlers.py
│   │   ├── celery_app.py
│   │   ├── database.py
│   │   └── main.py
│   ├── requirements.txt
│   ├── .env.example
│   └── Dockerfile
│
├── ml_models/
│   ├── training/
│   │   ├── weather_forecast_training.py
│   │   ├── sentiment_model_training.py
│   │   └── datasets/
│   ├── evaluation/
│   │   └── model_metrics.py
│   └── notebooks/
│       └── exploratory_analysis.ipynb
│
├── docker-compose.yml
├── README.md
└── WORKFLOW.md (this file)
```

#### 1.2 Environment Configuration
```bash
# Backend - Create .env.example
FASTAPI_ENV=development
DATABASE_URL=postgresql://user:password@localhost/openweather
REDIS_URL=redis://localhost:6379/0
JWT_SECRET_KEY=your_secret_key_here
JWT_ALGORITHM=HS256
JWT_EXPIRATION_HOURS=24

# Weather API
OPENWEATHERMAP_API_KEY=your_api_key_here

# LLM Services
OPENAI_API_KEY=your_openai_key_here
HUGGINGFACE_API_KEY=your_hf_key_here

# Socket.IO
SOCKET_IO_SECRET=your_socket_secret_here

# Celery
CELERY_BROKER_URL=redis://localhost:6379/0
CELERY_RESULT_BACKEND=redis://localhost:6379/0

# Email/Notifications
SMTP_SERVER=smtp.gmail.com
SMTP_PORT=587
SMTP_EMAIL=your_email@gmail.com
SMTP_PASSWORD=your_app_password
```

---

### Phase 2: Database Design & ORM Setup
**Duration: 2-3 days**

#### 2.1 Database Schema

```sql
-- Users Table
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,
    username VARCHAR(100) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    first_name VARCHAR(100),
    last_name VARCHAR(100),
    avatar_url TEXT,
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_login TIMESTAMP,
    preferences JSONB DEFAULT '{}'
);

-- User Locations (Favorites)
CREATE TABLE user_locations (
    id SERIAL PRIMARY KEY,
    user_id INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    city_name VARCHAR(100) NOT NULL,
    latitude DECIMAL(10, 8),
    longitude DECIMAL(11, 8),
    country VARCHAR(50),
    is_favorite BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Chat Messages
CREATE TABLE chat_messages (
    id SERIAL PRIMARY KEY,
    room_id VARCHAR(100) NOT NULL,
    user_id INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    message TEXT NOT NULL,
    sentiment_score FLOAT,
    intent_type VARCHAR(50),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Chat Rooms (Location-based)
CREATE TABLE chat_rooms (
    id SERIAL PRIMARY KEY,
    room_id VARCHAR(100) UNIQUE NOT NULL,
    city_name VARCHAR(100) NOT NULL,
    country VARCHAR(50),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    active_users INTEGER DEFAULT 0
);

-- Weather Data (Time-Series)
CREATE TABLE weather_data (
    id SERIAL PRIMARY KEY,
    location_id INTEGER NOT NULL REFERENCES user_locations(id),
    temperature FLOAT,
    feels_like FLOAT,
    humidity INTEGER,
    pressure INTEGER,
    wind_speed FLOAT,
    wind_deg INTEGER,
    weather_condition VARCHAR(50),
    description TEXT,
    precipitation FLOAT,
    forecast_type VARCHAR(20), -- 'current', 'hourly', 'daily'
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_location_timestamp (location_id, timestamp)
);

-- Notifications
CREATE TABLE notifications (
    id SERIAL PRIMARY KEY,
    user_id INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    type VARCHAR(50),
    title VARCHAR(200),
    message TEXT,
    data JSONB,
    is_read BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Notification Preferences
CREATE TABLE notification_preferences (
    id SERIAL PRIMARY KEY,
    user_id INTEGER NOT NULL UNIQUE REFERENCES users(id) ON DELETE CASCADE,
    rain_alert BOOLEAN DEFAULT TRUE,
    storm_alert BOOLEAN DEFAULT TRUE,
    extreme_temp_alert BOOLEAN DEFAULT TRUE,
    extreme_temp_threshold FLOAT DEFAULT 35,
    wind_alert BOOLEAN DEFAULT TRUE,
    wind_threshold FLOAT DEFAULT 50,
    preferred_channels JSONB DEFAULT '["push", "email"]',
    quiet_hours_start TIME,
    quiet_hours_end TIME
);

-- Anomalies Detection Log
CREATE TABLE anomalies (
    id SERIAL PRIMARY KEY,
    location_id INTEGER NOT NULL REFERENCES user_locations(id),
    anomaly_type VARCHAR(50),
    severity VARCHAR(20), -- 'low', 'medium', 'high'
    detected_value FLOAT,
    expected_range_min FLOAT,
    expected_range_max FLOAT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- ML Model Performance Metrics
CREATE TABLE model_metrics (
    id SERIAL PRIMARY KEY,
    model_name VARCHAR(100),
    metric_type VARCHAR(50), -- 'accuracy', 'rmse', 'mae'
    metric_value FLOAT,
    data_points INTEGER,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

#### 2.2 SQLAlchemy Models
```python
# app/models/user.py
from sqlalchemy import Column, Integer, String, Boolean, DateTime, JSON, Text
from sqlalchemy.orm import relationship
from app.database import Base
from datetime import datetime

class User(Base):
    __tablename__ = "users"
    
    id = Column(Integer, primary_key=True, index=True)
    email = Column(String(255), unique=True, index=True, nullable=False)
    username = Column(String(100), unique=True, index=True, nullable=False)
    password_hash = Column(String(255), nullable=False)
    first_name = Column(String(100))
    last_name = Column(String(100))
    avatar_url = Column(Text)
    is_active = Column(Boolean, default=True)
    created_at = Column(DateTime, default=datetime.utcnow)
    updated_at = Column(DateTime, default=datetime.utcnow, onupdate=datetime.utcnow)
    last_login = Column(DateTime)
    preferences = Column(JSON, default={})
    
    # Relationships
    locations = relationship("UserLocation", back_populates="user", cascade="all, delete-orphan")
    messages = relationship("ChatMessage", back_populates="user", cascade="all, delete-orphan")
    notifications = relationship("Notification", back_populates="user", cascade="all, delete-orphan")
    notification_preferences = relationship("NotificationPreference", back_populates="user", uselist=False)
```

---

### Phase 3: Backend API Development
**Duration: 3-4 days**

#### 3.1 FastAPI Project Setup

```python
# app/main.py
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from fastapi_socketio import SocketManager
from app.api import auth, weather, user, chat
from app.database import engine, Base
from app.celery_app import celery_app

# Create tables
Base.metadata.create_all(bind=engine)

app = FastAPI(
    title="OpenWeather API",
    description="Real-time weather with chat and LLM integration",
    version="1.0.0"
)

# CORS Configuration
app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:3000", "https://yourdomain.com"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

# Socket.IO Setup
sio = SocketManager(app=app, cors_allowed_origins="*", async_mode='asgi')

# Include Routers
app.include_router(auth.router, prefix="/api/auth", tags=["Authentication"])
app.include_router(weather.router, prefix="/api/weather", tags=["Weather"])
app.include_router(user.router, prefix="/api/user", tags=["User"])
app.include_router(chat.router, prefix="/api/chat", tags=["Chat"])

@app.get("/")
async def root():
    return {"message": "OpenWeather API v1.0"}

@app.get("/health")
async def health_check():
    return {"status": "healthy"}

if __name__ == "__main__":
    import uvicorn
    uvicorn.run(app, host="0.0.0.0", port=8000)
```

#### 3.2 Authentication Service

```python
# app/services/auth_service.py
from datetime import datetime, timedelta
from typing import Optional
from jose import JWTError, jwt
from passlib.context import CryptContext
from sqlalchemy.orm import Session
from app.models.user import User
from app.schemas.user import UserCreate, UserResponse
import os

pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")
SECRET_KEY = os.getenv("JWT_SECRET_KEY")
ALGORITHM = os.getenv("JWT_ALGORITHM", "HS256")
ACCESS_TOKEN_EXPIRE_HOURS = int(os.getenv("JWT_EXPIRATION_HOURS", 24))

class AuthService:
    @staticmethod
    def hash_password(password: str) -> str:
        return pwd_context.hash(password)
    
    @staticmethod
    def verify_password(plain_password: str, hashed_password: str) -> bool:
        return pwd_context.verify(plain_password, hashed_password)
    
    @staticmethod
    def create_access_token(data: dict, expires_delta: Optional[timedelta] = None) -> str:
        to_encode = data.copy()
        if expires_delta:
            expire = datetime.utcnow() + expires_delta
        else:
            expire = datetime.utcnow() + timedelta(hours=ACCESS_TOKEN_EXPIRE_HOURS)
        
        to_encode.update({"exp": expire})
        encoded_jwt = jwt.encode(to_encode, SECRET_KEY, algorithm=ALGORITHM)
        return encoded_jwt
    
    @staticmethod
    def verify_token(token: str) -> dict:
        try:
            payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
            return payload
        except JWTError:
            return None
    
    @staticmethod
    def register_user(db: Session, user_data: UserCreate) -> User:
        hashed_password = AuthService.hash_password(user_data.password)
        db_user = User(
            email=user_data.email,
            username=user_data.username,
            password_hash=hashed_password
        )
        db.add(db_user)
        db.commit()
        db.refresh(db_user)
        return db_user
    
    @staticmethod
    def authenticate_user(db: Session, email: str, password: str) -> Optional[User]:
        user = db.query(User).filter(User.email == email).first()
        if not user or not AuthService.verify_password(password, user.password_hash):
            return None
        user.last_login = datetime.utcnow()
        db.commit()
        return user
```

#### 3.3 Weather API Integration

```python
# app/services/weather_service.py
import aiohttp
import os
from typing import Dict, List
from datetime import datetime
from app.models.weather import WeatherData
from sqlalchemy.orm import Session

class WeatherService:
    BASE_URL = "https://api.openweathermap.org/data/2.5"
    API_KEY = os.getenv("OPENWEATHERMAP_API_KEY")
    
    @staticmethod
    async def get_current_weather(latitude: float, longitude: float) -> Dict:
        """Fetch current weather data from OpenWeatherMap API"""
        url = f"{WeatherService.BASE_URL}/weather"
        params = {
            "lat": latitude,
            "lon": longitude,
            "appid": WeatherService.API_KEY,
            "units": "metric"
        }
        
        async with aiohttp.ClientSession() as session:
            async with session.get(url, params=params) as response:
                if response.status == 200:
                    data = await response.json()
                    return {
                        "temperature": data["main"]["temp"],
                        "feels_like": data["main"]["feels_like"],
                        "humidity": data["main"]["humidity"],
                        "pressure": data["main"]["pressure"],
                        "wind_speed": data["wind"]["speed"],
                        "wind_deg": data["wind"].get("deg", 0),
                        "weather_condition": data["weather"][0]["main"],
                        "description": data["weather"][0]["description"],
                        "precipitation": data.get("rain", {}).get("1h", 0)
                    }
        return None
    
    @staticmethod
    async def get_forecast(latitude: float, longitude: float, forecast_type: str = "5day") -> List[Dict]:
        """Fetch weather forecast (5-day or hourly)"""
        if forecast_type == "hourly":
            url = f"{WeatherService.BASE_URL}/forecast/hourly"
        else:
            url = f"{WeatherService.BASE_URL}/forecast"
        
        params = {
            "lat": latitude,
            "lon": longitude,
            "appid": WeatherService.API_KEY,
            "units": "metric"
        }
        
        async with aiohttp.ClientSession() as session:
            async with session.get(url, params=params) as response:
                if response.status == 200:
                    data = await response.json()
                    return WeatherService._parse_forecast(data["list"])
        return []
    
    @staticmethod
    def _parse_forecast(forecast_list: List) -> List[Dict]:
        """Parse forecast data into standardized format"""
        parsed = []
        for item in forecast_list:
            parsed.append({
                "timestamp": datetime.fromtimestamp(item["dt"]),
                "temperature": item["main"]["temp"],
                "humidity": item["main"]["humidity"],
                "weather_condition": item["weather"][0]["main"],
                "description": item["weather"][0]["description"],
                "wind_speed": item["wind"]["speed"],
                "precipitation": item.get("rain", {}).get("3h", 0)
            })
        return parsed
    
    @staticmethod
    def save_weather_data(db: Session, location_id: int, weather_data: Dict, forecast_type: str = "current"):
        """Save weather data to database"""
        db_weather = WeatherData(
            location_id=location_id,
            **weather_data,
            forecast_type=forecast_type
        )
        db.add(db_weather)
        db.commit()
        return db_weather
```

---

### Phase 4: ML/LLM Integration
**Duration: 4-5 days**

#### 4.1 Weather Forecasting Model (LSTM)

```python
# app/ml/weather_forecaster.py
import numpy as np
import pandas as pd
from sklearn.preprocessing import MinMaxScaler
from tensorflow.keras.models import Sequential, load_model
from tensorflow.keras.layers import LSTM, Dense, Dropout
from tensorflow.keras.optimizers import Adam
from typing import Tuple, List
import joblib
import os

class WeatherForecaster:
    def __init__(self, model_path: str = "app/ml/models/weather_lstm.h5"):
        self.model_path = model_path
        self.scaler = MinMaxScaler(feature_range=(0, 1))
        self.lookback = 24  # Use 24 hours to predict next hour
        self.model = None
        
        if os.path.exists(model_path):
            self.load_model()
    
    def prepare_data(self, weather_history: pd.DataFrame) -> Tuple[np.ndarray, np.ndarray]:
        """Prepare data for LSTM model"""
        data = weather_history[['temperature', 'humidity', 'wind_speed', 'pressure']].values
        scaled_data = self.scaler.fit_transform(data)
        
        X, y = [], []
        for i in range(len(scaled_data) - self.lookback):
            X.append(scaled_data[i:i + self.lookback])
            y.append(scaled_data[i + self.lookback, 0])  # Predict temperature
        
        return np.array(X), np.array(y)
    
    def build_model(self, input_shape: Tuple):
        """Build LSTM model architecture"""
        self.model = Sequential([
            LSTM(50, activation='relu', input_shape=input_shape, return_sequences=True),
            Dropout(0.2),
            LSTM(50, activation='relu', return_sequences=False),
            Dropout(0.2),
            Dense(25, activation='relu'),
            Dense(1)
        ])
        self.model.compile(optimizer=Adam(learning_rate=0.001), loss='mse')
    
    def train(self, X_train: np.ndarray, y_train: np.ndarray, epochs: int = 50, batch_size: int = 32):
        """Train the model"""
        self.model.fit(X_train, y_train, epochs=epochs, batch_size=batch_size, validation_split=0.2)
        self.model.save(self.model_path)
    
    def predict(self, recent_data: np.ndarray) -> float:
        """Predict next hour temperature"""
        if self.model is None:
            self.load_model()
        
        scaled_data = self.scaler.transform(recent_data)
        prediction = self.model.predict(scaled_data.reshape(1, -1, scaled_data.shape[1]))
        return self.scaler.inverse_transform(np.array([[prediction[0][0], 0, 0, 0]]))[0][0]
    
    def load_model(self):
        """Load pre-trained model"""
        self.model = load_model(self.model_path)
```

#### 4.2 Anomaly Detection

```python
# app/ml/anomaly_detector.py
import numpy as np
from sklearn.ensemble import IsolationForest
from sklearn.preprocessing import StandardScaler
from typing import List, Dict
import pandas as pd

class AnomalyDetector:
    def __init__(self, contamination: float = 0.05):
        self.contamination = contamination
        self.model = IsolationForest(contamination=contamination, random_state=42)
        self.scaler = StandardScaler()
    
    def train(self, weather_data: List[Dict]):
        """Train anomaly detection model"""
        df = pd.DataFrame(weather_data)
        features = df[['temperature', 'humidity', 'wind_speed', 'pressure']].values
        
        scaled_features = self.scaler.fit_transform(features)
        self.model.fit(scaled_features)
    
    def detect_anomalies(self, weather_data: List[Dict]) -> List[Dict]:
        """Detect anomalies in weather data"""
        df = pd.DataFrame(weather_data)
        features = df[['temperature', 'humidity', 'wind_speed', 'pressure']].values
        
        scaled_features = self.scaler.transform(features)
        predictions = self.model.predict(scaled_features)
        
        anomalies = []
        for i, pred in enumerate(predictions):
            if pred == -1:  # Anomaly detected
                anomalies.append({
                    "timestamp": df.iloc[i]['timestamp'],
                    "data": weather_data[i],
                    "anomaly_score": self.model.score_samples(scaled_features[i].reshape(1, -1))[0]
                })
        
        return anomalies
    
    def get_expected_range(self, feature: str, window_size: int = 30) -> Tuple[float, float]:
        """Get expected range for a weather feature"""
        # This would be calculated from training data
        pass
```

#### 4.3 NLP for Chat Intelligence

```python
# app/ml/nlp_processor.py
from transformers import pipeline
from typing import Dict
import re

class NLPProcessor:
    def __init__(self):
        # Initialize transformers
        self.sentiment_analyzer = pipeline("sentiment-analysis", model="distilbert-base-uncased-finetuned-sst-2-english")
        self.zero_shot_classifier = pipeline("zero-shot-classification", model="facebook/bart-large-mnli")
        
    def analyze_sentiment(self, text: str) -> Dict:
        """Analyze sentiment of chat message"""
        result = self.sentiment_analyzer(text)[0]
        return {
            "label": result["label"].lower(),
            "score": float(result["score"])
        }
    
    def detect_intent(self, text: str) -> str:
        """Detect user intent in message"""
        candidate_labels = [
            "weather_query",
            "general_discussion",
            "alert_notification",
            "location_recommendation",
            "forecast_request"
        ]
        
        result = self.zero_shot_classifier(text, candidate_labels)
        return result["labels"][0]
    
    def extract_location(self, text: str) -> str:
        """Extract location mentions from text"""
        # Simple regex-based extraction (can be enhanced with NER)
        cities = ["london", "new york", "paris", "tokyo", "sydney", "toronto"]
        for city in cities:
            if city.lower() in text.lower():
                return city
        return None
    
    def generate_weather_insight(self, weather_data: Dict, history: List[Dict]) -> str:
        """Generate natural language weather insights using LLM"""
        # This will be implemented with LangChain + OpenAI/Llama
        pass
```

#### 4.4 LLM Integration with LangChain

```python
# app/ml/llm_weather_expert.py
from langchain.llms import OpenAI, HuggingFaceHub
from langchain.prompts import PromptTemplate
from langchain.chains import LLMChain
from langchain.memory import ConversationBufferMemory
import os

class WeatherLLMExpert:
    def __init__(self, model_type: str = "openai"):
        self.model_type = model_type
        
        if model_type == "openai":
            self.llm = OpenAI(
                api_key=os.getenv("OPENAI_API_KEY"),
                temperature=0.7,
                model_name="gpt-3.5-turbo"
            )
        else:
            self.llm = HuggingFaceHub(
                repo_id="meta-llama/Llama-2-7b-chat-hf",
                huggingfacehub_api_token=os.getenv("HUGGINGFACE_API_KEY")
            )
        
        self.memory = ConversationBufferMemory()
        
    def create_weather_chain(self):
        """Create a weather expert conversation chain"""
        template = """You are an expert weather analyst. Based on the provided weather data, provide insights and recommendations.

Current Weather Data:
{weather_data}

Weather History:
{history}

User Question: {question}

Provide a helpful, concise response:"""
        
        prompt = PromptTemplate(
            input_variables=["weather_data", "history", "question"],
            template=template
        )
        
        chain = LLMChain(llm=self.llm, prompt=prompt, memory=self.memory)
        return chain
    
    async def generate_weather_response(self, weather_data: Dict, history: List, question: str) -> str:
        """Generate LLM-based weather response"""
        chain = self.create_weather_chain()
        
        response = chain.run(
            weather_data=str(weather_data),
            history=str(history[-5:]),  # Last 5 entries
            question=question
        )
        
        return response
    
    async def analyze_weather_trends(self, historical_data: List[Dict]) -> str:
        """Analyze weather trends using LLM"""
        template = """Analyze the following weather data and provide trend analysis and predictions:

Historical Data:
{data}

Provide insights on:
1. Current weather trends
2. Potential changes
3. Recommendations for users"""
        
        prompt = PromptTemplate(input_variables=["data"], template=template)
        chain = LLMChain(llm=self.llm, prompt=prompt)
        
        response = chain.run(data=str(historical_data))
        return response
```

---

### Phase 5: Real-Time Chat & WebSocket
**Duration: 2-3 days**

#### 5.1 WebSocket Manager

```python
# app/websocket/manager.py
from typing import List, Set
from fastapi import WebSocket
import json
from datetime import datetime
from app.ml.nlp_processor import NLPProcessor
from sqlalchemy.orm import Session

class ConnectionManager:
    def __init__(self):
        self.active_connections: dict = {}  # {room_id: [websockets]}
        self.nlp_processor = NLPProcessor()
    
    async def connect(self, websocket: WebSocket, room_id: str, user_id: int):
        """Accept and register a WebSocket connection"""
        await websocket.accept()
        
        if room_id not in self.active_connections:
            self.active_connections[room_id] = []
        
        self.active_connections[room_id].append({
            "websocket": websocket,
            "user_id": user_id,
            "connected_at": datetime.utcnow()
        })
        
        # Notify others in room
        await self.broadcast(room_id, {
            "type": "user_joined",
            "user_id": user_id,
            "active_users": len(self.active_connections[room_id])
        })
    
    def disconnect(self, room_id: str, user_id: int):
        """Remove a WebSocket connection"""
        if room_id in self.active_connections:
            self.active_connections[room_id] = [
                conn for conn in self.active_connections[room_id]
                if conn["user_id"] != user_id
            ]
    
    async def broadcast(self, room_id: str, message: dict):
        """Broadcast message to all connections in a room"""
        if room_id in self.active_connections:
            for connection in self.active_connections[room_id]:
                try:
                    await connection["websocket"].send_json(message)
                except Exception as e:
                    print(f"Error sending message: {e}")
    
    async def send_personal_message(self, websocket: WebSocket, message: dict):
        """Send message to specific connection"""
        await websocket.send_json(message)
    
    async def process_message(self, db: Session, room_id: str, user_id: int, message: str) -> dict:
        """Process chat message with NLP"""
        # Analyze sentiment
        sentiment = self.nlp_processor.analyze_sentiment(message)
        
        # Detect intent
        intent = self.nlp_processor.detect_intent(message)
        
        return {
            "user_id": user_id,
            "message": message,
            "sentiment": sentiment,
            "intent": intent,
            "timestamp": datetime.utcnow().isoformat()
        }
```

#### 5.2 Chat Routes & WebSocket Handler

```python
# app/api/chat.py
from fastapi import APIRouter, WebSocket, Depends, HTTPException
from sqlalchemy.orm import Session
from app.database import get_db
from app.websocket.manager import ConnectionManager
from app.models.chat import ChatMessage, ChatRoom
from app.services.auth_service import AuthService
import json

router = APIRouter()
manager = ConnectionManager()

@router.post("/rooms/create")
async def create_chat_room(city_name: str, country: str, db: Session = Depends(get_db)):
    """Create a new chat room for a city"""
    room_id = f"{city_name.lower()}_{country.lower()}".replace(" ", "_")
    
    existing = db.query(ChatRoom).filter(ChatRoom.room_id == room_id).first()
    if existing:
        return {"room_id": room_id, "message": "Room already exists"}
    
    room = ChatRoom(room_id=room_id, city_name=city_name, country=country)
    db.add(room)
    db.commit()
    db.refresh(room)
    
    return {"room_id": room_id, "city": city_name, "country": country}

@router.websocket("/ws/{room_id}/{user_id}")
async def websocket_endpoint(websocket: WebSocket, room_id: str, user_id: int, db: Session = Depends(get_db)):
    """WebSocket endpoint for chat"""
    await manager.connect(websocket, room_id, user_id)
    
    try:
        while True:
            data = await websocket.receive_text()
            message_data = json.loads(data)
            
            # Process message with NLP
            processed = await manager.process_message(db, room_id, user_id, message_data["message"])
            
            # Save to database
            chat_msg = ChatMessage(
                room_id=room_id,
                user_id=user_id,
                message=message_data["message"],
                sentiment_score=processed["sentiment"]["score"],
                intent_type=processed["intent"]
            )
            db.add(chat_msg)
            db.commit()
            
            # Broadcast to room
            await manager.broadcast(room_id, {
                "type": "message",
                "data": processed
            })
    
    except Exception as e:
        print(f"WebSocket error: {e}")
    finally:
        manager.disconnect(room_id, user_id)
        await manager.broadcast(room_id, {
            "type": "user_left",
            "user_id": user_id,
            "active_users": len(manager.active_connections.get(room_id, []))
        })

@router.get("/messages/{room_id}")
async def get_chat_history(room_id: str, limit: int = 50, db: Session = Depends(get_db)):
    """Get chat history for a room"""
    messages = db.query(ChatMessage).filter(
        ChatMessage.room_id == room_id
    ).order_by(ChatMessage.created_at.desc()).limit(limit).all()
    
    return messages[::-1]  # Return in ascending order
```

---

### Phase 6: Async Tasks & Notifications
**Duration: 2 days**

#### 6.1 Celery Configuration

```python
# app/celery_app.py
from celery import Celery
import os

celery_app = Celery(
    "openweather",
    broker=os.getenv("CELERY_BROKER_URL"),
    backend=os.getenv("CELERY_RESULT_BACKEND")
)

celery_app.conf.update(
    task_serializer="json",
    accept_content=["json"],
    result_serializer="json",
    timezone="UTC",
    enable_utc=True,
    task_track_started=True,
    task_time_limit=30 * 60  # 30 minutes
)
```

#### 6.2 Notification Tasks

```python
# app/services/notification_service.py
from app.celery_app import celery_app
from sqlalchemy.orm import Session
from app.models.notification import Notification, NotificationPreference
from app.models.user_location import UserLocation
from app.models.weather import WeatherData
from app.services.weather_service import WeatherService
import smtplib
from email.mime.text import MIMEText
import os

@celery_app.task(bind=True)
def check_weather_alerts(self, user_id: int, location_id: int):
    """Check weather conditions and send alerts"""
    from app.database import SessionLocal
    db = SessionLocal()
    
    try:
        user = db.query(User).filter(User.id == user_id).first()
        location = db.query(UserLocation).filter(UserLocation.id == location_id).first()
        prefs = db.query(NotificationPreference).filter(
            NotificationPreference.user_id == user_id
        ).first()
        
        if not prefs:
            return
        
        # Get latest weather data
        weather = WeatherService.get_current_weather(location.latitude, location.longitude)
        
        alerts = []
        
        # Rain alert
        if prefs.rain_alert and weather.get("precipitation", 0) > 0:
            alerts.append({
                "type": "rain_alert",
                "title": "Rain Expected",
                "message": f"Rain detected in {location.city_name}"
            })
        
        # Extreme temperature alert
        if prefs.extreme_temp_alert and weather["temperature"] > prefs.extreme_temp_threshold:
            alerts.append({
                "type": "extreme_temp",
                "title": "Extreme Heat Warning",
                "message": f"Temperature in {location.city_name}: {weather['temperature']}°C"
            })
        
        # Wind alert
        if prefs.wind_alert and weather["wind_speed"] > prefs.wind_threshold:
            alerts.append({
                "type": "wind_alert",
                "title": "High Wind Warning",
                "message": f"Wind speed: {weather['wind_speed']} km/h"
            })
        
        # Save and send notifications
        for alert in alerts:
            notification = Notification(
                user_id=user_id,
                type=alert["type"],
                title=alert["title"],
                message=alert["message"]
            )
            db.add(notification)
            
            # Send via preferred channels
            if "push" in prefs.preferred_channels:
                send_push_notification.delay(user_id, alert["title"], alert["message"])
            
            if "email" in prefs.preferred_channels:
                send_email_notification.delay(user.email, alert["title"], alert["message"])
        
        db.commit()
    
    finally:
        db.close()

@celery_app.task
def send_email_notification(email: str, title: str, message: str):
    """Send email notification"""
    try:
        msg = MIMEText(message)
        msg['Subject'] = title
        msg['From'] = os.getenv("SMTP_EMAIL")
        msg['To'] = email
        
        with smtplib.SMTP(os.getenv("SMTP_SERVER"), int(os.getenv("SMTP_PORT"))) as server:
            server.starttls()
            server.login(os.getenv("SMTP_EMAIL"), os.getenv("SMTP_PASSWORD"))
            server.send_message(msg)
    except Exception as e:
        print(f"Email notification failed: {e}")

@celery_app.task
def collect_weather_data_periodic():
    """Periodically collect weather data for tracked locations"""
    from app.database import SessionLocal
    db = SessionLocal()
    
    try:
        locations = db.query(UserLocation).all()
        for location in locations:
            weather_data = WeatherService.get_current_weather(
                location.latitude,
                location.longitude
            )
            WeatherService.save_weather_data(db, location.id, weather_data)
            
            # Run anomaly detection
            detect_anomalies.delay(location.id)
    
    finally:
        db.close()

@celery_app.task
def detect_anomalies(location_id: int):
    """Detect anomalies in weather data"""
    from app.database import SessionLocal
    from app.ml.anomaly_detector import AnomalyDetector
    
    db = SessionLocal()
    
    try:
        # Get recent weather data
        weather_history = db.query(WeatherData).filter(
            WeatherData.location_id == location_id
        ).order_by(WeatherData.timestamp.desc()).limit(100).all()
        
        if len(weather_history) < 10:
            return
        
        detector = AnomalyDetector()
        detector.train([
            {
                "temperature": w.temperature,
                "humidity": w.humidity,
                "wind_speed": w.wind_speed,
                "pressure": w.pressure
            }
            for w in weather_history
        ])
        
        anomalies = detector.detect_anomalies([
            {
                "temperature": w.temperature,
                "humidity": w.humidity,
                "wind_speed": w.wind_speed,
                "pressure": w.pressure
            }
            for w in weather_history[:10]
        ])
        
        for anomaly in anomalies:
            db.add(Anomaly(
                location_id=location_id,
                anomaly_type="multi_feature",
                severity="high" if anomaly["anomaly_score"] < -0.7 else "medium",
                detected_value=anomaly["data"]["temperature"],
                expected_range_min=20,
                expected_range_max=35
            ))
        
        db.commit()
    
    finally:
        db.close()
```

---

### Phase 7: Docker & Deployment Configuration
**Duration: 1-2 days**

#### 7.1 Docker Compose Setup

```yaml
# docker-compose.yml
version: '3.8'

services:
  # PostgreSQL Database
  postgres:
    image: postgres:15-alpine
    environment:
      POSTGRES_USER: ${DB_USER:-openweather}
      POSTGRES_PASSWORD: ${DB_PASSWORD:-password}
      POSTGRES_DB: ${DB_NAME:-openweather_db}
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    networks:
      - openweather_network

  # Redis Cache
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    networks:
      - openweather_network

  # FastAPI Backend
  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile
    command: uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
    ports:
      - "8000:8000"
    environment:
      DATABASE_URL: postgresql://${DB_USER:-openweather}:${DB_PASSWORD:-password}@postgres:5432/${DB_NAME:-openweather_db}
      REDIS_URL: redis://redis:6379/0
      CELERY_BROKER_URL: redis://redis:6379/0
      CELERY_RESULT_BACKEND: redis://redis:6379/0
    volumes:
      - ./backend:/app
    depends_on:
      - postgres
      - redis
    networks:
      - openweather_network

  # Celery Worker
  celery_worker:
    build:
      context: ./backend
      dockerfile: Dockerfile
    command: celery -A app.celery_app worker --loglevel=info
    environment:
      DATABASE_URL: postgresql://${DB_USER:-openweather}:${DB_PASSWORD:-password}@postgres:5432/${DB_NAME:-openweather_db}
      CELERY_BROKER_URL: redis://redis:6379/0
      CELERY_RESULT_BACKEND: redis://redis:6379/0
    volumes:
      - ./backend:/app
    depends_on:
      - postgres
      - redis
      - backend
    networks:
      - openweather_network

  # Celery Beat (Scheduler)
  celery_beat:
    build:
      context: ./backend
      dockerfile: Dockerfile
    command: celery -A app.celery_app beat --loglevel=info
    environment:
      DATABASE_URL: postgresql://${DB_USER:-openweather}:${DB_PASSWORD:-password}@postgres:5432/${DB_NAME:-openweather_db}
      CELERY_BROKER_URL: redis://redis:6379/0
      CELERY_RESULT_BACKEND: redis://redis:6379/0
    volumes:
      - ./backend:/app
    depends_on:
      - postgres
      - redis
      - backend
    networks:
      - openweather_network

  # React Frontend
  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile
    command: npm run dev
    ports:
      - "3000:3000"
    volumes:
      - ./frontend:/app
    depends_on:
      - backend
    networks:
      - openweather_network

volumes:
  postgres_data:
  redis_data:

networks:
  openweather_network:
    driver: bridge
```

#### 7.2 Backend Dockerfile

```dockerfile
# backend/Dockerfile
FROM python:3.10-slim

WORKDIR /app

# Install system dependencies
RUN apt-get update && apt-get install -y \
    gcc \
    postgresql-client \
    && rm -rf /var/lib/apt/lists/*

# Copy requirements
COPY requirements.txt .

# Install Python dependencies
RUN pip install --no-cache-dir -r requirements.txt

# Copy application
COPY . .

# Expose port
EXPOSE 8000

# Run application
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

---

### Phase 8: Frontend Development (React)
**Duration: 4-5 days**

#### 8.1 Frontend Structure

```
frontend/
├── src/
│   ├── components/
│   │   ├── Dashboard.tsx
│   │   ├── WeatherCard.tsx
│   │   ├── ChatWindow.tsx
│   │   ├── NotificationPanel.tsx
│   │   ├── AuthForm.tsx
│   │   └── LocationSelector.tsx
│   ├── pages/
│   │   ├── Home.tsx
│   │   ├── Chat.tsx
│   │   ├── Profile.tsx
│   │   └── Forecast.tsx
│   ├── services/
│   │   ├── api.ts
│   │   ├── websocket.ts
│   │   └── auth.ts
│   ├── store/
│   │   ├── weatherStore.ts
│   │   ├── authStore.ts
│   │   └── chatStore.ts
│   ├── hooks/
│   │   ├── useWeather.ts
│   │   ├── useChat.ts
│   │   └── useAuth.ts
│   ├── styles/
│   │   └── globals.css
│   ├── App.tsx
│   └── main.tsx
└── package.json
```

#### 8.2 API Service (TypeScript)

```typescript
// frontend/src/services/api.ts
import axios from 'axios';

const API_BASE_URL = import.meta.env.VITE_API_URL || 'http://localhost:8000/api';

const api = axios.create({
  baseURL: API_BASE_URL,
  headers: {
    'Content-Type': 'application/json',
  },
});

// Add token to requests
api.interceptors.request.use((config) => {
  const token = localStorage.getItem('access_token');
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

export const weatherAPI = {
  getCurrentWeather: (lat: number, lon: number) =>
    api.get('/weather/current', { params: { latitude: lat, longitude: lon } }),
  
  getForecast: (lat: number, lon: number, type: 'hourly' | '5day' = '5day') =>
    api.get('/weather/forecast', { params: { latitude: lat, longitude: lon, type } }),
  
  addFavorite: (cityName: string, lat: number, lon: number) =>
    api.post('/weather/favorites', { city_name: cityName, latitude: lat, longitude: lon }),
};

export const authAPI = {
  register: (email: string, username: string, password: string) =>
    api.post('/auth/register', { email, username, password }),
  
  login: (email: string, password: string) =>
    api.post('/auth/login', { email, password }),
  
  logout: () => api.post('/auth/logout'),
};

export const chatAPI = {
  createRoom: (cityName: string, country: string) =>
    api.post('/chat/rooms/create', { city_name: cityName, country }),
  
  getChatHistory: (roomId: string, limit: number = 50) =>
    api.get(`/chat/messages/${roomId}`, { params: { limit } }),
};

export default api;
```

---

## 📈 Development Timeline

| Phase | Tasks | Duration | Deliverables |
|-------|-------|----------|--------------|
| 1 | Setup, DB Design, Config | 2-3 days | Docker setup, DB schema, .env files |
| 2 | DB Models & ORM | 2-3 days | SQLAlchemy models, migrations |
| 3 | Backend APIs | 3-4 days | Auth, Weather, User endpoints |
| 4 | ML/LLM Integration | 4-5 days | Forecaster, NLP, LLM chains |
| 5 | WebSocket & Chat | 2-3 days | Real-time chat, Socket.IO |
| 6 | Async Tasks & Notifications | 2 days | Celery tasks, email, push |
| 7 | Docker & Deploy Config | 1-2 days | Docker-compose, prod configs |
| 8 | Frontend Development | 4-5 days | React components, UI |
| 9 | Testing & Optimization | 2-3 days | Unit tests, integration tests |
| 10 | Documentation & Deployment | 2 days | README, API docs, deploy |

**Total: ~25-32 days of development**

---

## 🔑 Key Benefits of This Architecture

✅ **Scalability**: Microservices with async processing  
✅ **Real-time**: WebSocket for live chat & notifications  
✅ **Intelligence**: ML models for predictions & anomalies  
✅ **Performance**: Redis caching, database optimization  
✅ **Reliability**: Docker containerization, error handling  
✅ **Maintainability**: Clean separation of concerns  
✅ **Extensibility**: Easy to add new ML models or features  

---

## 🚀 Next Steps

1. **Create the backend project structure**
2. **Set up PostgreSQL & Redis with Docker**
3. **Implement database models & migrations**
4. **Develop authentication & core APIs**
5. **Integrate weather data collection**
6. **Train ML models**
7. **Implement WebSocket chat**
8. **Build notification system**
9. **Develop React frontend**
10. **Deploy and test**

Ready to start with Phase 1? Let me know which component you'd like to build first!
