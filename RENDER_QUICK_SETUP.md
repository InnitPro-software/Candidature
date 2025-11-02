# Quick Render Deployment Setup

## Repository Status: ✅ READY FOR DEPLOYMENT

All required files are in place and configured correctly.

## Files Checklist:
- ✅ `requirements.txt` - All dependencies listed
- ✅ `runtime.txt` - Python 3.12.6 specified  
- ✅ `Procfile` - Gunicorn configured
- ✅ `settings.py` - Production-ready configuration

## Render Dashboard Configuration

### Step 1: Create Web Service
- Go to https://render.com → "New +" → "Web Service"

### Step 2: Connect Repository
- Connect GitHub → Select `timmygold343/Candidature-main`

### Step 3: Configure Service

**Name**: `recruitment-platform`

**Environment**: `Python 3`

**Build Command:**
```bash
pip install -r requirements.txt && python manage.py collectstatic --noinput
```

**Start Command:**
```
(Leave empty - Procfile will be used automatically)
```

Or manually:
```bash
gunicorn recruitment_platform.wsgi:application
```

### Step 4: Environment Variables

Add these in the Environment tab:

| Key | Value |
|-----|-------|
| `DJANGO_SETTINGS_MODULE` | `recruitment_platform.settings` |
| `SECRET_KEY` | `[Generate using: python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"]` |
| `DEBUG` | `False` |

**Optional (for production):**
- `DATABASE_URL` - If using PostgreSQL
- `ALLOWED_HOSTS` - Defaults already configured

### Step 5: Deploy Hook (Optional but Recommended)

In Advanced settings, add **Post-Deploy Command**:
```bash
python manage.py migrate
```

### Step 6: Save and Deploy

Click "Create Web Service" and wait for deployment.

## Post-Deployment

1. **Create Superuser**: Use Render Shell to run `python manage.py createsuperuser`
2. **Access Admin**: Visit `https://your-app.onrender.com/admin/`
3. **Verify**: Check that static files load correctly

## Troubleshooting

- **Build fails**: Check logs, ensure all dependencies in requirements.txt
- **Static files 404**: Verify collectstatic ran during build
- **Database errors**: Run migrations manually via Shell
- **App crashes**: Check logs for missing environment variables

## Notes

- Free tier spins down after 15 minutes of inactivity
- PostgreSQL recommended for production (can add Render PostgreSQL service)
- SSL certificates provided automatically by Render

