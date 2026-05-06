# AMER-Net Setup Guide - VS Code & PyCharm

## Prerequisites
- Python 3.10 or higher
- Git
- CUDA 11.8+ (optional, for GPU acceleration)
- 8GB+ RAM recommended

## Option 1: VS Code Setup

### 1.1 Initial Setup

```bash
# Clone repository
git clone https://github.com/ummadisettypradeep707-jpg/Multimodal-emotion-recognition2026.git
cd Multimodal-emotion-recognition2026

# Create virtual environment
python -m venv venv

# Activate virtual environment
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate
```

### 1.2 Install Dependencies

```bash
# Upgrade pip
pip install --upgrade pip

# Install core dependencies
pip install -r requirements.txt

# Install development tools (optional)
pip install -r requirements-dev.txt
```

### 1.3 VS Code Extensions (Recommended)

Install these extensions from VS Code Marketplace:
- **Python** (Microsoft)
- **Pylance** (Microsoft)
- **Python Debugger** (Microsoft)
- **Jupyter** (Microsoft)
- **FastAPI** (Starlette)
- **Thunder Client** or **REST Client** (for API testing)

### 1.4 VS Code Configuration

Create `.vscode/settings.json`:

```json
{
  "python.defaultInterpreterPath": "${workspaceFolder}/venv/bin/python",
  "python.linting.enabled": true,
  "python.linting.pylintEnabled": true,
  "python.formatting.provider": "black",
  "[python]": {
    "editor.formatOnSave": true,
    "editor.defaultFormatter": "ms-python.python"
  },
  "python.testing.pytestEnabled": true,
  "python.testing.pytestArgs": ["tests"]
}
```

Create `.vscode/launch.json` for debugging:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "FastAPI Backend",
      "type": "python",
      "request": "launch",
      "module": "uvicorn",
      "args": ["app.main:app", "--reload", "--host", "0.0.0.0", "--port", "8000"],
      "jinja": true,
      "justMyCode": true
    },
    {
      "name": "Streamlit Frontend",
      "type": "python",
      "request": "launch",
      "module": "streamlit",
      "args": ["run", "streamlit_app/app.py"],
      "jinja": true,
      "justMyCode": true
    }
  ]
}
```

### 1.5 Running in VS Code

**Option A: Using Integrated Terminal**

```bash
# Terminal 1: Start FastAPI backend
python -m uvicorn app.main:app --reload --host 0.0.0.0 --port 8000

# Terminal 2: Start Streamlit frontend
streamlit run streamlit_app/app.py --server.port 8501

# Terminal 3: (Optional) Run tests
pytest tests/ -v
```

**Option B: Using Debugger**
1. Open `Run` menu → `Run and Debug` (Ctrl+Shift+D)
2. Select configuration from dropdown
3. Press F5 to start debugging

---

## Option 2: PyCharm Setup

### 2.1 Project Setup

```bash
# Clone repository
git clone https://github.com/ummadisettypradeep707-jpg/Multimodal-emotion-recognition2026.git

# Open in PyCharm
# File → Open → Select Multimodal-emotion-recognition2026 folder
```

### 2.2 Configure Python Interpreter

1. **PyCharm Menu**: `PyCharm` → `Preferences` (macOS) or `File` → `Settings` (Windows/Linux)
2. Navigate to: `Project: Multimodal-emotion-recognition2026` → `Python Interpreter`
3. Click **Add Interpreter** → **Add Local Interpreter**
4. Select **Existing Environment** or **New Environment**
5. Choose Python 3.10+ binary
6. Click **OK** to apply

### 2.3 Install Dependencies

1. Open `Terminal` in PyCharm (Alt+F12)
2. Run:
```bash
pip install --upgrade pip
pip install -r requirements.txt
```

PyCharm will auto-detect and highlight missing packages.

### 2.4 Configure Run Configurations

**Run → Edit Configurations**

**Configuration 1: FastAPI Backend**
- Name: `FastAPI Backend`
- Script path: Select `uvicorn` from interpreter
- Parameters: `app.main:app --reload --host 0.0.0.0 --port 8000`
- Working directory: `$ProjectFileDir$`

**Configuration 2: Streamlit Frontend**
- Name: `Streamlit Frontend`
- Script path: `streamlit_app/app.py`
- Module name: `streamlit`
- Parameters: `run streamlit_app/app.py --server.port 8501`
- Working directory: `$ProjectFileDir$`

**Configuration 3: PyTest**
- Name: `Run Tests`
- Target: `pytest`
- Working directory: `$ProjectFileDir$`

### 2.5 Running in PyCharm

1. **Select Configuration**: Top right dropdown, choose `FastAPI Backend` or `Streamlit Frontend`
2. **Click Green Play Button** (Shift+F10) to run
3. **Click Debug Button** (Shift+F9) for debugging
4. View output in **Run** or **Debug** console

### 2.6 PyCharm Plugins (Optional)

- Install → `FastAPI` plugin
- Install → `AWS Toolkit` (if using AWS services)
- Install → `Docker` plugin

---

## Running Both Services Together

### VS Code with Multiple Terminals

```bash
# Terminal 1: Start Backend
python -m uvicorn app.main:app --reload

# Terminal 2: Start Frontend
streamlit run streamlit_app/app.py

# Terminal 3: Monitor logs
tail -f logs/app.log
```

### PyCharm with Compound Configuration

1. `Run` → `Edit Configurations`
2. Click `+` → `Compound`
3. Name: `Full Stack`
4. Add both `FastAPI Backend` and `Streamlit Frontend`
5. Click **Apply** and run

---

## Environment Variables

Create `.env` in project root:

```env
# Backend
FASTAPI_ENV=development
DATABASE_URL=sqlite:///./amer_net.db
CORS_ORIGINS=["http://localhost:8501", "http://localhost:3000"]

# GPU Settings
USE_GPU=true
CUDA_DEVICE_ID=0

# Logging
LOG_LEVEL=DEBUG
LOG_FILE=logs/app.log

# Model paths
MODEL_PATH=./models/
DATA_PATH=./data/
```

Both IDEs will auto-load from `.env` in Run Configurations.

---

## Project Structure

```
Multimodal-emotion-recognition2026/
├── app/                      # FastAPI backend
│   ├── main.py              # Entry point
│   ├── models/              # ML models
│   ├── routes/              # API endpoints
│   └── utils/               # Utilities
├── streamlit_app/           # Streamlit frontend
│   ├── app.py               # Main app
│   ├── pages/               # Multi-page app
│   └── components/          # Reusable UI components
├── models/                  # Pre-trained models
├── data/                    # Sample datasets
├── tests/                   # Test suite
├── .env                     # Environment variables
├── requirements.txt         # Python dependencies
└── docker-compose.yml       # Docker configuration
```

---

## Verification Checklist

After setup, verify everything works:

- [ ] Python 3.10+ installed: `python --version`
- [ ] Virtual environment activated
- [ ] All dependencies installed: `pip list | grep -E "torch|fastapi|streamlit"`
- [ ] Backend starts without errors: `python -m uvicorn app.main:app --reload`
- [ ] Frontend accessible: `http://localhost:8501`
- [ ] API docs available: `http://localhost:8000/docs`
- [ ] Tests pass: `pytest tests/ -v`

---

## Troubleshooting

### Issue: Module not found errors
```bash
# Ensure virtual environment is activated
# Then reinstall requirements
pip install --force-reinstall -r requirements.txt
```

### Issue: Port already in use
```bash
# Change port in IDE run configuration
# Backend: --port 8001
# Frontend: --server.port 8502
```

### Issue: GPU not detected
```bash
# Check CUDA installation
python -c "import torch; print(torch.cuda.is_available())"

# If False, install CPU-only version or fix CUDA setup
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118
```

### Issue: CORS errors in frontend
```bash
# Update CORS_ORIGINS in .env
CORS_ORIGINS=["http://localhost:8501", "http://localhost:8000"]

# Restart backend
```

### Issue: PyCharm/VS Code not finding interpreter
```bash
# Force refresh in PyCharm: 
# Preferences → Project → Python Interpreter → Gear Icon → Show All → +

# For VS Code:
# Ctrl+Shift+P → Python: Select Interpreter → Choose correct path
```

---

## Quick Command Reference

```bash
# Activate environment
source venv/bin/activate  # macOS/Linux
venv\Scripts\activate     # Windows

# Run backend
python -m uvicorn app.main:app --reload

# Run frontend
streamlit run streamlit_app/app.py

# Run tests
pytest tests/ -v

# Format code
black app/ streamlit_app/

# Lint code
pylint app/ streamlit_app/

# Deactivate environment
deactivate
```

---

## Next Steps

1. **Complete Initial Setup** using Option 1 or 2 above
2. **Configure IDE** with recommended settings
3. **Test both services** independently
4. **Set up debugging** breakpoints if needed
5. **Refer to README.md** for usage and API documentation

For additional help, check the project's GitHub issues or documentation.
