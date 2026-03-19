FROM python:3.12-alpine

WORKDIR /app

COPY docker_with_problems/src/requirements.txt .
RUN pip install uv && uv pip install --system -r requirements.txt && rm -rf /root/.cache/pip

COPY docker_with_problems/src/ .

EXPOSE 5001

CMD ["uv", "run", "python", "app.py"]
