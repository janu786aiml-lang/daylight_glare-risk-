# DaylightGuard AI — Production Deployment Guide

This guide covers deploying **DaylightGuard AI** in production using **PostgreSQL**, **Gunicorn**, **WhiteNoise** static files, persistent media storage, and **HTTPS** via Nginx.

---

## 1. Environment Configuration (`.env`)

Create a production `.env` file (never commit `.env` to version control):

```ini
DEBUG=False
SECRET_KEY=<generate-50+-random-characters>
ALLOWED_HOSTS=yourdomain.com,www.yourdomain.com,127.0.0.1,localhost

DB_ENGINE=postgresql
POSTGRES_DB=daylightguard_db
POSTGRES_USER=daylightguard_user
POSTGRES_PASSWORD=<strong-database-password>
POSTGRES_HOST=127.0.0.1
POSTGRES_PORT=5432

OPEN_METEO_BASE_URL=https://api.open-meteo.com/v1/forecast
WEATHER_API_TIMEOUT=10

# Optional SMTP email notifications (leave blank or use console backend if not sending mail)
EMAIL_BACKEND=django.core.mail.backends.smtp.EmailBackend
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USE_TLS=True
EMAIL_HOST_USER=your-notifications@example.com
EMAIL_HOST_PASSWORD=<app-specific-password-in-env-only>
DEFAULT_FROM_EMAIL=noreply@yourdomain.com

# HTTPS Enforcement
SECURE_SSL_REDIRECT=True
SESSION_COOKIE_SECURE=True
CSRF_COOKIE_SECURE=True
```

---

## 2. PostgreSQL Database Setup

```sql
CREATE DATABASE daylightguard_db;
CREATE USER daylightguard_user WITH PASSWORD 'strong-database-password';
ALTER ROLE daylightguard_user SET client_encoding TO 'utf8';
ALTER ROLE daylightguard_user SET default_transaction_isolation TO 'read committed';
ALTER ROLE daylightguard_user SET timezone TO 'UTC';
GRANT ALL PRIVILEGES ON DATABASE daylightguard_db TO daylightguard_user;
```

Run migrations and collect static files:

```bash
python manage.py migrate
python manage.py collectstatic --noinput
python manage.py createsuperuser
```

---

## 3. Static & Media File Handling

- **Static files**: Served efficiently via `WhiteNoiseMiddleware` (`CompressedManifestStaticFilesStorage` when `DEBUG=False`) from `STATIC_ROOT` (`staticfiles/`).
- **Media files** (`media/uploads/`, `media/models/`, `media/reports/`): Store on persistent disk/volume and serve `/media/` through Nginx with strict access headers.

---

## 4. Gunicorn Application Server

Run Gunicorn (on Linux production hosts):

```bash
gunicorn DaylightGuard_AI.wsgi:application \
  --bind 127.0.0.1:8000 \
  --workers 3 \
  --timeout 120 \
  --access-logfile logs/gunicorn-access.log \
  --error-logfile logs/gunicorn-error.log
```

---

## 5. Nginx Reverse Proxy & HTTPS

```nginx
server {
    listen 80;
    server_name yourdomain.com www.yourdomain.com;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl http2;
    server_name yourdomain.com www.yourdomain.com;

    ssl_certificate     /etc/letsencrypt/live/yourdomain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/yourdomain.com/privkey.pem;

    client_max_body_size 30M;

    location /static/ {
        alias /path/to/DaylightGuard_AI/staticfiles/;
        expires 30d;
        add_header Cache-Control "public, immutable";
    }

    location /media/ {
        alias /path/to/DaylightGuard_AI/media/;
    }

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```
