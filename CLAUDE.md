# CLAUDE.md

Context for Claude Code sessions working in this repo.

## What this is

A session-planning and homework-help app for tutors (starting with K-12 physics tutoring).
It is Jaeson's portfolio project for December 2026, built to help land an internship or
first SWE job (UGA CS, graduating Spring 2027). The goal is a real, deployed app that real
tutors use, not a demo.

Read these before larger changes:
- [docs/vision.md](docs/vision.md): the product, users, and core features
- [docs/plan.md](docs/plan.md): the December schedule and what's in or out of scope
- [docs/tutor-interviews.md](docs/tutor-interviews.md): notes from tutor interviews (in progress)

## Stack

| Part | Tech |
|---|---|
| Backend | Java 25, Spring Boot 4.2 (Spring MVC), Maven wrapper, in `backend/` |
| Frontend | React 19, TypeScript, Vite, in `frontend/` |
| Database | PostgreSQL (not wired up yet: JPA/Postgres deps still need adding) |
| Deploy | AWS (exact services to be decided in the Dec 29 week) |

Base Java package: `com.jryu0519.backend`.

## Commands

Run from the repo root on Windows (PowerShell).

```powershell
# Backend
cd backend; .\mvnw.cmd spring-boot:run
cd backend; .\mvnw.cmd test

# Frontend
cd frontend; npm install
cd frontend; npm run dev
cd frontend; npm run build
cd frontend; npm run lint
```

## Environment notes

- Windows 11 machine. The repo lives under OneDrive (`Desktop\Projects\tutor-app`), so
  OneDrive sync can lock or churn files in `node_modules/` and `target/`. If builds act
  strangely, suspect OneDrive first.
- PATH has had problems with Java and PowerShell before. If `java` or `mvnw` fails, check
  `java -version` and `JAVA_HOME` before debugging the code.
- Secrets go in `.env` or `application-local.properties`, both gitignored. Never commit them.

## Working rules

- Ask Jaeson before committing or pushing anything.
- Keep the UI minimal and focused on "what do I do right now". Don't add screens or
  settings that aren't in the vision or plan without asking.
- Prefer simple, readable code that Jaeson can explain in an interview over clever
  abstractions. This is a portfolio piece: clarity matters as much as features.
- Write tests for backend business logic (session planning, struggle tracking, re-quiz
  selection).
