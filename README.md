# CareerFlow AI – Smart Career Navigation & Job Readiness

CareerFlow AI is an interactive platform built to help job seekers, students, and freshers bridge the gap between their current skills and target career roles. By combining real-time job market data, automated workflows, and tailored AI guidance, the platform guides candidates through personalized skill roadmaps, resume ATS optimizations, and mock interview preparations.

---

## What Makes CareerFlow AI Different?

Most job portals only allow you to search for postings. CareerFlow AI is designed as a career coach that prepares you for those postings:
*   **Skill Gap Analysis:** It doesn't just list jobs; it highlights what skills you are missing for them and designs roadmaps to help you learn them.
*   **Resume Optimization:** It analyzes how compatible your resume is with target roles and builds role-tailored resumes.
*   **Security Scrutiny:** It evaluates online job postings to protect you from fraudulent ads and phishing attempts.
*   **TN Government Schemes:** It aggregates student subsidies, grants, and district-level job opportunities across Tamil Nadu.

---

## System Architecture

The following diagram illustrates how user profiles and resumes are processed to generate personalized career feeds and adaptive roadmaps:

```mermaid
graph TD
    A[User Profile & Resume] --> B{AI Hub}

    subgraph "AI & Processing"
    B --> C[Resume ATS Analyzer]
    B --> D[Skill Extraction Engine]
    B --> E[Career Assistant Chatbot]
    end

    subgraph "Validation & Security"
    D --> F[Fake Job Scrutiny]
    F -- "Safe" --> G[Live Job Matching Scan]
    F -- "Flagged" --> H[Scam Warning Dashboard]
    end

    subgraph "Automation Backend"
    G --> I[n8n Workflow Engine]
    I --> J[External Job APIs]
    J --> K[Relevance Scoring & Ranking]
    end

    subgraph "User Growth Loop"
    K --> L[Personalized Job Feed]
    D --> M[Skill Gap Analysis]
    M --> N[Adaptive Learning Roadmap]
    N --> O[Training & Certifications]
    O --> A
    end

    E <--> L
    E <--> N

    style B fill:#f96,stroke:#333,stroke-width:4px
    style I fill:#ff6d5a,stroke:#333,stroke-width:2px
    style K fill:#61dafb,stroke:#333,stroke-width:2px
    style F fill:#ff4444,stroke:#fff,stroke-width:2px
```

---

## Key Features

### 1. Market Intelligence Dashboard
Aggregates active roles, salary distributions, remote adoption rates, and trending tools using live data APIs, visualized with interactive charts.

### 2. Gamified Training Path
A step-by-step preparation path:
1.  **Career Path Definition:** Choose a career track.
2.  **Diagnostic Skill Test:** Assess technical knowledge.
3.  **Adaptive Learning Roadmap:** Generate dynamic learning modules.
4.  **Aptitude & Problem Solving:** Interactive timer-based tests.
5.  **Communication Evaluation:** Workplace scenario response metrics.
6.  **HR Prep:** Behavioral mock interview rounds.

### 3. AI Chatbot Coach
A floating 24/7 conversational assistant that answers career questions, provides interview tips, and gives feedback on resumes.

### 4. Resume ATS Analyzer & Builder
*   **ATS Scorer:** Compares PDF resume content directly against a job description, computing compatibility and keyword matches.
*   **Resume Builder:** Generates professional, role-specific resumes and compiles them to downloadable PDFs.

### 5. Fake Job Detector
Scrutinizes company domains, email domains, and job descriptions using a custom Machine Learning classifier (Scikit-Learn) combined with a keyword check rules engine to flag suspicious scam postings.

---

## Technology Stack

### Frontend
*   **React 19 & TypeScript:** Scalable UI framework.
*   **Vite 6:** Rapid local development and bundling.
*   **Tailwind CSS v4:** CSS-first utility styling.
*   **Framer Motion:** Smooth spring animations and visual transitions.
*   **Recharts:** Dynamic data visualizations.
*   **PDF.js:** Parsers to read uploaded PDF resumes.

### Backend & AI
*   **FastAPI & Uvicorn:** Async Python API microservices.
*   **Scikit-Learn & Pandas:** Text preprocessing and machine learning model hosting.
*   **Groq API:** Cloud inference for the career coach and PDF builder.
*   **ReportLab:** Programmatic PDF generation.
*   **Tavily Search API:** Job trend data extraction.
*   **n8n Workflow Engine:** Visual backend integration and webhooks.

---

## Setup Instructions

### 1. Prerequisites
*   Node.js (v18+)
*   Python 3.9+
*   n8n Workflow Engine (Local or Cloud)

### 2. Environment Variables
Create a `.env` file in the project root:
```env
TAVILY_API_KEY=your_tavily_key_here
GROQ_API_KEY=your_groq_key_here
```

### 3. Installation & Run

#### Backend Setup
Navigate to the `backend` folder and install dependencies:
```bash
cd backend
pip install -r requirements.txt
```
Run the main API server (Port 8000):
```bash
py app.py
```
Run the Market Intelligence trends microservice (Port 8001):
```bash
py job_trend.py
```

#### Frontend Setup
Install frontend npm packages:
```bash
npm install
```
Run the local Vite development server (Port 3000):
```bash
npm run dev
```

---

## License
Distributed under the **MIT License**.
