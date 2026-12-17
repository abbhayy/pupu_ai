# Pupu.ai — AI Code Generation Platform

[**Live demo**](https://pupu-ai-rose.vercel.app/) · [API documentation](API_DOCUMENTATION.md) · [Developer portfolio](https://abbhayy.github.io/)

Pupu.ai converts natural-language programming prompts into code snippets using the Gemini API. The platform pairs a React interface with a documented Express REST API and relational data storage for generation history. It supports multiple programming languages, syntax-highlighted responses, and one-click copying.

## Product features

- Natural-language code generation across 10 supported languages: Python, JavaScript, TypeScript, C++, Java, Go, Rust, C#, PHP and Ruby.
- Syntax highlighting, copy-to-clipboard, and paginated generation history.
- User authentication and account-specific workflows.
- API input validation, error handling, and Swagger documentation.

Generated code should be reviewed and tested before use in production. The live demo may take longer to respond if the hosted backend is waking from a cold start.

## Architecture

| Layer | Responsibility | Technologies |
| :-- | :-- | :-- |
| Frontend | Prompt input, language selection, syntax highlighting, history and authentication UI | React, Vite, Tailwind CSS, Axios, Prism.js |
| Backend | API routing, validation, authentication, generation and history services | Node.js, Express, Sequelize |
| AI integration | Generates code from the user prompt and chosen language | Google Gemini API |
| Database | Stores users, supported languages and generation records | PostgreSQL or MySQL |

### Data model

The relational schema separates users, programming languages and code generation records. Generations reference a language and, where applicable, a user. This structure supports consistent data storage and paginated generation history.

![Database schema diagram](docs/screenshots/db-schema-diagram.png)

## Local setup

Prerequisites: Node.js and npm, PostgreSQL or MySQL, and a Gemini API key. Create your own empty local database before starting the backend.

~~~bash
git clone https://github.com/abbhayy/pupu_ai.git
cd pupu_ai
~~~

### Backend

~~~bash
cd backend
npm ci
cp .env.example .env
~~~

Update backend/.env using the provided template. Set DATABASE_URL to your local database, GEMINI_API_KEY to your own key, and JWT_SECRET to a long random value. Set PORT=5000 and CORS_ORIGIN=http://localhost:5173 for local development. Keep the rate-limiting settings from the template unless you need to adjust them.

~~~bash
npm run migrate
npm run dev
~~~

The backend defaults to http://localhost:5000. Swagger UI is available at http://localhost:5000/api-docs after the API starts.

### Frontend

In a second terminal from the project root:

~~~bash
cd frontend
npm ci
~~~

Create frontend/.env with:

~~~env
VITE_API_URL=http://localhost:5000
~~~

~~~bash
npm run dev
~~~

Open http://localhost:5173. Keep all provider keys and database credentials server-side and out of Git.

## API overview

- POST /api/generate — submit a code generation request.
- GET /api/history — retrieve generation history with pagination options.
- Swagger UI — /api-docs on the running backend.

See [API_DOCUMENTATION.md](API_DOCUMENTATION.md) for detailed request and response examples.

## Build and verification

- Run npm run build from frontend/ to produce the Vite production bundle.
- The backend is plain JavaScript; use npm start from backend/ for the server.
- Verify startup, authentication, prompt generation, syntax highlighting and history pagination using local development credentials.
- When adding automated integration tests, use a dedicated development database and mock or test provider credentials, never production secrets.

The setup and commands are based on the repository configuration and package scripts; end-to-end testing requires a configured database and AI provider.

## Further documentation

- [API reference](API_DOCUMENTATION.md)
- [Setup notes](SETUP.md)
- [Backend deployment guide](backend/DEPLOYMENT_GUIDE.md)
- [Fix summary](FIX_SUMMARY.md)

## Future improvements

- Add automated API tests for authentication, validation and pagination.
- Add CI checks for frontend builds and backend tests.
- Evaluate cursor-based pagination for very large history collections.

Built by [Abhay Kumar Saini](https://github.com/abbhayy).
