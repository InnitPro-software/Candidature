# Deploying Django App to Render - Step-by-Step Guide

This guide will help you deploy the Candidature-main Django recruitment platform to Render.

## Prerequisites
- GitHub account with the repository `timmygold343/Candidature-main`
- Render account (sign up at https://render.com if needed)

## Deployment Steps

### Step 1: Go to Render Dashboard
1. Navigate to https://render.com
2. Sign in or create an account
3. Click on your dashboard

### Step 2: Create a New Web Service
1. Click the **"New +"** button in the top right
2. Select **"Web Service"** from the dropdown menu

### Step 3: Connect GitHub Repository
1. Click **"Connect GitHub"** or **"Connect account"**
2. Authorize Render to access your GitHub repositories
3. Search for and select the repository: **`timmygold343/Candidature-main`**
4. Click **"Connect"**

### Step 4: Configure Build & Deploy Settings

#### Basic Settings:
- **Name**: `recruitment-platform` (or your preferred name)
- **Region**: Choose closest to your users (e.g., `Oregon (US West)`)
- **Branch**: `main` (or your default branch)
- **Root Directory**: Leave empty (or specify if your Django project is in a subdirectory)

#### Build & Deploy Commands:

**Build Command:**
```bash
pip install -r requirements.txt
```

**Start Command:**
```bash
gunicorn recruitment_platform.wsgi:application
```

**Note**: The Procfile will automatically be used, so you can leave Start Command empty if Procfile is configured correctly.

### Step 5: Set Environment Variables

Click on **"Environment"** tab and add the following variables:

#### Required Environment Variables:

1. **DJANGO_SETTINGS_MODULE**
   - Key: `DJANGO_SETTINGS_MODULE`
   - Value: `recruitment_platform.settings`

2. **SECRET_KEY** (IMPORTANT: Generate a secure random key)
   - Key: `SECRET_KEY`
   - Value: Generate using Python:
     ```python
     from django.core.management.utils import get_random_secret_key
     print(get_random_secret_key())
     ```

3. **DEBUG** (Production setting)
   - Key: `DEBUG`
   - Value: `False`

4. **ALLOWED_HOSTS** (Optional - defaults are already configured)
   - Key: `ALLOWED_HOSTS`
   - Value: `your-app-name.onrender.com,*.onrender.com,onrender.com`

#### Optional Environment Variables:

- **DATABASE_URL**: If using PostgreSQL (Render provides this automatically)
- **REDIS_URL**: If using Redis for Celery
- **CLOUDINARY_CLOUD_NAME**: For media file storage
- **CLOUDINARY_API_KEY**: Cloudinary API key
- **CLOUDINARY_API_SECRET**: Cloudinary API secret
- **EMAIL_BACKEND**: Email configuration
- **EMAIL_HOST**: SMTP server
- **EMAIL_PORT**: SMTP port (usually 587)
- **EMAIL_HOST_USER**: SMTP username
- **EMAIL_HOST_PASSWORD**: SMTP password

### Step 6: Add Deploy Command (Post-Deploy Script)

In the **"Advanced"** section, add:

**Post-Deploy Command** (runs after each deployment):
```bash
python manage.py migrate
```

Or use the **"Deploy Hooks"** section:
- **Build Command**: `pip install -r requirements.txt && python manage.py collectstatic --noinput`
- **Deploy Command**: `python manage.py migrate`

### Step 7: Save and Deploy

1. Review all settings
2. Click **"Create Web Service"** or **"Save Changes"**
3. Render will start building your application
4. Monitor the build logs for any errors
5. Once deployed, your app will be available at: `https://your-app-name.onrender.com`

## Post-Deployment Steps

### 1. Create Superuser
After deployment, run:
```bash
# Via Render Shell (go to Shell tab in your service)
python manage.py createsuperuser
```

### 2. Verify Deployment
- Visit your app URL
- Check that static files are loading (CSS, JavaScript)
- Test user registration
- Test admin panel at `/admin/`

### 3. Set Up Database (if using PostgreSQL)
If you want to use PostgreSQL instead of SQLite:
1. In Render dashboard, create a **PostgreSQL** database
2. Copy the **Internal Database URL**
3. Add as environment variable: `DATABASE_URL`
4. Restart your service

### 4. Configure Custom Domain (Optional)
1. Go to your service settings
2. Click **"Custom Domains"**
3. Add your domain name
4. Update DNS records as instructed

## Troubleshooting

### Static Files Not Loading
- Ensure `STATIC_ROOT` is set correctly in settings.py
- Run `python manage.py collectstatic` during build
- Verify WhiteNoise middleware is in MIDDLEWARE

### Database Connection Errors
- Check DATABASE_URL environment variable
- Ensure database service is running
- Verify migrations have run

### Build Failures
- Check build logs for specific error messages
- Verify all dependencies in requirements.txt are correct
- Ensure Python version in runtime.txt matches Render's supported versions

### Application Crashes
- Check application logs in Render dashboard
- Verify all required environment variables are set
- Ensure SECRET_KEY is set and secure

## Important Notes

1. **Free Tier Limitations**: Render's free tier spins down after 15 minutes of inactivity
2. **Environment Variables**: Never commit sensitive keys to Git
3. **Database**: SQLite works for development, but PostgreSQL is recommended for production
4. **Static Files**: WhiteNoise is configured for serving static files without nginx
5. **SSL**: Render provides free SSL certificates automatically

## Quick Reference

**Required Files:**
- ✅ `requirements.txt` - Python dependencies
- ✅ `runtime.txt` - Python version (python-3.12.6)
- ✅ `Procfile` - Gunicorn command for web service
- ✅ `settings.py` - Configured for production

**Key Settings:**
- `DEBUG = False` in production
- `ALLOWED_HOSTS` includes Render domains
- WhiteNoise middleware configured
- Static files configured correctly

## Support

For issues with:
- **Render Platform**: Check Render documentation at https://render.com/docs
- **Django Deployment**: Check Django deployment checklist at https://docs.djangoproject.com/en/stable/howto/deployment/checklist/

