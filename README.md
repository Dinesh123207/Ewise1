<p align="center">
  <img src="./assets/readme-hero.svg" width="100%" alt="Ewise1 — Project Banner" />
</p>

# Ewise1 — Full-Stack JavaScript Web App

## Detailed Summary

React web application (`src/App.js`, `screens/`, `components/`, `blogs/`) paired with a `Backend/` folder. Integrates Bootstrap, Chart.js, Axios, EmailJS, and Multer.

## Architecture / Flow Diagram

```mermaid
flowchart LR
  UI["React App (src/screens, components, blogs)"] -->|"Axios / CORS"| BE["Backend/ API"]
  UI --> MAIL["EmailJS (@emailjs/browser)"]
  UI --> VIZ["Chart.js Visualizations"]
```

## Process Flow

```mermaid
flowchart LR
  A["1. User navigates screens/"] --> B["2. Axios calls Backend/ or EmailJS"]
  B --> C["3. Chart.js & Bootstrap render UI state"]
```

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend** | React, Bootstrap 5, Chart.js, Axios, EmailJS |
| **Backend** | `Backend/` (Node/Python files) |
| **Uploads** | Multer |

> **Note:** `node_modules/` is currently committed in the repo; add it to `.gitignore` to keep the repository lightweight.
