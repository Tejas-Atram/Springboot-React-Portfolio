# Springboot-React-Portfolio

# Portfolio (React + Spring Boot)

A personal portfolio web app with a React (Vite) frontend and a Spring Boot backend — a full-stack setup where the frontend (client/portfolio) provides the UI and the backend (server/portfolio) implements the API.

### Stack
- Language(s): JavaScript (React) and Java (Spring Boot / Maven)
- Framework / runtime:
  - Frontend: Vite + React
  - Backend: Spring Boot (Maven)
- Notable libraries / tools: Vite, React, Maven, Spring Boot, Maven Wrapper (mvnw)

## Project layout
```
client/portfolio/                 # Vite + React app (UI)
  index.html
  package.json
  package-lock.json
  vite.config.js
  public/                         # static assets
  src/
    main.jsx                      # app entry
    App.jsx                       # top-level React component
    store.js                      # simple client-side state / store
    index.css, App.css
    componants/                   # many UI components (about, projects, skills, nav, footer, etc.)
    features/
      toggleModify.js             # feature module
      user.js                     # user helper / feature
server/portfolio/                 # Spring Boot backend (Maven)
  pom.xml
  mvnw, mvnw.cmd                  # Maven wrapper
  .mvn/
  src/
    main/                         # application source (controller, service, models expected here)
    test/                         # tests
```

How it fits together:
- The React app in client/portfolio is the user-facing site. It uses components under src/componants/ and feature helpers in src/features/.
- The Spring Boot app in server/portfolio provides the backend API and runs independently (Maven project). In development the frontend calls the backend API (typically localhost:8080) to fetch/update data.

## Quick start — run locally

Prerequisites
- JDK (11+) installed (or compatible Java for the Spring Boot version used)
- Node.js (14+) and npm
- Git (to clone)

Start the backend (Spring Boot)
```bash
# from repository root
cd server/portfolio

# using the included Maven wrapper (no separate Maven install required)
# Run in dev mode
./mvnw spring-boot:run

# Or build and run the packaged jar
./mvnw -DskipTests package
java -jar target/*.jar
```

Start the frontend (Vite + React)
```bash
cd client/portfolio

# install dependencies
npm install

# run development server (Vite)
npm run dev

# build for production
npm run build
```

Environment / configuration notes
- The frontend is a Vite app: environment variables exposed to client code should use the VITE_ prefix (e.g. VITE_API_URL).
- By default a Spring Boot app runs on port 8080. If the frontend calls APIs, set the frontend API base (VITE_API_URL or similar) to point to the backend URL, e.g.:
  - VITE_API_URL=http://localhost:8080
- The repo includes the Maven wrapper (mvnw) so Maven is not strictly required on developer machines.

## Development tips
- Frontend:
  - Primary files to inspect: client/portfolio/src/main.jsx, client/portfolio/src/App.jsx, client/portfolio/src/store.js.
  - Lots of UI is organized into component folders (about, projects, skills, nav, footer, etc.). Modify or extend those to change UI sections.
  - Feature helpers live in client/portfolio/src/features/ (for example toggleModify.js and user.js).
- Backend:
  - Project is a standard Maven + Spring Boot structure (server/portfolio/pom.xml and src/main).
  - Use the Maven wrapper to build and run quickly.
  - If you serve the frontend from the backend in production, you can copy the frontend build output into backend static resources or configure a reverse proxy.

## Tests
- Backend tests (if any) should be under server/portfolio/src/test and run via Maven:
  ./mvnw test
- Frontend tests depend on what’s configured in package.json. If present, run:
  npm test

## Contributing
- Fork the repo, create a feature branch, make changes, and open a pull request.
- Keep client and server changes separated where possible (frontend UI changes in client/portfolio, API or model changes in server/portfolio).

## Troubleshooting
- If the frontend cannot reach the backend, confirm the backend is running and that the frontend’s API base URL points to the correct host/port (check Vite env variables).
- Use the Maven wrapper (./mvnw) if you don’t have Maven installed.
- If ports conflict, change Spring Boot server.port or the frontend dev server port in vite.config.js.

## Files & places to look first
- client/portfolio/src/App.jsx — main React UI
- client/portfolio/src/main.jsx — app entry (where the app is mounted)
- client/portfolio/src/store.js — client-side state management
- client/portfolio/src/features/toggleModify.js and user.js — feature helpers
- server/portfolio/pom.xml — backend dependencies and build configuration
- server/portfolio/src/main — backend application source

## License
No license file detected. Add a LICENSE file if you want to open-source this project or define reuse terms.

## Try asking
- "Where in client/portfolio is the API base URL configured and how can I change it to VITE_API_URL=http://localhost:8080?"
- "What controllers and endpoints exist under server/portfolio/src/main and which ones the frontend expects to call?"
- "Can you add a brief CONTRIBUTING.md that explains how to run frontend and backend together and how to set environment variables?"

If you want, I can produce a ready-to-use README.md file formatted for this repository (including example env variable values and an optional CONTRIBUTING.md or Dockerfile).
