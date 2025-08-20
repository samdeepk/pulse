---
applyTo: '**'
---

# Copilot Instructions for Pulse Codebase

## Big Picture Architecture

- The repo is organized into major components:
  - `backend/`: Python code for parsing and managing course materials.
  - `api/`: Node.js server for API endpoints.
  - `web/`: React web application.
  - `mobile/`: React Native mobile application.
  - `firebase/`: Firebase configuration and Cloud Functions.
  - `.github/workflows/`: CI/CD pipelines (GitHub Actions).
  - `prompts/`: Markdown logs of all agent-driven prompts and generated code.

## Agent Workflow Requirements

- **For every code change made by an AI agent:**
  - Create or update a markdown file in `prompts/` documenting:
    - The prompt/question.
    - The generated code or summary of changes.
    - Date of change.
  - Use sequential filenames (e.g., `003-new-feature.md`) for each new prompt.
  - Example format:
    ```markdown
    # Prompt: [Short Description]
    **Date:** YYYY-MM-DD
    **Prompt:** [Full prompt]
    **Generated Code/Changes:** [Summary or code]
    ```

## Project-Specific Patterns

- Python backend dependencies are managed via `requirements.txt`.
- Node.js and frontend dependencies use `package.json`.
- Firebase deploys are managed via GitHub Actions (`firebase-deploy.yml`).
- All architectural changes should be reflected in the corresponding component’s README.

## Integration Points

- Frontend apps communicate with the Node.js API.
- Firebase handles hosting, authentication, and optional serverless functions.

## Example Files

- See `prompts/002-create-skeleton.md` for a sample prompt log.
- Reference `backend/requirements.txt`, `api/package.json`, and `firebase/firebase.json` for dependency management patterns.

---

**Always update the `prompts/` folder for every agent-driven code change.**  
If unsure about the prompt logging format, review recent files in `prompts/`.
