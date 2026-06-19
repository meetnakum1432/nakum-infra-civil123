# 🚀 Step-by-Step GitHub & Vercel Deployment Guide

This guide will help you upload your code to **GitHub** and publish your Next.js website live on **Vercel**.

---

## 🛠️ Step 1: Uploading to GitHub

To publish your website, you first need to push your project files to GitHub.

### A. Exclude Heavy Folders (Important!)
Make sure you **do NOT** upload the `node_modules` or `.venv` folders to GitHub. They are already listed in the `.gitignore` files, so Git will automatically ignore them.

### B. Push to GitHub using Git
Open **Git Bash**, **Command Prompt**, or **VS Code Terminal** inside the `gujarat-infra-civil` folder on your Desktop and run these commands:

1. **Initialize Git**:
   ```bash
   git init
   ```
2. **Add all files**:
   ```bash
   git add .
   ```
3. **Commit the changes**:
   ```bash
   git commit -m "Initial commit of Nakum Infra Redesign"
   ```
4. **Create a new repository on GitHub**:
   * Go to [github.com](https://github.com) and click **New Repository**.
   * Name your repository (e.g., `nakum-infra`).
   * Keep it **Public** or **Private** (Vercel works with both).
   * **Do not** check any boxes like "Add a README" or "Add .gitignore" (we already have them).
   * Click **Create repository**.
5. **Link your local project to GitHub & Push**:
   * Copy the commands shown on GitHub under "...or push an existing repository from the command line" and run them. They look like this:
   ```bash
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/nakum-infra.git
   git push -u origin main
   ```

---

## 🌐 Step 2: Deploying to Vercel (Frontend Website)

Once your code is on GitHub, Vercel will host your website for free and automatically redeploy it every time you push updates to GitHub.

1. **Sign Up / Log In to Vercel**:
   * Go to [vercel.com](https://vercel.com) and click **Sign Up**.
   * Choose **Continue with GitHub** to link your GitHub account.
2. **Import Your Repository**:
   * In the Vercel dashboard, click **Add New** -> **Project**.
   * Under "Import Git Repository", find your repository (e.g., `nakum-infra`) and click **Import**.
3. **Configure the Project**:
   * **Framework Preset**: Vercel will automatically detect **Next.js**.
   * **Root Directory**: Since your repository contains both `frontend` and `backend`, you need to set the **Root Directory** to `frontend`.
     * Click **Edit** next to "Root Directory".
     * Select the `frontend` folder and click **OK**.
   * **Environment Variables**:
     * Expand the **Environment Variables** section.
     * Add a variable with Name: `NEXT_PUBLIC_API_URL`
     * Set the Value to your hosted Django backend URL (e.g., `https://nakum-api.onrender.com` or whatever server you use for the backend). If you don't have a live backend yet, you can use the mock address `http://localhost:8000` or leave it blank for now.
4. **Deploy**:
   * Click the **Deploy** button.
   * Vercel will build your website (takes about 1-2 minutes) and give you a live public URL (e.g., `nakum-infra.vercel.app`)!

---

## 🔗 Step 3: Connecting a Custom Domain (Optional)
If you own a custom domain (like `nakuminfra.com`):
1. In your Vercel project, go to **Settings** -> **Domains**.
2. Type in your domain name and click **Add**.
3. Follow Vercel's instructions to add the **CNAME** or **A record** in your domain registrar's DNS settings (e.g., GoDaddy, Namecheap).
