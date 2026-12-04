
# ACE – AI-Powered Study App

ACE is an AI-powered study platform designed to make learning more interactive, organized, and accessible. It helps students transform their study materials into structured learning resources through AI-powered content extraction, quizzes, flashcards, cheatsheets, and formula sheets.

The platform combines a web-based student dashboard, a Python FastAPI backend, Supabase PostgreSQL database, and Google Gemini AI integration into one unified learning environment.

---

## Problem Statement

Students often spend considerable time organizing study materials, preparing revision notes, creating practice questions, and managing different learning resources.

Traditional study methods can make revision time-consuming and inefficient.

ACE addresses this problem by providing a centralized platform that uses AI to transform study materials into structured and interactive learning resources.

## Objectives

- Simplify the process of organizing study materials.
- Generate structured study notes using AI.
- Create interactive quizzes for self-assessment.
- Generate flashcards for effective revision.
- Organize important concepts, definitions, and formulas.
- Provide a centralized dashboard for accessing study resources.
- Store and retrieve user study materials through an online database.
- Provide secure user authentication and session management.

---

## Features

### 1. Student Dashboard
- Centralized workspace for accessing study tools.
- Organized navigation between different application modules.
- Access to saved study materials.

### 2. AI-Powered Study Notes
- Extract important concepts from student notes.
- Generate structured explanations and definitions.
- Identify formulas and key takeaways.
- Organize extracted content for revision.

### 3. AI Quiz Generation
- Generate quizzes from provided study materials.
- Support configurable question counts.
- Support different difficulty levels.
- Evaluate submitted quiz answers.

### 4. Interactive Flashcards
- Generate flashcards from study materials.
- Organize questions and answers.
- Support revision through interactive learning.

### 5. Cheatsheet Generation
- Generate structured cheatsheets.
- Organize key concepts, definitions, formulas, and examples.
- Provide quick revision points.

### 6. Formula Sheets
- Generate categorized formula sheets.
- Display formulas, variable meanings, and examples.
- Organize mathematical and subject-related references.

### 7. Authentication
- User registration and login through Supabase Auth.
- User session management.
- Protected application access.
- User profile synchronization.

### 8. Study Library
- Save generated study sets and learning materials.
- Retrieve previously saved resources.
- Update and delete saved materials.

---

## Technology Stack

| Component | Technology |
|---|---|
| Frontend | HTML5, CSS3, JavaScript |
| Backend | Python, FastAPI |
| Database | Supabase PostgreSQL |
| Authentication | Supabase Auth |
| AI Integration | Google Gemini API |
| API Architecture | REST API |
| API Documentation | FastAPI Swagger UI |
| Deployment - Frontend | Vercel |
| Deployment - Backend | Render |
| Version Control | Git and GitHub |

---

## Frontend Architecture and Technologies

The frontend is developed using standard web technologies without a frontend application framework.

**Technologies:**
- HTML5 – Page structure and application components.
- CSS3 – Styling, layouts, and responsive interface design.
- JavaScript – Application logic, interactions, and API communication.
- Supabase JavaScript Client v2 – Authentication and database operations.

**Main frontend files:**

- `index.html` – Main landing page.
- `dashboard.html` – Student dashboard.
- `dashboard.css` – Dashboard styling.
- `dashboard.js` – Dashboard interactions and functionality.
- `login.html` – User login page.
- `login.css` – Login page styling.
- `signup.html` – User registration page.
- `auth.js` – Authentication and session management.
- `ace-db.js` – Supabase database operations.
- `ace-quiz.js` – Quiz functionality.
- `ace-flashcards.js` – Flashcard functionality.
- `ace-formula-sheets.js` – Formula sheet functionality.
- `supabase-client.js` – Supabase client initialization.

---

## Backend Architecture and Technologies

ACE uses Python FastAPI to provide backend services and handle communication between the frontend and AI services.

**Technologies:**
- Python – Backend programming language.
- FastAPI – REST API framework.
- Pydantic – Request validation and response models.
- PyJWT – JWT token handling.
- Cryptography – Secure quiz grading token handling.
- Google GenAI SDK – Gemini API integration.
- Python-dotenv – Environment variable management.

### Backend Responsibilities

- Receive and validate frontend requests.
- Verify Supabase access tokens.
- Process student-provided study materials.
- Communicate with Google Gemini.
- Generate quizzes, flashcards, cheatsheets, and formula sheets.
- Return structured JSON responses.
- Grade quiz submissions.

### Backend Entry Point

`backend/main.py`

The FastAPI application handles API routing, authentication dependencies, request validation, and AI service integration.

---

## Supabase Database Integration

ACE uses Supabase as its online database and authentication platform.

Supabase provides:
- PostgreSQL database.
- User authentication.
- Persistent storage of study materials.
- User-specific data retrieval.
- Database operations through the Supabase JavaScript client.
- Authentication-based access to protected resources.

### Database Tables

The application references the following tables:

| Table | Purpose |
|---|---|
| `profiles` | Stores user profile information. |
| `study_sets` | Stores study sets, source notes, subjects, and extracted content. |
| `generated_materials` | Stores generated quizzes, flashcards, cheatsheets, and formula sheets. |
| `quiz_attempts` | Stores quiz attempt information and results. |
| `subscriptions` | Stores user subscription information. |

### Study Sets Table

Important fields:

- `id`
- `user_id`
- `title`
- `subject`
- `source_text`
- `difficulty`
- `extracted_content`
- `created_at`
- `updated_at`

### Generated Materials Table

Important fields:

- `id`
- `user_id`
- `study_set_id`
- `title`
- `material_type`
- `content`
- `created_at`
- `updated_at`

Generated material types include:

- `quiz`
- `flashcard`
- `cheatsheet`
- `formula_sheet`

The application uses authenticated Supabase client operations to insert, retrieve, update, and delete user-specific records.

Database access must be protected through appropriate Supabase Row Level Security (RLS) policies.

---

## Authentication and Authorization

ACE uses Supabase Authentication for user registration, login, and session management.

### Authentication Workflow

1. A user registers using the signup page.
2. Supabase Auth processes the registration.
3. The user signs in using their credentials.
4. Supabase provides an authenticated user session.
5. The application maintains the session.
6. Protected backend APIs receive the user's access token.
7. FastAPI verifies the token before processing protected requests.

### Security Measures

- Supabase-managed authentication.
- Bearer token authentication for protected API endpoints.
- User-specific database queries.
- Server-side validation of authentication tokens.
- Environment-based configuration for sensitive credentials.

---

## API Endpoints and Documentation

The backend exposes REST API endpoints through FastAPI.

**Base URL:**

`https://ace-study-app.onrender.com`

### Available API Endpoints

| HTTP Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Returns API service information and available routes. |
| GET | `/health` | Checks backend health. |
| POST | `/api/extract` | Extracts concepts from study notes. |
| POST | `/api/generate-quiz` | Generates AI-powered quizzes. |
| POST | `/api/generate-flashcards` | Generates interactive flashcards. |
| POST | `/api/generate-cheatsheet` | Generates structured cheatsheets. |
| POST | `/api/generate-formula-sheet` | Generates formula sheets. |
| POST | `/api/quiz/grade` | Grades quiz submissions. |
| POST | `/api/quiz/check-answer` | Checks individual quiz answers. |

### API Authentication

All `/api/` endpoints require a valid Supabase user access token in the Authorization header.

Example:

```http
Authorization: Bearer YOUR_SUPABASE_ACCESS_TOKEN
```

### Example API Request

Generate a quiz:

```http
POST /api/generate-quiz
Content-Type: application/json
Authorization: Bearer YOUR_ACCESS_TOKEN
```

Request body:

```json
{
  "title": "Python Programming",
  "notes": "Python is a high-level programming language. It supports object-oriented programming, functions, loops, and data structures.",
  "question_count": 10,
  "difficulty": "mixed",
  "question_types": []
}
```

### API Documentation

Interactive API documentation is available through FastAPI Swagger UI:

https://ace-study-app.onrender.com/docs

---

## AI Integration Details

ACE integrates Google's Gemini API to generate structured learning resources from student-provided study materials.

### AI Model

| Property | Details |
|---|---|
| AI Provider | Google |
| AI Service | Gemini API |
| SDK | Google GenAI Python SDK |
| Configured default model | `gemini-2.0-flash` |
| Integration Type | Online AI API |
| Backend Integration | Python FastAPI |

The model is configurable using the `GEMINI_MODEL` environment variable. The production model configuration should be verified against the deployed backend environment.

### AI Integration Architecture

1. The student provides study notes through the frontend.
2. The frontend sends the request to the FastAPI backend.
3. FastAPI validates the request and verifies the user's access token.
4. The backend forwards the study material to the Gemini API.
5. Gemini processes the content and generates structured results.
6. The backend validates and formats the response.
7. The generated content is returned to the frontend.
8. Saved study materials can be stored in Supabase PostgreSQL.

### AI-Powered Functionalities

- Study concept extraction.
- Definition generation.
- Formula extraction.
- Quiz generation.
- Flashcard generation.
- Cheatsheet generation.
- Formula sheet generation.

### Official AI Documentation

Google Gemini API Documentation:

https://ai.google.dev/gemini-api/docs

Google AI Studio:

https://aistudio.google.com/

### AI Configuration

The backend uses the following environment variables:

- `GEMINI_API_KEY` – Google Gemini API key.
- `GEMINI_MODEL` – Configured Gemini model.

API keys must remain on the backend and must never be exposed in frontend code or committed to GitHub.

---

## Project Folder Structure

```text
ace-study-app/
│
├── assets/
│
├── backend/
│   ├── main.py
│   ├── auth.py
│   ├── config.py
│   ├── gemini_service.py
│   ├── quiz_service.py
│   ├── flashcard_service.py
│   ├── formula_sheet_service.py
│   ├── requirements.txt
│   ├── .env.example
│   └── README.md
│
├── frames/
│
├── sql/
│   ├── generated-materials-material-type-constraint.sql
│   ├── quiz-attempts-rls.sql
│   └── quiz-attempts-reference.sql
│
├── tests/
│
├── index.html
├── dashboard.html
├── dashboard.css
├── dashboard.js
├── login.html
├── login.css
├── signup.html
├── auth.js
├── ace-db.js
├── ace-quiz.js
├── ace-flashcards.js
├── ace-formula-sheets.js
├── supabase-client.js
├── supabase-config.example.js
├── pricing.html
├── payment.html
├── cinematic.css
├── cinematic.js
├── .gitignore
└── README.md
```

---

## Installation and Setup Instructions

### Prerequisites

- Python 3.10 or later.
- Visual Studio Code.
- Git.
- A Supabase account.
- A Google AI Studio API key.
- A modern web browser.

### 1. Clone the Repository

```bash
git clone https://github.com/mehaelangomani/ace-study-app.git
```

Navigate into the project directory:

```bash
cd ace-study-app
```

### 2. Configure the Supabase Frontend

Create a local configuration file by copying:

`supabase-config.example.js`

Rename the copy to:

`supabase-config.js`

Configure the following values:

```javascript
window.ACE_SUPABASE_URL = "YOUR_SUPABASE_PROJECT_URL";
window.ACE_SUPABASE_ANON_KEY = "YOUR_SUPABASE_PUBLISHABLE_KEY";
window.ACE_API_BASE_URL = "https://ace-study-app.onrender.com";
```

Use your Supabase project URL and publishable (anon) key.

Do not expose the Supabase service role key in frontend code.

### 3. Set Up the Backend

Navigate to the backend directory:

```bash
cd backend
```

Create a virtual environment:

```bash
python -m venv .venv
```

Activate it on Windows:

```powershell
.\.venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
pip install -r requirements.txt
```

### 4. Configure Backend Environment Variables

Copy `.env.example` to `.env` inside the backend directory.

Configure the required values:

```env
GEMINI_API_KEY=YOUR_GEMINI_API_KEY
GEMINI_MODEL=gemini-2.0-flash

SUPABASE_URL=YOUR_SUPABASE_PROJECT_URL

SUPABASE_JWT_SECRET=

CORS_ORIGINS=http://127.0.0.1:5500,http://localhost:5500

QUIZ_GRADING_SECRET=YOUR_PRIVATE_GRADING_SECRET
```

`SUPABASE_JWT_SECRET` is optional for legacy HS256 token verification when the Supabase URL is configured for JWKS-based verification.

Keep all secret values private.

### 5. Start the Backend Server

From the backend directory:

```bash
uvicorn main:app --reload --host 127.0.0.1 --port 8081
```

The backend will be available at:

`http://127.0.0.1:8081`

Swagger documentation:

`http://127.0.0.1:8081/docs`

Health endpoint:

`http://127.0.0.1:8081/health`

### 6. Run the Frontend

Open the project root directory in Visual Studio Code.

Use the Live Server extension to serve the frontend.

Open:

`index.html`

Make sure the frontend API base URL points to the running backend.

---

## Environment Variables Configuration

| Variable | Purpose |
|---|---|
| `GEMINI_API_KEY` | Google Gemini API authentication. |
| `GEMINI_MODEL` | Gemini model selection. |
| `SUPABASE_URL` | Supabase project URL. |
| `SUPABASE_JWT_SECRET` | Optional legacy JWT verification secret. |
| `CORS_ORIGINS` | Allowed frontend origins. |
| `QUIZ_GRADING_SECRET` | Server-side quiz grading token secret. |

Never commit `.env`, API keys, passwords, or service role credentials to GitHub.

---

## Application Screenshots

Add screenshots of the actual running application to a `screenshots/` directory.

### 1. Landing Page

![ACE Landing Page](screenshots/landing-page.png)

### 2. Student Dashboard

![ACE Student Dashboard](screenshots/dashboard.png)

### 3. AI-Generated Study Notes

![ACE Generated Study Notes](screenshots/generated-notes.png)

### 4. Quiz Generation

![ACE Quiz Generation](screenshots/quiz.png)

### 5. Flashcards

![ACE Flashcards](screenshots/flashcards.png)

### 6. Formula Sheets

![ACE Formula Sheets](screenshots/formula-sheets.png)

Replace these image paths with the actual screenshot filenames you add to the repository.

---

## Deployment Details

### Frontend

Platform: Vercel

Project URL:

https://ace-study-app-backend.vercel.app/

### Backend

Platform: Render

Backend URL:

https://ace-study-app.onrender.com

### API Documentation

https://ace-study-app.onrender.com/docs

### Database

Platform: Supabase PostgreSQL

Authentication: Supabase Auth

The frontend communicates with the backend through REST APIs and uses the Supabase client for authentication and database operations.

---

## Future Enhancements

- Improve mobile responsiveness across all application modules.
- Introduce advanced student performance analytics.
- Expand personalized AI-based learning recommendations.
- Add more interactive assessment features.
- Improve study progress tracking.
- Introduce additional learning and revision tools.
- Enhance accessibility and overall user experience.

---

## References and Documentation

- Google Gemini API: https://ai.google.dev/gemini-api/docs
- FastAPI Documentation: https://fastapi.tiangolo.com/
- Supabase Documentation: https://supabase.com/docs
- Supabase JavaScript Client: https://supabase.com/docs/reference/javascript
- PostgreSQL Documentation: https://www.postgresql.org/docs/
- Python Documentation: https://docs.python.org/3/

---

## Project Repository

GitHub:

https://github.com/mehaelangomani/ace-study-app

ACE – AI-Powered Study App

Developed as a student capstone project to explore AI integration, web application development, backend architecture, and database management.
