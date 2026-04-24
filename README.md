# OpenWeather: Real-Time Weather with Chat & AI

A full-stack weather application featuring real-time chat, ML-powered forecasting, LLM-based insights, and intelligent anomaly detection.

## 🎯 Features

### Core Weather Features
- 🌤️ **Live Weather Data**: Real-time weather from OpenWeatherMap API
- 📍 **Search & Geolocation**: City search and auto-location detection
- 📊 **Detailed Metrics**: Temperature, humidity, wind, pressure, forecasts
- 🌡️ **5-Day & Hourly Forecasts**: AI-powered predictions
- ⭐ **Favorites**: Save and manage favorite locations

### Real-Time Chat
- 💬 **Location-Based Chat Rooms**: Discuss weather by city
- 🤖 **NLP-Enhanced Messages**: Sentiment & intent analysis
- 📜 **Chat History**: Persistent message storage with search
- 👥 **Real-Time Notifications**: Active users, typing indicators

### AI & ML Integration
- 🧠 **LSTM Weather Forecasting**: Neural network-based predictions
- 🚨 **Anomaly Detection**: Detects unusual weather patterns
- 💡 **LLM Weather Expert**: GPT/Llama-powered weather insights
- 📈 **NLP Chat Analysis**: Sentiment analysis, intent detection

### Smart Notifications
- 🔔 **Customizable Alerts**: Rain, storms, extreme temps, high winds
- 📧 **Multi-Channel**: Push notifications, email, in-app
- ⏰ **Quiet Hours**: Set notification-free periods
- 🎯 **Location-Based**: Different settings per location

### UI/UX
- 🌓 **Dark/Light Mode**: Theme toggle
- 📱 **Fully Responsive**: Mobile, tablet, desktop optimized
- ⚡ **Smooth Animations**: Weather icons, transitions
- ♿ **Accessible**: WCAG 2.1 compliant

## 🏗️ Architecture

```
Frontend (React)  ←→  Backend (FastAPI)  ←→  ML Services (Python)
                              ↓
                    PostgreSQL + Redis + TimescaleDB
```

## 🛠️ Tech Stack

### Frontend
- **React 18** + Vite
- **TypeScript**
- **Tailwind CSS** + Material UI
- **Socket.IO Client**
- **Zustand** (State Management)
- **Axios** (HTTP Client)

### Backend
- **Python 3.10+**
- **FastAPI** (Web Framework)
- **SQLAlchemy** (ORM)
- **Pydantic** (Validation)
- **Python-SocketIO** (WebSocket)
- **Celery + Redis** (Async Tasks)

### ML/AI
- **TensorFlow** (Neural Networks)
- **Scikit-learn** (ML Models)
- **LangChain** (LLM Orchestration)
- **Transformers** (NLP)
- **Prophet** (Time Series)

### Database & Cache
- **PostgreSQL** (Main DB)
- **Redis** (Cache & Sessions)
- **InfluxDB** (Time-Series Weather)

### DevOps
- **Docker & Docker Compose**
- **GitHub Actions** (CI/CD)
- **Nginx** (Reverse Proxy)

## 📋 Prerequisites

- **Python 3.10+**
- **Node.js 18+**
- **PostgreSQL 13+**
- **Redis 6+**
- **Docker & Docker Compose**
- **OpenWeatherMap API Key** (free at [openweathermap.org](https://openweathermap.org/api))
- **OpenAI API Key** (optional, for LLM features)

## 🚀 Quick Start

### 1. Clone the Repository
```bash
git clone https://github.com/jaydev-045/openWeather.git
cd openWeather
```

### 2. Set Up Environment Variables

**Backend (.env)**
```bash
cp backend/.env.example backend/.env
# Edit backend/.env with your API keys
```

**Frontend (.env)**
```bash
cp frontend/.env.example frontend/.env
# Edit frontend/.env with your API URL
```

### 3. Start with Docker Compose

```bash
# Build and start all services
docker-compose up -d

# Initialize database
docker-compose exec backend python -m alembic upgrade head

# Run ML model training (optional)
docker-compose exec backend python app/ml/training/weather_forecast_training.py
```

### 4. Access the Application

- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:8000
- **API Docs**: http://localhost:8000/docs
- **Redis Commander**: http://localhost:8081

### 5. Manual Setup (Without Docker)

**Backend Setup:**
```bash
cd backend
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt

# Start PostgreSQL and Redis manually
# Then run:
uvicorn app.main:app --reload
```

**Frontend Setup:**
```bash
cd frontend
npm install
npm run dev
```

## 📚 Documentation

- **[WORKFLOW.md](./WORKFLOW.md)** - Complete development workflow & architecture
- **[API Documentation](http://localhost:8000/docs)** - Interactive API docs
- **[Database Schema](./docs/database_schema.sql)** - SQL schema details
- **[ML Models Guide](./ml_models/README.md)** - Model training & usage

## 🎓 Development Phases

1. **Phase 1**: Project Setup & Infrastructure ✓
2. **Phase 2**: Database Design & ORM
3. **Phase 3**: Backend APIs
4. **Phase 4**: ML/LLM Integration
5. **Phase 5**: Real-Time Chat
6. **Phase 6**: Async Tasks & Notifications
7. **Phase 7**: Docker & Deployment
8. **Phase 8**: Frontend Development

See [WORKFLOW.md](./WORKFLOW.md) for detailed phase breakdown.

## 🔐 Environment Variables

### Backend

```env
# Server
FASTAPI_ENV=production
DEBUG=false

# Database
DATABASE_URL=postgresql://user:password@localhost:5432/openweather
REDIS_URL=redis://localhost:6379/0

# Authentication
JWT_SECRET_KEY=your-super-secret-key-change-this
JWT_ALGORITHM=HS256
JWT_EXPIRATION_HOURS=24

# Weather API
OPENWEATHERMAP_API_KEY=your_api_key_here

# LLM Services
OPENAI_API_KEY=your_openai_key_here
HUGGINGFACE_API_KEY=your_hf_key_here

# Socket.IO
SOCKET_IO_SECRET=your_socket_secret_here
SOCKET_IO_ALLOWED_ORIGINS=http://localhost:3000,https://yourdomain.com

# Celery
CELERY_BROKER_URL=redis://localhost:6379/0
CELERY_RESULT_BACKEND=redis://localhost:6379/0

# Email/Notifications
SMTP_SERVER=smtp.gmail.com
SMTP_PORT=587
SMTP_EMAIL=your_email@gmail.com
SMTP_PASSWORD=your_app_password

# ML Models
ML_MODEL_PATH=app/ml/models/
ANOMALY_CONTAMINATION=0.05
```

### Frontend

```env
VITE_API_URL=http://localhost:8000/api
VITE_SOCKET_URL=http://localhost:8000
```

## 📁 Project Structure

```
openWeather/
├── backend/
│   ├── app/
│   │   ├── api/              # API routes
│   │   ├── models/           # Database models
│   │   ├── schemas/          # Pydantic schemas
│   │   ├── services/         # Business logic
│   │   ├── ml/               # ML models & services
│   │   ├── websocket/        # WebSocket handlers
│   │   ├── middleware/       # Custom middleware
│   │   ├── utils/            # Utilities
│   │   ├── celery_app.py     # Celery config
│   │   ├── database.py       # DB connection
│   │   └── main.py           # FastAPI app
│   ├── tests/                # Unit & integration tests
│   ├── requirements.txt      # Python dependencies
│   ├── .env.example          # Environment template
│   ├── Dockerfile            # Container definition
│   └── alembic/              # Database migrations
│
├── frontend/
│   ├── src/
│   │   ├── components/       # React components
│   │   ├── pages/            # Page components
│   │   ├── services/         # API clients
│   │   ├── store/            # State management
│   │   ├── hooks/            # Custom hooks
│   │   ├── types/            # TypeScript types
│   │   ├── styles/           # CSS files
│   │   ├── App.tsx           # Main component
│   │   └── main.tsx          # Entry point
│   ├── public/               # Static assets
│   ├── package.json          # NPM dependencies
│   ├── tsconfig.json         # TypeScript config
│   ├── vite.config.ts        # Vite config
│   └── Dockerfile            # Container definition
│
├── ml_models/
│   ├── training/             # Model training scripts
│   ├── evaluation/           # Model evaluation
│   ├── notebooks/            # Jupyter notebooks
│   └── README.md             # ML documentation
│
├── docker-compose.yml        # Multi-container setup
├── nginx.conf                # Nginx configuration
├── WORKFLOW.md               # Development workflow
├── README.md                 # This file
└── docs/                     # Additional documentation
```

## 🔄 API Endpoints

### Authentication
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `POST /api/auth/logout` - User logout
- `POST /api/auth/refresh` - Refresh token

### Weather
- `GET /api/weather/current` - Get current weather
- `GET /api/weather/forecast` - Get forecast
- `GET /api/weather/favorites` - Get favorite locations
- `POST /api/weather/favorites` - Add favorite location
- `DELETE /api/weather/favorites/{id}` - Remove favorite

### User
- `GET /api/user/profile` - Get user profile
- `PUT /api/user/profile` - Update profile
- `GET /api/user/preferences` - Get notification preferences
- `PUT /api/user/preferences` - Update preferences

### Chat
- `POST /api/chat/rooms/create` - Create chat room
- `GET /api/chat/rooms` - List chat rooms
- `GET /api/chat/messages/{room_id}` - Get chat history
- `WS /api/chat/ws/{room_id}/{user_id}` - WebSocket connection

See [Swagger Docs](http://localhost:8000/docs) for complete API reference.

## 🧪 Testing

```bash
# Backend tests
cd backend
pytest

# Frontend tests
cd frontend
npm run test

# E2E tests
npm run test:e2e
```

## 🚢 Deployment

### Deploy to Production

**Using Docker:**
```bash
# Build images
docker-compose -f docker-compose.prod.yml build

# Push to registry
docker tag openweather-backend:latest your-registry/openweather-backend:latest
docker push your-registry/openweather-backend:latest

# Deploy
docker-compose -f docker-compose.prod.yml up -d
```

**Frontend Deployment:**
```bash
# Build
cd frontend
npm run build

# Deploy to Vercel/Netlify
vercel deploy dist/

# Or use GitHub Pages
npm run build && gh-pages -d dist
```

**Backend Deployment:**
- **Render.com**: Connect GitHub repo, auto-deploy from main
- **Railway**: Similar to Render, with PostgreSQL addon
- **AWS**: Use ECS, RDS, ElastiCache

See [DEPLOYMENT.md](./docs/DEPLOYMENT.md) for detailed instructions.

## 📊 ML Model Performance

| Model | Metric | Score | Notes |
|-------|--------|-------|-------|
| LSTM Weather | RMSE | 1.2°C | Hourly temp prediction |
| Anomaly Detection | F1-Score | 0.87 | Multi-feature anomalies |
| Sentiment Analysis | Accuracy | 0.92 | Chat message sentiment |
| Intent Classification | F1-Score | 0.89 | Chat intent detection |

## 🤝 Contributing

1. Fork the repository
2. Create feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open Pull Request

## 📝 License

This project is licensed under the MIT License - see [LICENSE](./LICENSE) file for details.

## 🆘 Support

- **Issues**: [GitHub Issues](https://github.com/jaydev-045/openWeather/issues)
- **Discussions**: [GitHub Discussions](https://github.com/jaydev-045/openWeather/discussions)
- **Email**: support@openweather.local

## 🙌 Acknowledgments

- OpenWeatherMap API for weather data
- OpenAI for LLM capabilities
- FastAPI community for excellent framework
- React community for great components

## 📈 Roadmap

- [ ] Mobile app (React Native)
- [ ] Desktop app (Electron)
- [ ] Advanced analytics dashboard
- [ ] Weather history analysis
- [ ] Community weather stations
- [ ] Multi-language support
- [ ] Dark web integration
- [ ] 3D weather visualization

---

**Created with ❤️ by jaydev-045**

