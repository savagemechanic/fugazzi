# 🚨 URGENT SECURITY FIXES REQUIRED

**Priority:** CRITICAL  
**Action Required:** IMMEDIATE

---

## ⚠️ THIS APPLICATION HAS CRITICAL SECURITY VULNERABILITIES

This document outlines the **immediate security actions** that must be taken before this application can be safely deployed or continue running in production.

---

## 🔥 CRITICAL - Fix Within 24 Hours

### 1. Exposed Secret Key (CRITICAL)
**File:** `fugazzi/settings.py` line 23

```python
# CURRENT - INSECURE:
SECRET_KEY = 'pm!5(@qck_@*pai_xyyw+mu=)oon35u!(f0lpbcqwfz@yh+nj='

# REQUIRED FIX:
# 1. Generate new secret key
# 2. Move to environment variable
# 3. Remove from git history
```

**Action Steps:**
```bash
# 1. Generate new secret key
python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"

# 2. Add to .env file (create if doesn't exist)
echo "SECRET_KEY=<your-new-secret-key>" >> .env

# 3. Add .env to .gitignore
echo ".env" >> .gitignore

# 4. Update settings.py
# from decouple import config
# SECRET_KEY = config('SECRET_KEY')

# 5. Remove from git history
git filter-branch --force --index-filter \
  "git rm --cached --ignore-unmatch fugazzi/settings.py" \
  --prune-empty --tag-name-filter cat -- --all
```

---

### 2. Exposed Database Password (CRITICAL)
**File:** `fugazzi/settings.py` lines 77-86

```python
# CURRENT - INSECURE:
DATABASES = {
    'default': {
        'PASSWORD': '1704444',  # ⚠️ EXPOSED
    }
}

# REQUIRED FIX:
# Move to environment variables
```

**Action Steps:**
```bash
# 1. Change database password immediately
sudo -u postgres psql
ALTER USER fugazziuser WITH PASSWORD 'new_secure_password_here';

# 2. Add to .env
echo "DB_PASSWORD=<new-secure-password>" >> .env

# 3. Update settings.py
# DATABASES = {
#     'default': {
#         'PASSWORD': config('DB_PASSWORD'),
#     }
# }
```

---

### 3. Debug Mode in Production (CRITICAL)
**File:** `fugazzi/settings.py` line 26

```python
# CURRENT - INSECURE:
DEBUG = True
ALLOWED_HOSTS = ['bitplug.biz', 'bitplug.ng', '41.87.94.239']  # Production hosts!

# REQUIRED FIX:
DEBUG = False  # Set to False immediately
```

**Risks if not fixed:**
- Exposes full stack traces to users
- Reveals sensitive configuration
- Shows SQL queries
- Lists all settings variables
- Provides system information to attackers

**Action Steps:**
```bash
# 1. Update settings.py immediately
# DEBUG = config('DEBUG', default=False, cast=bool)

# 2. Add to .env
echo "DEBUG=False" >> .env
```

---

### 4. Missing Error Handling (HIGH)
**File:** `fugazzi/views.py` - all views

**Risks:**
- Application crashes expose stack traces
- Database errors leak information
- User input not validated

**Quick Fix for watch() view:**
```python
from django.shortcuts import get_object_or_404

def watch(request, tab, title):
    try:
        if table == 'shows':
            entry = get_object_or_404(Series, title=title)
            season = get_object_or_404(Season, series=entry, title=season_no)
            episode = get_object_or_404(Episodes, season=season, title=episode_no)
            link = episode.links.link
        elif table == 'movies':
            entry = get_object_or_404(Movies, title=title)
            link = entry.links.link
        
        # Validate URL before using
        from django.core.validators import URLValidator
        from django.core.exceptions import ValidationError
        validator = URLValidator(schemes=['http', 'https'])
        try:
            validator(link)
        except ValidationError:
            return render(request, 'error.html', {'error': 'Invalid video link'})
            
        # ... rest of code
    except Exception as e:
        logger.error(f"Error in watch view: {str(e)}")
        return render(request, '500.html', status=500)
```

---

## 📋 Security Checklist

### Immediate Actions (Today)
- [ ] Set `DEBUG = False` in production
- [ ] Move `SECRET_KEY` to environment variable
- [ ] Change database password
- [ ] Move database credentials to environment variables
- [ ] Add `.env` to `.gitignore`
- [ ] Remove secrets from git history
- [ ] Add basic error handling to all views
- [ ] Restart application with new configuration

### This Week
- [ ] Install and configure `python-decouple` or `django-environ`
- [ ] Update all views to use `get_object_or_404()`
- [ ] Add URL validation for all external links
- [ ] Implement proper logging
- [ ] Add try-except blocks to all views
- [ ] Create custom error pages (404.html, 500.html)
- [ ] Review and update `ALLOWED_HOSTS` list
- [ ] Enable HTTPS if not already enabled
- [ ] Add security middleware settings:
  ```python
  SECURE_SSL_REDIRECT = True
  SESSION_COOKIE_SECURE = True
  CSRF_COOKIE_SECURE = True
  SECURE_BROWSER_XSS_FILTER = True
  SECURE_CONTENT_TYPE_NOSNIFF = True
  X_FRAME_OPTIONS = 'DENY'
  ```

### This Month
- [ ] Plan Python 2 → Python 3 migration
- [ ] Plan Django 1.10 → Django 4.2 LTS upgrade
- [ ] Implement Content Security Policy
- [ ] Add rate limiting
- [ ] Implement input validation across the board
- [ ] Security audit of all user inputs
- [ ] Review file upload security (if applicable)
- [ ] Implement proper authentication/authorization
- [ ] Add HTTPS configuration
- [ ] Set up security monitoring

---

## 🛡️ Environment Variables Setup

**Create `.env` file:**
```env
# Django
SECRET_KEY=<generate-new-key>
DEBUG=False
ALLOWED_HOSTS=bitplug.biz,bitplug.ng,41.87.94.239

# Database
DB_NAME=fugazzidb
DB_USER=fugazziuser
DB_PASSWORD=<new-secure-password>
DB_HOST=localhost
DB_PORT=5432
```

**Update `settings.py`:**
```python
from decouple import config

SECRET_KEY = config('SECRET_KEY')
DEBUG = config('DEBUG', default=False, cast=bool)
ALLOWED_HOSTS = config('ALLOWED_HOSTS', default='').split(',')

DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql_psycopg2',
        'NAME': config('DB_NAME'),
        'USER': config('DB_USER'),
        'PASSWORD': config('DB_PASSWORD'),
        'HOST': config('DB_HOST', default='localhost'),
        'PORT': config('DB_PORT', default=''),
    }
}
```

**Install dependencies:**
```bash
pip install python-decouple
```

---

## 📞 Emergency Contact

If you discover this application is currently running in production with these vulnerabilities:

1. **DO NOT** commit any fixes to git until secrets are changed
2. **IMMEDIATELY** change the database password
3. **IMMEDIATELY** set DEBUG=False (restart required)
4. Generate and deploy a new SECRET_KEY (will log out all users)
5. Review server logs for any suspicious activity
6. Consider temporarily taking the application offline while fixes are applied

---

## 📚 Additional Security Resources

- [Django Security Documentation](https://docs.djangoproject.com/en/stable/topics/security/)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [Django Security Checklist](https://docs.djangoproject.com/en/stable/howto/deployment/checklist/)

---

**Document Created:** November 30, 2025  
**Severity:** CRITICAL  
**Status:** UNRESOLVED

⚠️ **Do not deploy or continue running this application in production until these issues are resolved.**
