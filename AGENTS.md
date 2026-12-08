# Investing Tracker

Investing Tracker is a full-stack application for managing investments, featuring a reactive Spring Boot backend and an Angular PWA frontend.

## Project Structure

- **`frontend/`**: Angular 22+ PWA web application.
- **`backend/`**: Spring Boot 4.1.2 reactive microservice (Java 25).

Detailed stack, commands, and architecture rules are loaded automatically by path via `.agents/rules/` (`frontend/**` and `backend/**`).

## Global Conventions

- **English Only for Code & Documentation**: Write all code identifiers (variables, functions, classes, types, file names), comments, commit messages, and technical documentation (including `AGENTS.md`, rules, skills, and project docs) in English.
- **Clean Architecture**: Strictly separate domain logic from infrastructure and UI.
- **Security**: Authentication follows an OTP (6 digits) flow with HttpOnly cookies for session security.
- **No Hardcoded Secrets or Fallback Credentials**: **NEVER** hardcode secrets, keys, tokens, passwords, or fallback default values for sensitive configuration (e.g., `${JWT_SECRET:default-value}` or placeholder keys) in `application.yml`, config files, or source code across any part of the project (backend, frontend, or scripts). Always reference environment variables without fallback secrets (e.g., `${JWT_SECRET}`) and **ask the user first** before introducing any new required environment variable or default configuration value.
- **No Unapproved Warning Suppressions**: **NEVER** add `@SuppressWarnings`, linter disable comments (`eslint-disable`, `// NOSONAR`, etc.), or compiler warning suppressions without explicitly consulting and getting approval from the user first. Always solve the underlying issue cleanly instead.
