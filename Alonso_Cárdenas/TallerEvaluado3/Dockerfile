FROM python:3.14-alpine

RUN apk add --no-cache curl ca-certificates

ADD https://astral.sh/uv/install.sh /uv-installer.sh
RUN sh /uv-installer.sh && rm /uv-installer.sh
ENV PATH="/root/.local/bin/:$PATH"

WORKDIR /app
COPY pyproject.toml uv.lock ./

RUN uv sync --no-dev

COPY . /app

RUN uv add --no-cache -r ./src/requirements.txt

CMD ["uv", "run", "python", "src/app.py"]