# flask-lab-project

# Flask Lab Project - Collaborative CI/CD Application

A containerized Flask web application with automated testing and deployment using Docker and GitHub Actions.

## 👥 Team Members

- **Member 1 (Backend Lead):** Mohammad Haris Imran - Flask application development
- **Member 2 (Frontend/API):** Wahb Usman - UI design and API integration  
- **Member 3 (DevOps):** Talha Asad - Docker and CI/CD pipeline

## 🚀 Quick Start

### Prerequisites
- Python 3.11+
- Docker Desktop
- Git

### Installation (Windows)
```cmd
REM Clone repository
git clone https://github.com/fa22-bcs-084/flask-lab-project.git
cd flask-lab-project\main

REM Set up virtual environment
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt

REM Run application
python app.py
```

Visit: http://localhost:5000

### Docker
```cmd
REM Build image
docker build -t flask-lab-project .

REM Run container
docker run -p 5000:5000 flask-lab-project
```

### Testing
```cmd
pytest tests\ -v
```

## 📡 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/` | Homepage |
| GET | `/health` | Health check |
| POST | `/data` | Process data |
| GET | `/api/info` | API information |

## 🔄 CI/CD Pipeline

Automated GitHub Actions pipeline:
- ✅ Run unit tests
- ✅ Build Docker image
- ✅ Code quality checks
- ✅ Deploy (optional)

## 📝 Development Workflow

1. Create feature branch
2. Make changes
3. Test locally
4. Push and create PR
5. Wait for CI/CD checks
6. Merge to main

## 📚 Documentation

- Backend: See `app.py` for API routes
- Frontend: See `templates/index.html` for UI
- DevOps: See `Dockerfile` and `.github/workflows/`
