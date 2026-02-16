# InternPal – Job & Internship Tracker (Full‑Stack)

InternPal is a full‑stack web application that helps you **find, apply for, and track** internships and jobs in one place.  
It combines a FastAPI backend with a modern React + Tailwind dashboard so you can manage your own saved positions and also **discover live remote opportunities and apply directly from the app.**

---

## Why this project is interesting

- Built as a **real-world, production-style** full‑stack app (not just a toy TODO list).
- Demonstrates skills that are directly useful in an internship:
  - REST API design & authentication
  - Integration with a third‑party jobs API (Remotive)
  - React + Tailwind component-based UI
  - State management, data fetching, and UX considerations
- Shows the complete developer workflow:
  - Local development with virtual environments & npm
  - Git & GitHub version control
  - Clear documentation and project structure

---

## Core Features

### 1. Authentication & Protected Data

- Email + password login with JWT-based authentication.
- Access token stored in `localStorage` for authenticated requests.
- Protected endpoints for managing your own jobs and applications.

### 2. Personal Job & Internship Tracker (Backend‑Managed)

- Create and list your own jobs/internships with:
  - Company name
  - Role / position title
- Useful for tracking:
  - Campus drives
  - Referral-based opportunities
  - Off-campus internships you find on LinkedIn, etc.

### 3. Live Remote Jobs & Internships (Remotive Integration)

- Integrated with your own FastAPI `/external-jobs` endpoint that fetches data from the **Remotive API**.
- Search by:
  - Keywords (e.g. *React intern*, *backend junior*)
  - Category (Software Development, Design, Product, etc.)
- For each result, you can:
  - View company, location, type, salary (if available)
  - **Open the original posting and apply directly**
  - Click **“Apply & Save”** to save that application into your own tracker

> This makes InternPal not just a tracker, but also a place where you can **discover and apply for real jobs and internships from inside the app.**

### 4. Applications Timeline

- Every time you click **“Apply & Save”** on an external job:
  - The application is saved in the backend via `/applications/from-external`.
- Applications list shows:
  - Job title, company, location
  - Source (e.g. `remotive`)
  - Link back to the original posting
  - Timestamp of when you applied
- Helps you answer “Where all have I applied?” in seconds.

### 5. Modern, Animated Dashboard UI

- Built with **React (Vite)** and **Tailwind CSS**.
- Dark, responsive dashboard layout:
  - Login panel
  - My Saved Jobs panel
  - External Jobs search grid
  - My Applications list
- Subtle but clear animations:
  - Page fade-in when the app loads
  - Cards lift, scale, and glow on hover for better user feedback

---

## Tech Stack

**Frontend**

- React (Vite)
- Tailwind CSS
- Modern, component-based architecture

**Backend**

- FastAPI
- Uvicorn
- JWT authentication
- Integration with Remotive jobs API via a dedicated `/external-jobs` endpoint

**Tooling**

- Python virtual environment + `requirements.txt`
- npm scripts (`npm run dev`, `npm run build`)
- Git & GitHub for version control

---

## Project Structure

```bash
internpal-job-tracker/
├─ backend/     # FastAPI app: auth, jobs, external jobs, applications
└─ frontend/    # React + Vite + Tailwind dashboard UI
