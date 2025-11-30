# Fugazzi - Movie Streaming Platform

A Django-based movie and TV show streaming platform.

## ⚠️ IMPORTANT - READ FIRST

**This codebase has critical security vulnerabilities that must be addressed before deployment.**

Please read these documents immediately:

1. 📋 **[REVIEW_SUMMARY.md](REVIEW_SUMMARY.md)** - Executive summary of code review
2. 🚨 **[SECURITY_URGENT.md](SECURITY_URGENT.md)** - Critical security issues requiring immediate action
3. 📝 **[CODE_REVIEW.md](CODE_REVIEW.md)** - Detailed technical review with all issues

**DO NOT deploy this application to production until critical security issues are resolved.**

---

## Current Status

- **Django Version:** 1.10 (⚠️ End of Life - No longer supported)
- **Python Version:** 2.7 (⚠️ End of Life since January 2020)
- **Security Status:** 🔴 CRITICAL ISSUES PRESENT
- **Test Coverage:** None
- **Documentation:** Minimal

---

## Critical Issues Summary

1. 🔴 **Exposed credentials** in settings.py (SECRET_KEY, database password)
2. 🔴 **DEBUG=True** in production
3. 🔴 **No input validation** or error handling
4. 🔴 **Outdated dependencies** with known security vulnerabilities

**Estimated time to fix critical issues:** 1 week  
**Estimated time for full modernization:** 3-4 months

---

## Quick Start (Development Only - Not for Production)

⚠️ **WARNING:** Do not use these instructions for production deployment.

### Prerequisites

- Python 3.10+ (current version uses Python 2.7 - needs upgrade)
- PostgreSQL 12+
- Virtual environment tool (venv or virtualenv)

### Installation

```bash
# 1. Clone repository
git clone <repository-url>
cd fugazzi

# 2. Create virtual environment
python3 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# 3. Install dependencies
# Note: Current codebase is Python 2.7, needs migration to Python 3
pip install -r requirements.txt.recommended

# 4. Set up environment variables
cp .env.example .env
# Edit .env with your configuration

# 5. Run migrations
python manage.py migrate

# 6. Create superuser
python manage.py createsuperuser

# 7. Run development server
python manage.py runserver
```

### Environment Variables

Create a `.env` file with the following variables:

```env
# Django
SECRET_KEY=<generate-new-secret-key>
DEBUG=False
ALLOWED_HOSTS=localhost,127.0.0.1

# Database
DB_NAME=fugazzidb
DB_USER=fugazziuser
DB_PASSWORD=<secure-password>
DB_HOST=localhost
DB_PORT=5432
```

---

## Project Structure

```
fugazzi/
├── fugazzi/              # Main application
│   ├── __init__.py
│   ├── settings.py       # Django settings (needs security updates)
│   ├── urls.py           # URL routing
│   ├── views.py          # View functions
│   ├── models.py         # Database models
│   ├── actions.py        # Helper functions
│   ├── admin.py          # Admin configuration
│   └── wsgi.py           # WSGI configuration
├── templates/            # HTML templates
│   ├── Group_Pages/      # List views
│   └── View_Pages/       # Detail views
├── static/               # Static files (CSS, JS, images)
├── manage.py             # Django management script
└── CODE_REVIEW.md        # Detailed code review
```

---

## Features

- Browse movies and TV shows
- Pagination for content listings
- Watch movies and TV show episodes
- Admin interface for content management

---

## Known Issues

See [CODE_REVIEW.md](CODE_REVIEW.md) for a comprehensive list of 30+ issues including:

- Security vulnerabilities (4 critical)
- Code quality issues
- Performance problems
- Missing tests
- Deprecated syntax

---

## Roadmap

### Phase 1: Emergency Security Fixes (Week 1)
- [ ] Move secrets to environment variables
- [ ] Disable DEBUG mode in production
- [ ] Add input validation and error handling
- [ ] Change database credentials

### Phase 2: Stabilization (Weeks 2-4)
- [ ] Add logging and monitoring
- [ ] Fix critical model design issues
- [ ] Add basic test coverage
- [ ] Create documentation

### Phase 3: Modernization (Weeks 5-12)
- [ ] Migrate to Python 3.10+
- [ ] Upgrade to Django 4.2 LTS
- [ ] Refactor code for quality
- [ ] Add comprehensive tests

### Phase 4: Enhancement (Weeks 13-16)
- [ ] Add REST API
- [ ] Implement caching
- [ ] Add search functionality
- [ ] Improve admin interface

---

## Contributing

**Before contributing, please:**

1. Read the code review documents
2. Set up a proper development environment
3. Write tests for new features
4. Follow Django best practices
5. Run linters and formatters

---

## Testing

⚠️ **No tests currently exist in this codebase.**

To add tests:

```bash
# Create tests directory structure
mkdir -p fugazzi/tests
touch fugazzi/tests/__init__.py
touch fugazzi/tests/test_models.py
touch fugazzi/tests/test_views.py

# Run tests
pytest
```

---

## Deployment

⚠️ **DO NOT DEPLOY THIS APPLICATION IN ITS CURRENT STATE**

Before deploying:

1. Complete all items in `SECURITY_URGENT.md`
2. Set `DEBUG=False`
3. Use environment variables for all secrets
4. Set up HTTPS
5. Configure proper database settings
6. Set up logging and monitoring
7. Run security audit
8. Perform penetration testing

---

## Security

**This application has critical security vulnerabilities.**

If you discover a security issue:

1. Do NOT open a public issue
2. Review SECURITY_URGENT.md
3. Contact the security team immediately
4. Change affected credentials immediately

---

## License

[Add license information]

---

## Support

For questions or issues:

- Code review questions: See CODE_REVIEW.md
- Security issues: See SECURITY_URGENT.md
- General questions: [Add contact information]

---

## Acknowledgments

- Built with Django
- Uses Bootstrap for frontend
- PostgreSQL for database

---

**Last Updated:** November 30, 2025  
**Status:** 🔴 Not Production Ready - Critical Issues Present  
**Review Documents:** 3 files generated (README.md, CODE_REVIEW.md, SECURITY_URGENT.md, REVIEW_SUMMARY.md)
