# Deploying Findly (Smart Campus Lost & Found) on Render + Neon PostgreSQL

This repository is configured for **one-click unified deployment** on **Render** backed by a serverless **Neon PostgreSQL** database (both items, users, audit logs, settings, and uploaded photos are persisted in Neon).

---

## Step 1: Create Your Neon PostgreSQL Database (Free)

1. Sign in at [https://neon.tech](https://neon.tech) and click **New Project**.
2. Name the project `findly-campus` (region: AWS Asia Pacific Singapore or US East — pick the same region as Render if possible) and choose PostgreSQL 16/17.
3. On the project Dashboard, click **Connect** and copy the **Connection string**, which looks like:
   ```text
   postgresql://neondb_owner:PASSWORD@ep-xxxx.ap-southeast-1.aws.neon.tech/neondb?sslmode=require
   ```
   > **Note:** You do NOT need to run any SQL scripts manually. `ml-service/storage_db.py` automatically creates all tables (`items`, `uploaded_images`, `users`, `system_settings`, `sent_notifications`, `audit_logs`) and seeds initial items on first startup.

---

## Step 2: Deploy on Render (Using `render.yaml` Blueprint or Web Service)

### Option A — Blueprint Deploy (Fastest)
1. Push your latest code to GitHub (already prepared with `render.yaml`).
2. Sign in at [https://dashboard.render.com](https://dashboard.render.com) -> **New +** -> **Blueprint**.
3. Connect your GitHub repository: `gopichand463/AI-Smart-Campus-Lost-Found`.
4. Render reads `render.yaml` automatically and prompts you for **`DATABASE_URL`**:
   - Paste your **Neon PostgreSQL connection string** from Step 1.
5. Click **Apply** and wait ~3–5 minutes for the build (frontend Vite bundle + Python ML backend).

### Option B — Manual Web Service Setup
If creating a **Web Service** manually in Render:
- **Runtime:** Python 3 (`PYTHON_VERSION=3.12.8`)
- **Build Command:**
  ```bash
  cd frontend && npm ci && npm run build && cd .. && pip install --upgrade pip && pip install -r ml-service/requirements.txt
  ```
- **Start Command:**
  ```bash
  uvicorn api:app --app-dir ml-service --host 0.0.0.0 --port $PORT --workers 1
  ```
- **Health Check Path:** `/api/health`
- **Environment Variables:**
  - `DATABASE_URL` = *(your Neon PostgreSQL connection string)*
  - `DISABLE_VISION_MODEL` = `0` *(if Render Free 512 MB RAM ever hits memory limit when loading MobileNetV2, change this to `1` — the app will stay online with TF-IDF + NLP + Random Forest fallback)*

---

## Step 3: Verify Deployment

1. Open `https://<your-service>.onrender.com/api/health` — confirm `"status": "online"` and `"database": "neon_postgres"`.
2. Open `https://<your-service>.onrender.com/` — sign in with `@gla.ac.in` or use **Operator Login** (`gopichandvemula22@gmail.com`).
3. Report an item with a photo from your phone camera — refresh or inspect Neon Console Tables (`items`, `uploaded_images`) to verify cloud persistence!
