# Nakum Infrastructure & Civil Solutions (NICS)

A premium, enterprise-grade, SEO-optimized web application for Nakum Infrastructure & Civil Solutions, a leading contractor in Gujarat specializing in drainage, pipeline networks, roads, pools, and industrial civil works.

## Project Structure

* `/frontend`: Next.js 14+ application styled with Tailwind CSS, Lucide icons, and Framer Motion.
* `/backend`: Django + Django REST Framework API using SQLite (for local development) or PostgreSQL (for production).

## How to Run

### 1. Django Backend

1. Navigate to the backend directory:
   ```bash
   cd backend
   ```
2. Activate the virtual environment:
   ```bash
   .venv\Scripts\activate
   ```
3. Run migrations and start the server:
   ```bash
   python manage.py migrate
   ```
   ```bash
   python manage.py runserver
   ```
   The API will be available at `http://127.0.0.1:8000`.

### 2. Next.js Frontend

1. Navigate to the frontend directory:
   ```bash
   cd frontend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Run the development server:
   ```bash
   npm run dev
   ```
   The site will be available at `http://localhost:3000`.
