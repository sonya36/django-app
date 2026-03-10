Below is a simple and reliable **Dockerfile for building and running a Django application**. It follows common practice used in many production setups.

### 1. Project Structure

A typical Django project might look like this:

```
django-app/
│
├── Dockerfile
├── requirements.txt
├── manage.py
├── app/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
```

---

# Dockerfile

```
# Use official Python image
FROM python:3.11-slim

# Prevent python from writing .pyc files
ENV PYTHONDONTWRITEBYTECODE=1

# Ensure output is sent straight to terminal
ENV PYTHONUNBUFFERED=1

# Set working directory
WORKDIR /app

# Install system dependencies
RUN apt-get update && apt-get install -y \
    gcc \
    libpq-dev \
    && rm -rf /var/lib/apt/lists/*

# Copy dependency file first
COPY requirements.txt .

# Install Python dependencies
RUN pip install --no-cache-dir -r requirements.txt

# Copy project files
COPY . .

# Expose Django port
EXPOSE 8000

# Run migrations and start server
CMD ["sh", "-c", "python manage.py migrate && python manage.py runserver 0.0.0.0:8000"]
```

---

# requirements.txt Example

```
Django>=4.2
gunicorn
psycopg2-binary
```

---

# Build the Docker Image

Run this command inside the project directory.

```
docker build -t django-app .
```

---

# Run the Container

```
docker run -p 8000:8000 django-app
```

Now open

```
http://localhost:8000
```
# output
![django app](images/output.png)
---
5





