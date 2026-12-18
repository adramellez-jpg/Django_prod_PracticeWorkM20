FROM python:3.14-slim

ENV PUTHONDONTWRITEBYTECODE=1 \
    PYTHONBUFFERED=1 \
    POETRY_VERSION=2.5.3

WORKDIR /app

RUN pip install --no-cache-dir "poetry==${POETRY_VERSION}" && \
    poetry config virtualenvs.create false


COPY pyproject.toml poetry.lock ./
RUN poetry install --no-root --no-interaction --without dev

COPY . .

EXPOSE 8000

CMD ["python", "manage.py", "runserver", "0.0.0.0:8000"]