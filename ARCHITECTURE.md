# Architecture

## Approved Technology Stack

- Frontend: React.js, JavaScript, Vite, Tailwind CSS, React Router, Axios.
- Backend: Python, FastAPI, SQLAlchemy, Pydantic, REST APIs, JWT.
- Machine learning: Scikit-learn, Pandas, NumPy, Joblib.
- Generative AI: LLM API, retrieval-augmented generation, LangChain only when genuinely useful.
- Vector database: Qdrant.
- Relational database: MySQL.
- Multilingual: English, Hindi, and Gujarati.
- Voice: speech-to-text and text-to-speech.
- Development: Git, GitHub, Docker, Docker Compose, environment variables.

## Current Folder Structure

- `frontend/` — React/Vite application.
- `backend/app/` — FastAPI application code.
- `backend/tests/` — backend tests.
- `ml/data/` — local datasets and dataset metadata.
- `ml/models/` — trained model artifacts.
- `rag/knowledge/` — source documents and ingestion metadata.
- `docker/` — container-specific configuration.
- `docs/` — architecture and project documentation.
- `scripts/` — maintenance and developer scripts.

## Frontend Architecture

The frontend will use React Router for navigation, Axios for API calls, Tailwind CSS for styling, and reusable components for authentication, dashboard, assessment, results, history, and admin flows. No frontend implementation exists yet.

## Backend Architecture

The backend will use FastAPI routers, Pydantic schemas, SQLAlchemy models and repositories, JWT authentication, protected routes, and service layers for assessment, RAG, and administration. No backend implementation exists yet.

## ML Pipeline

The ML pipeline will validate dataset provenance and licensing, prevent leakage, train and compare Decision Tree, Naive Bayes, Logistic Regression, and Random Forest candidates, evaluate them with appropriate metrics, calibrate estimates where suitable, serialize the verified model with Joblib, and expose it through FastAPI.

## RAG Pipeline

The RAG pipeline will extract trusted PDF/TXT sources, chunk text, generate embeddings, index vectors in Qdrant with metadata, retrieve relevant evidence, call the LLM, return source-supported answers, and fall back when evidence is insufficient.

## Database Design

MySQL will store users, assessments, assessment results, consent records, and administrative metadata. SQLAlchemy will define schemas and ownership constraints. The detailed ER model will be added after the backend schema is implemented.

## API Contracts

API contracts will be documented after the backend routes are implemented and tested. The initial planned domains are authentication, user profile, assessment, history, chatbot/RAG, and administration.

## External Integrations

External integrations will include MySQL, Qdrant, an LLM API, translation services, speech-to-text, and text-to-speech. Secrets and service endpoints will be provided through environment variables.

## Current Implementation Status

The repository contains only the approved folder structure and project documentation. No application code or infrastructure configuration has been implemented or tested.

