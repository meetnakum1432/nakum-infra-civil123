# Production Deployment Guide - Nakum Infrastructure

Follow these instructions to publish your Next.js frontend and Django backend to production servers.

---

## 1. Deploying the Django Backend

You can host the Django API on cloud services like **Render**, **Heroku**, or a **VPS (DigitalOcean / Linode)**.

### A. Environment Configuration
Create a `.env` file in your production environment (or configure these keys in your hosting provider's dashboard):
```env
DEBUG=False
SECRET_KEY=your-secure-production-random-key
ALLOWED_HOSTS=api.yourdomain.com,your-app.render.com
DATABASE_URL=postgres://db_user:db_password@db_host:5432/db_name
```

### B. Database Migration (PostgreSQL)
Ensure `psycopg2-binary` is listed in your `requirements.txt` (already added). When your host connects to your PostgreSQL instance, execute migrations:
```bash
python manage.py migrate
python populate_data.py
```
This sets up your tables and instantiates your admin login credentials:
* **Admin Username**: `mit143`
* **Admin Password**: `dad143`

---

## 2. Deploying the Next.js Frontend

The easiest way to deploy the frontend is on **Vercel** (the creators of Next.js).

### A. Build Command & Directory
* **Build Command**: `npm run build`
* **Output Directory**: `.next`

### B. Environment Variables
In the Vercel dashboard, add the following environment variable to link with your live Django API:
* Name: `NEXT_PUBLIC_API_URL`
* Value: `https://api.yourdomain.com` (your hosted Django backend URL)

---

## 3. Production Checks
1. **WhatsApp Linking**: The floating WhatsApp bubble is mapped to your primary number `+91 97730 05739` and triggers pre-filled messages.
2. **Contact Email**: Inquiries submit to the API and fall back safely to your email `meet.nakum1432@gmail.com` if needed.
3. **Local SEO Pages**: Prerendered routes are fully functional under `/seo/...` and `/city/...`.
