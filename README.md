🔎 Ledger-Lens
AI-Powered MPLADS Risk Intelligence & Monitoring Platform
See the risk. Understand the reason. Verify the evidence.

<p align="center">
  <a href="https://ledger-lens-peach.vercel.app/"><strong>🌐 Live Demo</strong></a> ·
  <a href="https://github.com/nitinjaiswal-tech/Ledger-Lens"><strong>📂 GitHub Repository</strong></a> ·
  <a href="https://ledger-lens-api-sj93.onrender.com/api/health"><strong>⚙️ API Health</strong></a>
</p><p align="center">
  <img src="https://img.shields.io/badge/Smart%20India%20Hackathon-2026-orange" alt="Smart India Hackathon 2026" />
  <img src="https://img.shields.io/badge/Problem%20Statement-SIH26102-blue" alt="Problem Statement SIH26102" />
  <img src="https://img.shields.io/badge/Python-3.x-yellow?logo=python" alt="Python" />
  <img src="https://img.shields.io/badge/Backend-FastAPI-009688?logo=fastapi" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Frontend-Next.js-black?logo=next.js" alt="Next.js" />
  <img src="https://img.shields.io/badge/ML-Scikit--learn-F7931E?logo=scikit-learn" alt="Scikit-learn" />
</p>🧭 What is Ledger-Lens?
Ledger-Lens is an AI-powered risk intelligence and monitoring platform designed to help monitor and prioritize projects associated with the Members of Parliament Local Area Development Scheme (MPLADS).

Public development schemes generate project, financial, progress, and implementation data. Reviewing large volumes of records manually can make it difficult to identify unusual patterns and decide which cases may need closer attention.

Ledger-Lens acts as an intelligence layer over project data. It combines data analytics, machine learning, risk indicators, and an interactive dashboard to help reviewers explore records that may deserve further verification.
The important distinction
Ledger-Lens does not declare that a project is fraudulent.

It highlights unusual patterns and risk indicators that may warrant investigation. Final assessment and action remain with the authorized human reviewer.
🎯 Problem Statement
Monitoring development works can involve reviewing many project and financial records. Potential challenges include:
- Financial patterns that are difficult to identify from individual records.
- Delays or unusual project timelines.
- Differences between reported progress and financial activity.
- Similar or potentially related work records.
- Missing, incomplete, or inconsistent data.
- Limited visibility into which records may need priority review.
💡 Our Approach
Ledger-Lens provides a risk-prioritization workflow to help bring relevant records and indicators to the attention of reviewers.
                    PROJECT DATA
                         |
                         v
                 Data Validation
                         |
                         v
                Feature Engineering
                         |
          +--------------+--------------+
          |              |              |
          v              v              v
     Financial       Timeline       Rule-Based
      Analysis        Analysis        Signals
          |              |              |
          +--------------+--------------+
                         |
                         v
                Risk Intelligence
                         |
                         v
               Explainable Indicators
                         |
                         v
                   Human Review
                         |
                         v
                  Verification
✨ Key Features
- ML-Based Anomaly Detection: Uses the Isolation Forest algorithm to identify unusual patterns in relevant data.
- Risk Monitoring: Helps organize records using risk indicators and classifications.
- Interactive Dashboard: Displays allocation information, monitored works, alerts, and risk distribution.
- Risk Alerts: Surfaces critical and high-risk signals for further review.
- MP Allocation Insights: Supports exploration of allocation-related records and financial patterns.
- Project Monitoring: Provides a view of monitored development works.
- Verification Desk: Supports review and verification workflows.
- Explainable Risk Analysis: Presents risk-related indicators to help users understand why a record may need attention.
📊 Demonstration Dataset
The currently deployed demonstration environment contains:
Dataset	Records
MP Allocation Records	543
Monitored Projects / Works	200


These figures describe the demonstration data currently loaded in the deployed application; they should not be interpreted as the complete official MPLADS dataset.
🖥️ Live Application
👉 Open Ledger-Lens Live Demo

The deployed application includes:
- Dashboard overview
- Risk distribution
- State-level summaries
- Risk alerts
- Project monitoring
- MP allocation insights
- Verification desk
Deployment endpoints
Component	URL
Frontend	ledger-lens-peach.vercel.app
Backend API	ledger-lens-api-sj93.onrender.com
API health check	Open health endpoint


🧠 Machine Learning Approach
Ledger-Lens uses Isolation Forest, an unsupervised machine learning algorithm commonly used for anomaly detection.

At a high level, the workflow is:
1. Load and prepare project and allocation data.
2. Process relevant features for analysis.
3. Apply the anomaly detection model.
4. Identify records with unusual patterns.
5. Present risk indicators through the application dashboard.
An anomaly is a signal for further review—not proof of fraud, corruption, or wrongdoing. Results should be interpreted alongside source records and human verification.
🏗️ System Architecture
```mermaid
flowchart TD
    A[User] --> B[Next.js Frontend]
    B --> C[FastAPI REST API]
    C --> D[Data Processing]
    D --> E[Isolation Forest]
    C --> F[(PostgreSQL Database)]
    E --> G[Risk Indicators and Alerts]
    F --> H[Dashboard Analytics]
    G --> H
    H --> B
```
🛠️ Technology Stack
Layer	Technologies
Frontend	Next.js, React, TypeScript
Backend	Python, FastAPI
Database	PostgreSQL, SQLAlchemy
Machine Learning	Scikit-learn, Isolation Forest
Data Analytics	Pandas, NumPy
Integration	REST APIs
Frontend Deployment	Vercel
Backend Deployment	Render


📁 Repository Structure
Ledger-Lens/
│
├── backend/          # FastAPI backend and API services
├── frontend/         # Next.js frontend application
├── data/             # Project datasets
├── docs/             # Project documentation
├── models/           # Machine learning model resources
├── notebooks/        # Data analysis and experiments
│
├── .gitignore
└── README.md
⚙️ Run Locally
Prerequisites
- Python 3.x
- Node.js and npm
- Git
- PostgreSQL, if using a PostgreSQL-backed local configuration
1. Clone the repository
git clone https://github.com/nitinjaiswal-tech/Ledger-Lens.git
cd Ledger-Lens
2. Configure and start the backend
cd backend
pip install -r requirements.txt
Set the backend environment variables required by the project configuration (including the database connection and secret key). Do not commit credentials or .env files to Git.

Start the API:
uvicorn app.main:app --reload
The backend will be available at:
http://127.0.0.1:8000
Health endpoint:
http://127.0.0.1:8000/api/health
3. Configure and start the frontend
Open a second terminal at the repository root:
cd frontend
npm install
Create frontend/.env.local with:
NEXT_PUBLIC_API_URL=http://127.0.0.1:8000/api
Start the frontend:
npm run dev
Open:
http://localhost:3000
Note: The backend must be configured with a working database and the required environment variables. Check the backend configuration files for the exact variable names and values needed in your local environment.

☁️ Deployment
The current hosted setup uses:
- Vercel for the Next.js frontend.
- Render for the FastAPI backend.
- PostgreSQL for persistent application data.
The Render free service may take time to respond after a period of inactivity.
🎯 Project Objectives
- Improve visibility into MPLADS allocation and project information.
- Identify unusual financial and project-level patterns.
- Help prioritize records for review.
- Support verification through risk indicators and accessible data views.
- Encourage transparent, evidence-based, human-led decision-making.
🔮 Future Enhancements
- Additional anomaly detection and validation techniques.
- More detailed explanations for individual risk indicators.
- Automated report generation.
- Expanded project progress monitoring.
- Integration of additional verified data sources.
- More detailed district- and constituency-level analytics, where suitable data is available.
👨‍💻 Author
Nitin Jaiswal
B.Tech Computer Science & Engineering Student
- GitHub: @nitinjaiswal-tech
- LinkedIn: Nitin Jaiswal
<p align="center">
  <strong>Building Intelligent Solutions for a Transparent and Accountable India 🇮🇳</strong>
</p><p align="center">
  ⭐ If you find this project useful, consider giving the repository a star.
</p>
