# GitHub Actions Container Demo

A small Node.js application with a Dockerfile and GitHub Actions workflow files. The repository is intended for practising automated application checks and container build steps.

## Run locally

```bash
npm install
node app.js
```

Check `app.js` for the port and available route.

## Repository guide

- `app.js` — Node.js application entry point.
- `Dockerfile` — container image definition.
- `.github/workflows/` — automation workflows.

Review the workflow YAML to see the exact triggers and jobs. Store any required credentials in GitHub Actions secrets rather than in source files.

## Project context

Learning/demo repository. No production service or deployment outcome is claimed.
