# Setup Instructions

## Prerequisites

Ensure you have the following installed on your system:

- **Python** 3.11 or higher ([Download Python](https://www.python.org/downloads/))
- **Node.js** 18 or higher ([Download Node.js](https://nodejs.org/))
- **pip** (Python package manager - included with Python)
- **npm** (Node package manager - included with Node.js)
- **Git** (optional, for cloning the repository)

### System Requirements

- **RAM**: 8GB minimum (16GB recommended for optimal performance)
- **Storage**: 2GB free space
- **OS**: Windows 10/11, macOS 10.15+, or Linux (Ubuntu 20.04+)

## Installation

### 1. Clone or Download the Repository

```bash
git clone <repository-url>
cd MIND-SPRINT-2K25_Future-Foundation
```

Or download and extract the ZIP file.

### 2. Backend Setup

#### Install Python Dependencies

Open a terminal in the project root directory and run:

```bash
pip install -r requirements.txt
```

This will install all required Python packages including:

- FastAPI (API framework)
- TensorFlow (ML models)
- Sentence-Transformers (Text embeddings)
- NumPy, Pandas (Data processing)
- SHAP (Explainability)

#### Verify Model Files

Ensure the following files exist in the `models/` directory:

- `fusion_baseline.h5` - Main multi-modal prediction model
- `scaler.joblib` - Feature normalization scaler

These files are included in the repository.

#### Start the Backend Server

```bash
python analyze_api.py
```

The API server will start on `http://localhost:8100`

You should see output similar to:

```
INFO:     Started server process
INFO:     Uvicorn running on http://127.0.0.1:8100
```

### 3. Frontend Setup

#### Navigate to Frontend Directory

Open a new terminal window and run:

```bash
cd baymax-modem
```

#### Install Node Dependencies

```bash
npm install
```

This will install all required packages including React, TypeScript, Tailwind CSS, and UI libraries.

#### Start Development Server

```bash
npm run dev
```

The application will start on `http://localhost:5173` (Vite default port)

You should see:

```
VITE ready in XXX ms
➜  Local:   http://localhost:5173/
```

### 4. Access the Application

Open your web browser and navigate to:

```
http://localhost:5173
```

## Demo Account

Use these credentials to explore the application:

- **Email:** `demo@baymax.ai`
- **Password:** `demo123`

## Usage Guide

### Running Your First Analysis

1. **Login** with demo credentials or create a new account
2. **Navigate to Dashboard** (should open automatically)
3. **Fill in your journal entry** - Write about your day, feelings, or thoughts
4. **Adjust behavioral metrics:**
   - Sleep hours (slider)
   - Screen time (slider)
   - Physical activity level (slider)
5. **Click "Record Audio"** (currently simulated - browser audio coming soon)
6. **Click "Analyze with BAYMAX"** to run the multi-modal analysis
7. **View results:**
   - Pattern radar chart showing 7 wellness dimensions
   - Burnout risk score
   - Feature importance (explainability)
   - Personalized insights

### Exploring Other Pages

- **Analytics:** View historical trends and patterns over time
- **Insights:** Explore detailed analysis and correlations
- **Settings:** Manage account preferences (coming soon)

## Troubleshooting

### Backend Issues

**Problem:** Module not found errors

```bash
# Solution: Reinstall dependencies
pip install -r requirements.txt --upgrade
```

**Problem:** Port 8100 already in use

```bash
# Solution: Kill the process using the port
# Windows:
netstat -ano | findstr :8100
taskkill /PID <PID> /F

# macOS/Linux:
lsof -ti:8100 | xargs kill
```

**Problem:** Model file not found error

```bash
# Solution: Verify model files exist
ls models/
# Should show fusion_baseline.h5 and scaler.joblib
```

### Frontend Issues

**Problem:** Port 5173 already in use

```bash
# Solution: Vite will automatically try the next available port
# Or specify a different port:
npm run dev -- --port 3000
```

**Problem:** CORS errors in browser console

```bash
# Solution: Ensure backend is running on port 8100
# Check backend terminal for errors
# Restart both frontend and backend if needed
```

**Problem:** Blank page or loading forever

```bash
# Solution: Check browser console for errors
# Verify backend API is accessible at http://localhost:8100/health
# Clear browser cache and reload
```

### Common Issues

**Problem:** `npm install` fails

```bash
# Solution: Clear npm cache and retry
npm cache clean --force
npm install
```

**Problem:** Python version mismatch

```bash
# Solution: Check Python version
python --version
# Should be 3.11 or higher
# Consider using virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

## Development Tips

- Keep both terminal windows open (one for backend, one for frontend)
- Backend auto-reloads on code changes (FastAPI dev mode)
- Frontend hot-reloads automatically (Vite HMR)
- Check browser console for frontend errors
- Check terminal for backend errors and API logs

## Next Steps

- Explore the codebase in `analyze_api.py` (backend) and `baymax-modem/src/` (frontend)
- Read [CONTRIBUTIONS.md](CONTRIBUTIONS.md) for technical details
- Check [DEVLOG.md](DEVLOG.md) for development history
- Review [ROADMAP.md](ROADMAP.md) for planned features

## Need Help?

- Check the [README.md](README.md) for project overview
- Review error messages carefully - they usually indicate the issue
- Ensure all prerequisites are installed correctly
- Verify you're in the correct directory for each command

## Environment Variables

Create a `.env` file in the root directory (optional):

```env
# Backend
PORT=8100
DEBUG=True

# Frontend (in baymax-modem/)
VITE_ANALYZE_API_URL=http://localhost:8100
```

## Development Mode

Both servers support hot-reload:

- Backend: Uses `uvicorn` with `--reload` flag
- Frontend: Vite automatically reloads on file changes

## Building for Production

### Backend

```bash
# Use gunicorn for production
gunicorn analyze_api:app -w 4 -k uvicorn.workers.UvicornWorker
```

### Frontend

```bash
cd baymax-modem
npm run build
# Output in baymax-modem/dist/
```

## Need Help?

- Check the [README.md](README.md) for more details
- See [ROADMAP.md](ROADMAP.md) for planned features
- Read [DEVLOG.md](DEVLOG.md) for development notes

---

**Team Future Foundation** | MIND_SPRINT 2K25
