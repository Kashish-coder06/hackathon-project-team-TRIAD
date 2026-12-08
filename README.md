# Raasta Civic Platform

A team hackathon project exploring civic technology through a React/Vite web interface and a companion Streamlit application. A hosted demo is available below; the repository also includes Supabase integration files.

**Live demo:** [Open the Streamlit demo](https://hackathon-project-team-triad-5jddxnsivxmouav55uwfc7.streamlit.app/)

## Project overview

Raasta is a civic-tech prototype built by team TRIAD. It brings together a web interface and a Python application to demonstrate a community-focused digital product. This repository documents the prototype implementation; confirm feature availability in the running demo before relying on it for real-world reporting or services.

## Technology

- **Web interface:** React 18, TypeScript, Vite, Tailwind CSS
- **Maps and icons:** Leaflet, Lucide React
- **Backend integration:** Supabase JavaScript client
- **Python application:** Streamlit

## Run the web interface

Requirements: Node.js and npm.

```bash
git clone https://github.com/Kashish-coder06/hackathon-project-team-TRIAD.git
cd hackathon-project-team-TRIAD
npm install
```

If the web interface needs environment settings, copy `.env.example` to `.env` and fill in the required values locally. Do not commit `.env` or paste real credentials into issues, screenshots, or logs.

Start the development server:

```bash
npm run dev
```

Create and preview a production build:

```bash
npm run build
npm run preview
```

## Run the Streamlit application

Requirements: Python and pip.

```bash
python -m venv .venv
```

Activate the virtual environment, then install dependencies and start the app:

**Windows (PowerShell):**

```powershell
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
streamlit run app.py
```

**macOS/Linux:**

```bash
source .venv/bin/activate
python -m pip install -r requirements.txt
streamlit run app.py
```

Streamlit prints a local URL when the application starts.

## Repository structure

- `src/` — React and TypeScript application code.
- `public/` — static frontend assets.
- `supabase/` — Supabase-related project files.
- `scripts/` — project scripts.
- `app.py` — Streamlit application entry point.
- `package.json` — frontend scripts and dependencies.
- `requirements.txt` — Python dependencies.
- `.env.example` — environment-variable template; replace placeholders locally only.

## Screenshots and demo

The hosted Streamlit demo is linked above. No repository screenshots are currently included.

## Future improvements

- Document the intended user workflow and the capabilities of each app.
- Add screenshots and a short, privacy-safe demo walkthrough.
- Add setup notes for Supabase configuration and local development.
- Add automated tests for the frontend and Python application.

## Author

[Kashish Kumari](https://github.com/Kashish-coder06) — contributor to team TRIAD's hackathon repository.
