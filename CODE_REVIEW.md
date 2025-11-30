# Fugazzi Codebase Review

**Review Date:** November 30, 2025  
**Django Version:** 1.10 (Released 2016)  
**Python Version:** 2.7 (End of Life: January 1, 2020)

---

## 🚨 CRITICAL SECURITY ISSUES

### 1. **Exposed Secret Key and Database Credentials**
**Severity:** CRITICAL  
**File:** `fugazzi/settings.py`

```python
SECRET_KEY = 'pm!5(@qck_@*pai_xyyw+mu=)oon35u!(f0lpbcqwfz@yh+nj='
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql_psycopg2',
        'NAME': 'fugazzidb',
        'USER': 'fugazziuser',
        'PASSWORD': '1704444',
        'HOST': 'localhost',
        'PORT': '',
    }
}
```

**Issues:**
- Secret key is hardcoded and committed to version control
- Database password is plaintext and committed to repository
- These credentials are likely used in production (based on ALLOWED_HOSTS)

**Recommendation:**
- Move all secrets to environment variables
- Use `python-decouple` or `django-environ`
- Add `.env` to `.gitignore`
- Rotate the secret key and database password immediately

```python
import os
from decouple import config

SECRET_KEY = config('SECRET_KEY')
DEBUG = config('DEBUG', default=False, cast=bool)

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

---

### 2. **Debug Mode Enabled in Production**
**Severity:** CRITICAL  
**File:** `fugazzi/settings.py` (line 26)

```python
DEBUG = True
ALLOWED_HOSTS = ['bitplug.biz', 'bitplug.ng', '41.87.94.239']
```

**Issues:**
- DEBUG mode is enabled while production hosts are configured
- Exposes sensitive information (stack traces, settings, SQL queries)
- Major security vulnerability

**Recommendation:**
```python
DEBUG = config('DEBUG', default=False, cast=bool)
```

---

### 3. **SQL Injection Vulnerability**
**Severity:** HIGH  
**Files:** `fugazzi/views.py` (lines 154, 159, 172)

```python
entry = Series.objects.get(title=title)  # title comes from URL
entry = Movies.objects.get(title=title)  # title comes from URL
```

**Issues:**
- Direct user input from URL used in database queries
- No input validation or sanitization
- While Django ORM provides some protection, lack of error handling can leak information

**Recommendation:**
- Add try-except blocks with proper error handling
- Validate and sanitize input
- Use `get_object_or_404()` instead of `get()`

```python
from django.shortcuts import get_object_or_404

entry = get_object_or_404(Series, title=title)
entry = get_object_or_404(Movies, title=title)
```

---

### 4. **Unsafe URL Patterns**
**Severity:** MEDIUM  
**File:** `fugazzi/urls.py` (lines 32, 34)

```python
url(r'^(?P<title>[\w\ ]+)$', viewshows),
url(r'^(?P<tab>\w+)/(?P<title>[\w\ ]+)/watch', watch),
```

**Issues:**
- Allows spaces in URLs which can cause encoding issues
- No URL slug usage for better security and SEO
- Path traversal potential

**Recommendation:**
- Use slugs instead of raw titles
- Implement proper URL encoding
- Add slug field to models

---

## ⚠️ HIGH PRIORITY ISSUES

### 5. **Extremely Outdated Dependencies**
**Severity:** HIGH

**Issues:**
- Django 1.10 (released 2016, no longer supported)
- Python 2.7 (reached end of life on January 1, 2020)
- Multiple known security vulnerabilities in these versions
- No security patches available

**Recommendation:**
- **Immediate action required:** Migrate to Python 3.10+ and Django 4.2 LTS
- This is a significant undertaking but absolutely necessary
- Migration path:
  1. Upgrade Python 2.7 → 3.6+ (requires code changes)
  2. Upgrade Django 1.10 → 1.11 → 2.0 → 2.1 → 2.2 LTS → 3.0 → 3.1 → 3.2 LTS → 4.0 → 4.1 → 4.2 LTS
  3. Test thoroughly at each stage

---

### 6. **Python 2 Syntax and Deprecated Functions**
**Severity:** HIGH  
**Files:** Multiple

**Issues in `fugazzi/views.py`:**
```python
for i in xrange(1, total_pgs+1):  # xrange doesn't exist in Python 3
```

**Issues in `fugazzi/parse.py`:**
```python
print '%s (%s)' % (e.message, type(e))  # Python 2 style print and e.message deprecated
```

**Recommendation:**
- Replace `xrange` with `range`
- Update print statements to functions: `print()`
- Replace `e.message` with `str(e)`

---

### 7. **Deprecated Django Fields**
**Severity:** MEDIUM  
**File:** `fugazzi/models.py` (line 11)

```python
broken = models.NullBooleanField()
```

**Issues:**
- `NullBooleanField` is deprecated since Django 3.1
- Will be removed in Django 4.0+

**Recommendation:**
```python
broken = models.BooleanField(null=True, blank=True)
```

---

### 8. **Deprecated Django Foreign Key Syntax**
**Severity:** MEDIUM  
**File:** `fugazzi/models.py` (lines 24, 47, 58, 67, 68, 78, 79)

```python
links = models.OneToOneField(Links)  # Missing on_delete
series = models.ForeignKey(Series, on_delete=models.CASCADE)  # Good
```

**Issues:**
- Some ForeignKey/OneToOneField definitions missing `on_delete` parameter
- Required in Django 2.0+

**Recommendation:**
```python
links = models.OneToOneField(Links, on_delete=models.CASCADE)
movies = models.OneToOneField(Movies, on_delete=models.CASCADE)
series = models.OneToOneField(Series, on_delete=models.CASCADE)
```

---

## 🔧 CODE QUALITY ISSUES

### 9. **Poor Error Handling**
**Severity:** MEDIUM  
**Files:** `fugazzi/views.py` (all views)

**Issues:**
- No try-except blocks in views
- Database queries can fail and crash the application
- No user-friendly error messages
- Integer conversion without validation: `page = int(request.GET.get(page_arg, 1))`

**Recommendation:**
```python
def homepage(request):
    try:
        page = int(request.GET.get('page', 1))
        if page < 1:
            page = 1
    except (ValueError, TypeError):
        page = 1
    
    try:
        # ... your logic
    except Movies.DoesNotExist:
        return render(request, '404.html', status=404)
    except Exception as e:
        logger.error(f"Error in homepage view: {str(e)}")
        return render(request, '500.html', status=500)
```

---

### 10. **Inefficient Database Queries (N+1 Problem)**
**Severity:** MEDIUM  
**File:** `fugazzi/views.py` (line 188)

```python
for s in xrange(len(seasons)):
    episodes.append(Episodes.objects.filter(season=seasons[s]))
```

**Issues:**
- N+1 query problem: queries database in a loop
- Very inefficient for large datasets
- Can cause severe performance issues

**Recommendation:**
```python
# Use select_related and prefetch_related
entry = Series.objects.select_related().get(title=title)
seasons = Season.objects.filter(series=entry).prefetch_related('episodes_set')

for season in seasons:
    episodes = season.episodes_set.all()  # Already loaded, no extra query
```

---

### 11. **Code Duplication**
**Severity:** LOW-MEDIUM  
**Files:** `fugazzi/views.py`, `fugazzi/actions.py`

**Issues:**
- Pagination logic is duplicated in `homepage`, `groupmovies`, and `groupshows`
- `getHomeContent` and `getMovContent` are identical functions
- Violates DRY (Don't Repeat Yourself) principle

**Recommendation:**
- Create a reusable pagination utility or use Django's built-in `Paginator`
- Consolidate duplicate functions

```python
from django.core.paginator import Paginator

def paginated_view(request, queryset, template, context_extras=None):
    paginator = Paginator(queryset, 18)
    page_number = request.GET.get('page', 1)
    page_obj = paginator.get_page(page_number)
    
    context = {
        'movies': '/movies',
        'shows': '/shows',
        'home': '/',
        'stat': 'fugazzi/',
        'page_obj': page_obj,
    }
    if context_extras:
        context.update(context_extras)
    
    return render(request, template, context)
```

---

### 12. **Poor Model Design**
**Severity:** MEDIUM  
**File:** `fugazzi/models.py`

**Issues:**

1. **Unique constraint on wrong fields:**
```python
class Season(models.Model):
    title = models.IntegerField(unique=True, default=1)  # Should not be globally unique!
```
- Season title (number) should be unique per series, not globally
- Should use `unique_together` constraint

2. **Wrong field types:**
```python
class Movies(models.Model):
    image = models.CharField(max_length=100)  # Should be ImageField or URLField
class Series(models.Model):
    image = models.TextField()  # Inconsistent with Movies
```

3. **Confusing model relationships:**
```python
class Popular(models.Model):
    movies = models.OneToOneField(Movies)
    series = models.OneToOneField(Series)
```
- This design doesn't make sense: each Popular entry can only link to ONE movie and ONE series
- Should likely be ManyToMany relationships or flagged fields on the content models

**Recommendations:**
```python
class Movies(models.Model):
    title = models.CharField(max_length=200, unique=True)  # CharField for titles
    image = models.URLField(max_length=500)  # Or ImageField for uploads
    language = models.CharField(max_length=100, default='English')
    summary = models.TextField()
    links = models.OneToOneField(Links, on_delete=models.CASCADE, related_name='movie')
    is_popular = models.BooleanField(default=False)  # Flag instead of separate table
    is_upcoming = models.BooleanField(default=False)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    
    class Meta:
        app_label = 'fugazzi'
        verbose_name_plural = 'Movies'
        ordering = ['-created_at']

class Season(models.Model):
    number = models.IntegerField()  # Renamed from title
    series = models.ForeignKey(Series, on_delete=models.CASCADE, related_name='seasons')
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    
    class Meta:
        app_label = 'fugazzi'
        unique_together = [['series', 'number']]  # Unique per series
        ordering = ['number']
```

---

### 13. **Custom AutoDateTimeField Issues**
**Severity:** LOW  
**File:** `fugazzi/models.py` (lines 5-7)

```python
class AutoDateTimeField(models.DateTimeField):
    def pre_save(self, model_instance, add):
        return datetime.datetime.now()
```

**Issues:**
- Reinventing the wheel - Django has `auto_now=True`
- Uses `datetime.datetime.now()` which is timezone-naive
- Should use Django's timezone-aware utilities

**Recommendation:**
```python
# Simply use Django's built-in:
updatedate = models.DateTimeField(auto_now=True, editable=False)
```

---

### 14. **Obsolete Code Not Removed**
**Severity:** LOW  
**Files:** `fugazzi/parse.py`, `fugazzi/objects.py`

**Issues:**
- Files marked as "obsolete" but still in codebase
- Creates confusion and clutter
- Increases maintenance burden

**Recommendation:**
- Remove obsolete files
- If needed for reference, rely on git history
- Clean up commented-out code in views.py

---

### 15. **Hardcoded Strings and Magic Numbers**
**Severity:** LOW  
**Files:** `fugazzi/views.py`, `fugazzi/actions.py`

**Issues:**
```python
pg_limit = 18  # Magic number
movies = '/movies'  # Hardcoded URLs
stat_home = 'fugazzi/'  # Hardcoded paths
```

**Recommendation:**
- Use Django's URL reversing
- Define constants in settings or constants.py
- Use named URL patterns

```python
# In urls.py
url(r'^movies/$', groupmovies, name='movies_list'),

# In views.py
from django.urls import reverse

movies_url = reverse('movies_list')
```

---

### 16. **Poor Naming Conventions**
**Severity:** LOW  
**Files:** Multiple

**Issues:**
- Inconsistent naming: `getHomeContent` vs `groupmovies`
- Unclear variable names: `mov`, `m`, `c`, `e`, `s`
- Model names should be singular: `Movies` → `Movie`, `Links` → `Link`

**Recommendation:**
```python
# Bad
def getHomeContent(pageno, pertable):
    mov = Movies.objects.all()[start:end]
    for m in mov:
        # ...

# Good
def get_home_content(page_number, per_page):
    movies = Movie.objects.all()[start:end]
    for movie in movies:
        # ...
```

---

### 17. **Missing Database Indexes**
**Severity:** MEDIUM  
**File:** `fugazzi/models.py`

**Issues:**
- No indexes on frequently queried fields
- `title` field is queried frequently but only has unique constraint
- Performance will degrade with data growth

**Recommendation:**
```python
class Movies(models.Model):
    title = models.CharField(max_length=200, unique=True, db_index=True)
    language = models.CharField(max_length=100, default='English', db_index=True)
    # ...
    
    class Meta:
        indexes = [
            models.Index(fields=['created_at']),
            models.Index(fields=['-created_at']),  # For ordering
            models.Index(fields=['is_popular', '-created_at']),
        ]
```

---

### 18. **No Logging Configuration**
**Severity:** MEDIUM  
**File:** `fugazzi/settings.py`

**Issues:**
- No logging configuration
- Errors and issues are not tracked
- Debugging production issues is difficult

**Recommendation:**
```python
LOGGING = {
    'version': 1,
    'disable_existing_loggers': False,
    'formatters': {
        'verbose': {
            'format': '{levelname} {asctime} {module} {message}',
            'style': '{',
        },
    },
    'handlers': {
        'file': {
            'level': 'ERROR',
            'class': 'logging.FileHandler',
            'filename': os.path.join(BASE_DIR, 'logs/django.log'),
            'formatter': 'verbose',
        },
        'console': {
            'level': 'INFO',
            'class': 'logging.StreamHandler',
            'formatter': 'verbose',
        },
    },
    'root': {
        'handlers': ['console', 'file'],
        'level': 'INFO',
    },
}
```

---

### 19. **Missing Static and Media File Configuration**
**Severity:** LOW  
**File:** `fugazzi/settings.py`

**Issues:**
- No `MEDIA_URL` or `MEDIA_ROOT` configuration
- Unclear static file handling
- `STATIC_ROOT` and `STATICFILES_DIRS` configuration seems incorrect

**Recommendation:**
```python
STATIC_URL = '/static/'
STATIC_ROOT = os.path.join(BASE_DIR, 'staticfiles')
STATICFILES_DIRS = [
    os.path.join(BASE_DIR, 'static'),
]

MEDIA_URL = '/media/'
MEDIA_ROOT = os.path.join(BASE_DIR, 'media')
```

---

### 20. **No Tests**
**Severity:** HIGH  
**Files:** None found

**Issues:**
- No test files found in the codebase
- No way to verify functionality
- Refactoring and upgrades are risky
- No CI/CD pipeline evident

**Recommendation:**
- Create comprehensive test suite
- Unit tests for models
- Integration tests for views
- Test edge cases and error conditions

```python
# tests/test_models.py
from django.test import TestCase
from fugazzi.models import Movie, Link

class MovieModelTest(TestCase):
    def setUp(self):
        self.link = Link.objects.create(link='http://example.com')
        self.movie = Movie.objects.create(
            title='Test Movie',
            image='http://example.com/img.jpg',
            summary='Test summary',
            links=self.link
        )
    
    def test_movie_creation(self):
        self.assertEqual(self.movie.title, 'Test Movie')
        self.assertEqual(self.movie.language, 'English')
```

---

## 📋 MISSING FEATURES AND BEST PRACTICES

### 21. **No User Authentication Beyond Admin**
- No user registration/login functionality
- No user profiles
- No content restrictions or permissions

### 22. **No API**
- No REST API for mobile apps or external access
- Consider adding Django REST Framework

### 23. **No Caching**
- No caching strategy implemented
- Would significantly improve performance
- Consider Redis or Memcached

### 24. **No Search Functionality**
- Users cannot search for movies or shows
- Consider adding Elasticsearch or PostgreSQL full-text search

### 25. **No Admin Customization**
- Basic admin registration without customization
- No list_display, search_fields, or filters
- Poor admin user experience

```python
# admin.py improvements
@admin.register(Movies)
class MoviesAdmin(admin.ModelAdmin):
    list_display = ['title', 'language', 'created_at', 'is_popular']
    list_filter = ['language', 'created_at', 'is_popular']
    search_fields = ['title', 'summary']
    date_hierarchy = 'created_at'
    ordering = ['-created_at']
```

### 26. **No Requirements File**
- No `requirements.txt` or `Pipfile`
- Cannot easily reproduce environment
- Difficult for new developers to set up

**Recommendation:**
```txt
# requirements.txt
Django>=4.2,<5.0
psycopg2-binary>=2.9
python-decouple>=3.8
Pillow>=10.0  # If using ImageField
djangorestframework>=3.14  # If adding API
```

### 27. **No Environment-Specific Settings**
- Single settings file for all environments
- Should have dev, staging, production settings

**Recommendation:**
```
settings/
    __init__.py
    base.py      # Common settings
    dev.py       # Development settings
    staging.py   # Staging settings
    production.py # Production settings
```

### 28. **Template Security Issues - XSS Vulnerabilities**
**Severity:** HIGH  
**Files:** `templates/Group_Pages/homepage.html`, `templates/View_Pages/watch.html`

**Issues:**

1. **Unescaped Output:**
```html
<img src="{% static i.2 %}" class="img img-responsive center" />{{ i.3 }}
<source src="{{ info.2 }}" type="video/mp4">
<a href="{{ i.0 }}">
```

While Django auto-escapes by default, the data structure being passed (lists of values) combined with static file references could lead to XSS if not properly validated.

2. **Unsafe Video Source:**
```html
<source src="{{ info.2 }}" type="video/mp4">
<a href="{{info.2}}" class="btn btn-primary">Download</a>
```

Direct video links from database without validation could lead to:
- XSS attacks if JavaScript URLs are stored
- Open redirect vulnerabilities
- Protocol handler injection

**Recommendation:**
```python
# In views.py - validate URLs
from django.core.validators import URLValidator
from django.core.exceptions import ValidationError

def validate_url(url):
    validator = URLValidator(schemes=['http', 'https'])
    try:
        validator(url)
        return url
    except ValidationError:
        return None

# Before passing to template
link = validate_url(entry.links.link)
if not link:
    return render(request, 'error.html', {'error': 'Invalid video link'})
```

3. **Missing Content Security Policy (CSP):**
Templates load external resources without CSP headers:
```html
<link href="https://fonts.googleapis.com/css?family=Montserrat:400,700">
<script src="https://cdnjs.cloudflare.com/ajax/libs/jquery-easing/1.3/jquery.easing.min.js"></script>
```

**Recommendation:**
```python
# Add to settings.py
MIDDLEWARE = [
    'django.middleware.security.SecurityMiddleware',
    'csp.middleware.CSPMiddleware',  # django-csp package
    # ... other middleware
]

CSP_DEFAULT_SRC = ("'self'",)
CSP_SCRIPT_SRC = ("'self'", 'cdnjs.cloudflare.com')
CSP_STYLE_SRC = ("'self'", 'fonts.googleapis.com', "'unsafe-inline'")
CSP_FONT_SRC = ("'self'", 'fonts.gstatic.com')
CSP_IMG_SRC = ("'self'", 'data:')
```

### 29. **Outdated Frontend Dependencies**
**Severity:** MEDIUM  
**Files:** Templates

**Issues:**
- Using old Bootstrap version (appears to be Bootstrap 3)
- jQuery loaded from vendor (version unknown, likely outdated)
- Old Font Awesome version
- Security vulnerabilities in old frontend libraries
- IE8/IE9 support code (unnecessary in 2025)

**Recommendation:**
- Upgrade to Bootstrap 5.x
- Use modern JavaScript (remove jQuery dependency)
- Update Font Awesome to 6.x
- Remove IE8/IE9 shims:
```html
<!--[if lt IE 9]>
    <script src="https://oss.maxcdn.com/libs/html5shiv/3.7.0/html5shiv.js"></script>
    <script src="https://oss.maxcdn.com/libs/respond.js/1.4.2/respond.min.js"></script>
<![endif]-->
```

### 30. **Template Code Duplication**
**Severity:** LOW  
**Files:** All HTML templates

**Issues:**
- Navigation header duplicated in every template
- Footer duplicated in every template
- No use of template inheritance

**Recommendation:**
```html
<!-- templates/base.html -->
{% load static %}
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>{% block title %}Fugazzi - Movie Streaming{% endblock %}</title>
    {% block extra_css %}{% endblock %}
</head>
<body>
    {% include 'includes/navbar.html' %}
    
    {% block content %}
    {% endblock %}
    
    {% include 'includes/footer.html' %}
    
    {% block extra_js %}{% endblock %}
</body>
</html>

<!-- templates/Group_Pages/homepage.html -->
{% extends 'base.html' %}

{% block content %}
    <!-- Page specific content here -->
{% endblock %}
```

---

## 🎯 PRIORITY ACTION ITEMS

### Immediate (Do This Week)
1. ✅ **Move secrets to environment variables**
2. ✅ **Set DEBUG=False in production**
3. ✅ **Add try-except blocks to all views**
4. ✅ **Use get_object_or_404 for all database queries**
5. ✅ **Add logging configuration**

### Short Term (Do This Month)
6. ✅ **Plan and begin Python 3 + Django upgrade**
7. ✅ **Fix model design issues**
8. ✅ **Add database indexes**
9. ✅ **Implement proper error handling**
10. ✅ **Add basic test suite**

### Medium Term (Next Quarter)
11. ✅ **Complete Python 3 + Django 4.2 LTS migration**
12. ✅ **Refactor views to use class-based views or improve code organization**
13. ✅ **Add caching layer**
14. ✅ **Implement search functionality**
15. ✅ **Add comprehensive test coverage (>80%)**

### Long Term (Next 6 Months)
16. ✅ **Add REST API**
17. ✅ **Implement user authentication system**
18. ✅ **Add CI/CD pipeline**
19. ✅ **Performance optimization**
20. ✅ **Security audit and penetration testing**

---

## 📊 OVERALL ASSESSMENT

**Security Grade:** D- (Critical vulnerabilities present)  
**Code Quality Grade:** C (Functional but needs significant improvement)  
**Maintainability Grade:** C- (Heavy technical debt)  
**Performance Grade:** C (Will have issues at scale)  
**Test Coverage:** F (No tests found)

---

## 💡 POSITIVE ASPECTS

1. ✅ Basic Django project structure is correct
2. ✅ Uses Django ORM properly (mostly)
3. ✅ Has admin interface configured
4. ✅ Template structure is organized
5. ✅ Uses migrations system

---

## 🔚 CONCLUSION

This codebase is **functional but has critical security issues** that need immediate attention. The use of Python 2.7 and Django 1.10 represents significant technical debt and security risk.

**The most urgent issue is the exposed credentials and debug mode in production.** These should be fixed immediately before any other work.

The second most urgent issue is the **outdated dependencies**. While upgrading is a significant effort, it's essential for security and long-term maintainability.

Once these critical issues are addressed, focus on improving code quality through:
- Adding tests
- Refactoring duplicated code
- Improving error handling
- Optimizing database queries

The good news is that the codebase is relatively small and well-structured, making these improvements feasible with dedicated effort.

---

**Estimated Effort to Bring to Production-Ready State:**
- Critical fixes: 1-2 weeks
- Python 3 + Django 4 migration: 4-6 weeks
- Code quality improvements: 2-3 weeks
- Testing and documentation: 2-3 weeks
- **Total: ~3-4 months of dedicated development time**

---

*Review completed by: Claude (AI Assistant)*  
*Contact with questions or to discuss prioritization of improvements.*
