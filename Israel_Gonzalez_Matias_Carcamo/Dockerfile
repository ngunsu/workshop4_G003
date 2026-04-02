# Stage 1: Builder
FROM python:3.12-alpine AS builder

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PATH="/root/.local/bin:${PATH}"

WORKDIR /app

RUN apk add --no-cache curl && \
    curl -LsSf https://astral.sh/uv/install.sh | sh

# Copy dependency files first to maximize Docker layer caching.
COPY docker_with_problems/src/requirements.txt /app/src/requirements.txt

RUN uv venv /app/.venv \
    && uv pip install --python /app/.venv/bin/python -r /app/src/requirements.txt

# Stage 2: Runtime (minimal image)
FROM python:3.12-alpine

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

WORKDIR /app

# Copy only the virtual environment from builder
COPY --from=builder /app/.venv /app/.venv

# Copy only the application code
COPY docker_with_problems/src /app/src

EXPOSE 5001

CMD ["/app/.venv/bin/python", "src/app.py"]
