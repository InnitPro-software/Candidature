# Database Migration Guide - SQLite to PostgreSQL

## ⚠️ Important: Database Configuration Change

### What Happened:
- **Previous Config:** SQLite database (`db.sqlite3`)
- **Problem:** SQLite files are NOT deployed to Render (in .gitignore), so data was lost on each deployment
- **Solution:** Switch to PostgreSQL which persists on Render

### What Changed:
1. **settings.py** now uses `dj_database_url` to automatically detect:
   - **On Render:** Uses PostgreSQL via `DATABASE_URL` environment variable (provided by Render)
   - **Locally:** Falls back to SQLite for development

## 🔧 How to Configure on Render

### Step 1: Create PostgreSQL Database on Render

1. Go to your Render dashboard
2. Click **"New +"** → **"PostgreSQL"**
3. Configure:
   - **Name:** `recruitment-db` (or your preference)
   - **Database:** `recruitment` (or your preference)
   - **User:** Auto-generated
   - **Region:** Same as your web service
4. Click **"Create Database"**

### Step 2: Link Database to Your Web Service

1. Go to your **Web Service** settings
2. Scroll to **"Environment"** section
3. You should see `DATABASE_URL` already set (Render auto-adds it)
4. If not present, manually add:
   - **Key:** `DATABASE_URL`
   - **Value:** Copy from your PostgreSQL service's "Internal Database URL"

### Step 3: Verify Database Configuration

The settings.py will automatically:
- ✅ Use PostgreSQL if `DATABASE_URL` is set
- ✅ Use SQLite locally if `DATABASE_URL` is not set
- ✅ Handle SSL requirements for Render's PostgreSQL

### Step 4: Run Migrations

After setting up PostgreSQL:

1. Go to Render dashboard → Your Web Service
2. Click **"Shell"** tab
3. Run:
   ```bash
   python manage.py migrate
   ```
4. Create superuser:
   ```bash
   python manage.py createsuperuser
   ```

## 📊 Database Behavior Now

| Environment | Database | Data Persistence |
|-------------|----------|------------------|
| **Render (Production)** | PostgreSQL | ✅ Persists across deployments |
| **Local Development** | SQLite | ✅ Works for local testing |

## 🔄 Migrating Existing Data (If Needed)

If you have important data in a local SQLite database:

### Option 1: Export/Import via Django Admin
1. Export data from local SQLite
2. Deploy to Render with PostgreSQL
3. Import data via Django admin or fixtures

### Option 2: Use Django's dumpdata/loaddata
```bash
# Export from local
python manage.py dumpdata > data.json

# On Render (via Shell)
python manage.py loaddata data.json
```

## ✅ What This Fixes

- ✅ **Data Persistence:** Database persists across deployments
- ✅ **Production Ready:** PostgreSQL is proper production database
- ✅ **Scalability:** PostgreSQL handles more concurrent users
- ✅ **No Data Loss:** Data survives server restarts and deployments

## 🧪 Testing

After deployment:

1. **Create test data** on Render
2. **Redeploy** your service
3. **Verify data still exists** - it should! ✅

## 📝 Summary

**Before:** SQLite → Data lost on each deployment  
**After:** PostgreSQL → Data persists across deployments

Your database will now persist properly on Render! 🎉

