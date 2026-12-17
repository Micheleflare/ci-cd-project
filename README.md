# Tech Quiz: CI/CD Pipeline

A full-stack coding quiz app (React, TypeScript, Node.js, MongoDB) set up with automated testing and deployment.

## What this project shows

- **Continuous integration:** GitHub Actions runs the Cypress test suite on every push to `main` (`.github/workflows/ci.yml`).
- **Continuous deployment:** when tests pass on `main`, a second workflow triggers a deploy to Render through a deploy hook stored as a GitHub secret (`.github/workflows/cd.yml`).
- **Component and end-to-end tests** with Cypress, using fixtures and mocked API calls.

## Run it locally

```bash
npm install          # installs server and client
npm run seed         # loads quiz questions
npm run develop      # server + client with hot reload
```

## Tests

```bash
npm run test-component   # Cypress component tests
npm test                 # Cypress end-to-end tests
npm run test-gui         # open the Cypress runner
```

## Tech

React, TypeScript, Vite, Node.js, Express, MongoDB, Cypress, GitHub Actions, Render.
