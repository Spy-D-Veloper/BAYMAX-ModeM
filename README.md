# BAYMAX: ModeM - Multi-Modal Mental Wellness AI

> **Developer:** Spy D. Veloper  
> **Status:** In Development 🚧

## 🎯 Project Vision

BAYMAX: ModeM is an AI-powered mental wellness companion that combines multi-modal analysis (text, audio, behavioral data) to detect early warning signs of burnout and provide personalized mental health insights. This intelligent system leverages deep learning and explainable AI to provide transparent, actionable mental wellness assessments.

## 🧠 Core Features

### ✅ Implemented

- **Multi-Modal Fusion Model**: Combines text embeddings, audio analysis, and behavioral metrics
- **Pattern Detection**: Identifies 7 mental wellness patterns (stress loops, burnout, emotional volatility, etc.)
- **Real-time Analysis**: FastAPI backend with TensorFlow model inference
- **Explainability Engine**: SHAP-based feature importance for transparent predictions
- **User Authentication**: Secure login/registration system
- **Data Persistence**: Historical analysis tracking and trend detection
- **Interactive Dashboard**: React-based UI with live data visualization

### 🚧 In Progress

- **Personalization Adapters**: User-specific model fine-tuning
- **Voice Analysis**: Enhanced audio emotion recognition
- **Temporal Pattern Detection**: Long-term behavioral trend analysis
- **Mobile Responsiveness**: Optimizing UI for smaller screens

### 📋 Planned Features

- **Intervention Recommendations**: AI-generated wellness action plans
- **Integration with Wearables**: Fitbit, Apple Watch data ingestion
- **Therapist Dashboard**: Professional insights view
- **Group Dynamics**: Team burnout risk assessment

## 🏗️ Architecture

```
├── Backend (Python + FastAPI)
│   ├── analyze_api.py          # Main API endpoints
│   ├── fusion_model.py          # Multi-modal ML model
│   ├── text_embedding_module.py # Text processing
│   ├── explainability_engine.py # Interpretability layer
│   ├── data_storage.py          # Data persistence
│   └── user_auth.py             # Authentication
│
├── Frontend (React + TypeScript)
│   └── baymax-modem/
│       ├── src/
│       │   ├── pages/           # Dashboard, Analytics, Insights
│       │   ├── components/      # Reusable UI components
│       │   ├── services/        # API client
│       │   └── contexts/        # State management
│       └── public/
│
└── Models
    ├── fusion_baseline.h5       # Pre-trained fusion model
    └── scaler.joblib            # Feature normalization
```

## 🚀 Quick Start

### Prerequisites

- Python 3.11+
- Node.js 18+
- 8GB+ RAM (for ML models)

### Backend Setup

```bash
# Install dependencies
pip install -r requirements.txt

# Start API server
python analyze_api.py
# Runs on http://localhost:8100
```

### Frontend Setup

```bash
cd baymax-modem
npm install
npm run dev
# Runs on http://localhost:3000
```

### Demo Account

- Email: `demo@baymax.ai`
- Password: `demo123`

## 🧪 Testing

### Run Analysis

1. Login with demo credentials
2. Fill in journal entry and behavioral metrics
3. Click "Analyze with BAYMAX"
4. View multi-modal predictions and insights

### API Endpoints

- `GET /health` - Check API status
- `POST /auth/login` - User authentication
- `POST /analyze` - Run mental wellness analysis
- `GET /data/timeline/{user_id}` - Get historical data

## 📊 Tech Stack

**Backend:**

- FastAPI (API framework)
- TensorFlow 2.x (ML models)
- Sentence Transformers (Text embeddings)
- NumPy/Pandas (Data processing)
- Python 3.11+

**Frontend:**

- React 18 (UI framework)
- TypeScript (Type safety)
- Recharts (Data visualization)
- Tailwind CSS (Styling)
- Radix UI Components
- Framer Motion (Animations)

**ML Models:**

- Sentence-BERT for text encoding
- Custom fusion neural network
- SHAP for explainability
- Personalized user adapters

## 🔬 Core Concepts & Technologies

### Multi-Modal Fusion

Combines three data streams for comprehensive analysis:

- **Text Analysis**: Journal entries processed through Sentence-BERT embeddings
- **Audio Processing**: Voice emotion recognition (future: wav2vec2 integration)
- **Behavioral Metrics**: Sleep patterns, screen time, physical activity

### Pattern Detection

Uses deep learning to identify 7 mental wellness patterns:

- Stress Loops
- Burnout Risk
- Emotional Volatility
- Social Withdrawal
- Cognitive Overload
- Sleep Disruption
- Recovery Potential

### Explainable AI

SHAP (SHapley Additive exPlanations) integration provides transparent insights into model decisions, helping users understand which factors contribute most to their wellness assessment.

### Personalization Engine

User-specific model adaptation that fine-tunes predictions based on individual behavioral patterns over time.

## � Screenshots

### Login Page

![Login](images//Login.png)

### Registration Page

![Register](images/Register.jpg)

### Dashboard Overview

![Dashboard](images/Dashboard.jpg)

### Real-time Analysis

![Analytics](images/Analytics.jpg)

### Insights & Patterns

![Insights](images/Insights.jpg)

### Settings

![Settings](images/Settings.jpg)

## 📝 Development Notes

### Current Status

- ✅ Core multi-modal fusion model operational
- ✅ Real-time analysis API with FastAPI
- ✅ Interactive React dashboard
- ✅ Explainability engine with SHAP
- 🚧 Audio recording integration (browser API)
- 🚧 Mobile responsive design
- 📋 Multi-user enterprise features planned

### Technical Highlights

- **Low Latency**: Sub-second analysis response times
- **Scalable Architecture**: Modular design for easy feature addition
- **Type Safety**: Full TypeScript implementation on frontend
- **Secure Authentication**: Hashed passwords, session management
- **Data Persistence**: JSON-based storage with migration path to databases

### Known Limitations

- Audio analysis currently uses simulated embeddings
- Limited to 7 pattern types (expanding to 15+ planned)
- Dataset size: ~1000 samples (actively expanding)
- Mobile UI optimization in progress

## 🔒 Privacy & Ethics

- All data stored locally by default
- No personally identifiable information sent to external services
- User consent required for all analysis operations
- Transparent AI decisions via explainability module
- Not intended for clinical diagnosis - informational purposes only

## 📚 Technical References

- RAVDESS Emotional Speech Dataset
- Sentence-Transformers Documentation
- SHAP (SHapley Additive exPlanations)
- FastAPI Framework
- TensorFlow Deep Learning
- React 18 Patterns & Best Practices

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the issues page or submit pull requests.

## 📄 License

MIT License - See [LICENSE](LICENSE) file for details

## ⚠️ Disclaimer

This software is a prototype for research and educational purposes. It is **not intended for clinical use** or as a substitute for professional mental health services. Always consult qualified mental health professionals for medical advice, diagnosis, or treatment.

---

**Developed by Spy D. Veloper**  
_Using AI for social good and mental health awareness_
