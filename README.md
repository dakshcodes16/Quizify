# Quizify – AI-Powered Adaptive Learning Platform

Quizify is an AI-powered educational platform designed to automate
quiz generation, evaluate student performance, and provide
personalized learning experiences.

Built using a multi-agent AI architecture, Quizify helps educators
reduce manual assessment efforts while enabling students to identify
learning gaps and improve their understanding through adaptive learning.

---

## Key Features

### Teacher Module

- Upload educational content and study materials.
- Automatically generate quizzes using AI.
- Create assessments based on uploaded content.
- Monitor student performance through interactive dashboards.
- Identify common learning gaps across students.
- Access performance analytics and reports.

### Student Module

- Attempt AI-generated quizzes.
- Receive automated evaluation and personalized feedback.
- Identify weak topics and learning gaps.
- Experience adaptive learning based on performance.
- Track academic progress, learning streaks, and achievements.

---

## Multi-Agent AI Architecture

Quizify uses four specialized AI agents that work together to deliver
an intelligent and personalized learning experience.

| AI Agent | Responsibility |
|---|---|
| Content & Quiz Agent | Processes educational content and generates context-aware quizzes using RAG. |
| Evaluation Agent | Evaluates student responses and provides personalized feedback. |
| Adaptive Agent | Identifies learning gaps and adjusts learning difficulty based on student performance. |
| Analytics Agent | Tracks academic progress, generates insights, and produces performance reports. |

---

## System Workflow

1. Teachers upload educational content.
2. Documents are processed and stored for contextual retrieval.
3. The Content & Quiz Agent generates relevant questions.
4. Students attempt the generated assessments.
5. The Evaluation Agent evaluates student responses.
6. The Adaptive Agent identifies areas for improvement.
7. The Analytics Agent generates performance insights.
8. Students receive personalized learning recommendations.

---

## Tech Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Frontend | Streamlit |
| Backend | FastAPI, Uvicorn |
| Artificial Intelligence | Groq, Llama 3.3 |
| Agent Orchestration | LangGraph, LangChain |
| AI Technique | Retrieval-Augmented Generation (RAG) |
| Database | SQLite, SQLAlchemy |
| Vector Storage | Custom Python and NumPy Vector Store |
| Authentication | JWT, bcrypt |
| Document Processing | PyPDF, python-docx |
| Data Processing | Pandas, NumPy |
| Data Visualization | Plotly |
| Report Generation | ReportLab |
| Deployment | Render |
| Version Control | Git, GitHub |

---



## Project Structure

```text
Quizify/
│
├── quizify/
│   ├── agents/
│   │   ├── content_quiz_agent.py
│   │   ├── evaluation_agent.py
│   │   ├── adaptive_agent.py
│   │   └── analytics_agent.py
│   │
│   ├── api/
│   │   └── main.py
│   │
│   ├── database/
│   │   ├── db.py
│   │   └── models.py
│   │
│   ├── frontend/
│   │   ├── components/
│   │   └── pages/
│   │
│   ├── vectorstore/
│   │   └── chroma_client.py
│   │
│   ├── app.py
│   ├── config.py
│   └── requirements.txt
│
├── render.yaml
├── sample_notes.txt
├── .gitignore
└── README.md
```

---

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/dakshcodes16/Quizify.git
cd Quizify/quizify
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the virtual environment.

Windows:

```bash
venv\Scripts\activate
```

macOS/Linux:

```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file inside the `quizify` directory.

```env
GROQ_API_KEY=your_groq_api_key
GROQ_MODEL=llama-3.3-70b-versatile

JWT_SECRET_KEY=your_secure_random_secret_key
JWT_ALGORITHM=HS256
JWT_EXPIRE_MINUTES=1440

DATABASE_URL=sqlite:///./database/quizify.db
CHROMA_PERSIST_DIR=./vectorstore/chroma_data

API_BASE_URL=http://localhost:8000
ENVIRONMENT=development
```

Never commit your `.env` file or API credentials to GitHub.

### 5. Start the Backend

```bash
uvicorn api.main:app --reload
```

Backend URL:

http://localhost:8000

API Documentation:

http://localhost:8000/docs

### 6. Start the Frontend

Open a separate terminal, activate the virtual environment,
and run:

```bash
streamlit run app.py
```

Frontend URL:

http://localhost:8501

---

## What Makes Quizify Different?

Unlike traditional quiz platforms that rely primarily on manually
created questions and static assessments, Quizify combines generative AI,
retrieval-augmented generation, multi-agent orchestration, and adaptive
learning within a single platform.

- Context-aware question generation.
- Specialized AI agents for different educational tasks.
- Automated evaluation and personalized feedback.
- Performance-based adaptive learning.
- Learning gap identification.
- Integrated teacher and student dashboards.

---

## Use Cases

- Schools and colleges.
- Educational institutions.
- Online learning platforms.
- Faculty assessment automation.
- Personalized student learning.
- Academic performance analysis.

---

## Future Enhancements

- Support for additional document formats.
- Advanced AI-powered tutoring.
- Multilingual quiz generation.
- Learning Management System (LMS) integration.
- Large-scale assessment support.
- Advanced performance prediction.
- Mobile-friendly application.


If you find this project interesting or useful, consider giving
the repository a star!
