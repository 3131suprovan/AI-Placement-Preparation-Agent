# PrepAI // Personal AI Placement Prep Mentor

PrepAI is a premium, full-stack AI-driven placement preparation platform. It functions as a personalized placement coach, offering study roadmaps, company intelligence insights, custom DSA question recommendations, interactive mock interviews (Technical/Behavioral/HR), and ATS-friendly resume analysis.

---

## 🏗 Project Directory Layout

```
Capstone Project 2/
├── backend/
│   ├── app/
│   │   ├── main.py            # FastAPI Application routes & entrypoint
│   │   ├── database.py        # SQLite Database connection, migrations, and CRUD helper queries
│   │   ├── schemas.py         # Pydantic validation request schemas
│   │   └── agents/
│   │       └── llm.py         # Gemini LLM connection wrappers, prompts, and local backup simulators
│   ├── run.py                 # Fast local execution runner script
│   └── requirements.txt       # Python dependencies
├── frontend/
│   ├── index.html             # Premium glassmorphic SPA template (Tailwind, Lucide, ApexCharts)
│   └── app.js                 # Frontend state and controller interactions
└── README.md                  # System setup and deployment documentation
```

---

## 🛠 Tech Stack

- **Backend Framework**: FastAPI (Python 3.10+)
- **AI Engine / Agent Workspace**: Google Gemini API via `google-generativeai` SDK
- **Database Storage**: SQLite (with standard SQLAlchemy compatibility specs)
- **Frontend Template**: Vanilla CSS (Next.js/React SPA equivalent architecture served via FastAPI static server or CDN static hosts) styled with Tailwind CSS, Lucide icons, and ApexCharts.

---

## 🚀 Setup & Execution Guide

### 1. Backend Setup
Make sure you have Python 3.10+ installed.

1. Navigate to the backend directory:
   ```bash
   cd backend
   ```
2. Create and activate a virtual environment:
   ```bash
   python -m venv venv
   # On Windows:
   venv\Scripts\activate
   # On macOS/Linux:
   source venv/bin/activate
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Set your Gemini API key (optional, falls back to offline mock simulators if omitted):
   ```bash
   # On Windows (PowerShell):
   $env:GEMINI_API_KEY="your_api_key_here"
   # On macOS/Linux:
   export GEMINI_API_KEY="your_api_key_here"
   ```
5. Run the FastAPI development server:
   ```bash
   python run.py
   ```
   *The server will start on [http://127.0.0.1:8000](http://127.0.0.1:8000).*
   *Swagger API Documentation is available at [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs).*

### 2. Serving the Frontend
To connect the frontend, you can either:
- Open `frontend/index.html` directly in any web browser (configured to request API calls from `http://127.0.0.1:8000`).
- Use a local server extension (e.g., Live Server in VS Code) on the `frontend/` directory.

---

## 📦 Production Deployment

### Backend (Render / AWS)
1. Push the repository to GitHub.
2. In Render, create a new **Web Service**, linking the repository.
3. Configure the environment:
   - **Environment**: `Python`
   - **Build Command**: `pip install -r backend/requirements.txt`
   - **Start Command**: `python backend/run.py` (or `uvicorn backend.app.main:app --host 0.0.0.0 --port 10000`)
4. Add Environment Variable `GEMINI_API_KEY` under the settings pane.

### Frontend (Vercel / Netlify)
1. Deploy the `frontend/` directory to Vercel.
2. Update the `API_BASE` variable inside `frontend/app.js` to point to your deployed backend URL.
