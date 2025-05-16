## 1. High-Level Structure

formul.ai is a **microservices-based platform** for building, managing, and analyzing dynamic surveys using local AI models.  
It is composed of several main components:

- **Frontend**: React + TypeScript (Vite, MUI)
- **Survey Service**: Java Spring Boot (handles survey CRUD, answers, schema, etc.)
- **Processing Service**: Python FastAPI (handles AI analysis of survey data)
- **Gateway**: API gateway (serves Swagger UI, routes requests)
- **Database**: PostgreSQL (shared by services)
- **AI Model Service**: Runs local LLMs (e.g., via Ollama in Docker)

---

## 2. Component Breakdown

### Frontend
- Located in `frontend/`
- Built with React, TypeScript, Vite, and Material UI
- Provides UI for survey creation, response, and admin panel
- Communicates with backend services via REST APIs

### Survey Service
- Located in `survey/`
- Java Spring Boot microservice
- Handles:
  - Survey definitions (schema as JSON)
  - Survey answers (responses)
  - Survey tasks (units of work)
- Exposes OpenAPI docs (Swagger UI)
- Uses Flyway for DB migrations

### Processing Service
- Located in `processing/`
- Python FastAPI microservice
- Handles:
  - Orchestrating AI analysis of survey responses
  - Communicating with local LLMs (via Ollama)
  - Storing analysis results in the database

### Gateway
- Serves as the API entrypoint and documentation hub
- Hosts Swagger UI for both Survey and Processing APIs

### Database
- PostgreSQL instance (shared by services)
- Managed via Docker Compose
- Schema migrations handled by Flyway (Survey Service)

### AI Model Service
- Runs local LLMs using [Ollama](https://ollama.com/) in a Docker container
- Used by the Processing Service for AI-powered analysis

---

## 3. Communication Flow

1. **User interacts with the Frontend** (e.g., fills out a survey)
2. **Frontend calls Survey Service** to fetch or submit survey data
3. **Survey Service stores/retrieves data** in PostgreSQL
4. **Processing Service** is triggered to analyze responses using a local LLM
5. **Processing Service stores results** back in the database
6. **Frontend displays results** to the user

---

## 4. DevOps & CI/CD

- **Docker Compose** orchestrates all services for local/dev environments
- **GitHub Actions** for CI:
  - Linting, testing, and dependency checks for each service
  - See `.github/workflows/formulaai-ci.yml`

---

## 5. Key Technologies

- **Frontend**: React, TypeScript, Vite, MUI
- **Backend**: Spring Boot (Java), FastAPI (Python)
- **AI**: Local LLMs via Ollama
- **Database**: PostgreSQL
- **Containerization**: Docker, Docker Compose
- **Testing**: JUnit, pytest, React Testing Library (planned)

## 6. Authorization service (planned) 

- [Auth overview](https://github.com/opendexcom/formul.ai/wiki/%F0%9F%94%90-Authentication-&-Authorization-Architecture-for-formul.ai)
- [Frontend auth description](https://github.com/opendexcom/formul.ai/wiki/%F0%9F%8E%AF-Frontend-Authentication-Integration-%E2%80%93-formul.ai)

