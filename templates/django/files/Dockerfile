FROM python:3.15-slim@sha256:08a4c22c92b79ec821a7ad49768480039ee5b7accac3955228e75366e30abc8e AS base
WORKDIR /app
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
COPY requirements.txt ./
RUN pip install --no-cache-dir --require-hashes -r requirements.txt
COPY . .

FROM base AS test
RUN python -m unittest discover -s tests

FROM base AS runtime
RUN useradd --system --uid 10001 app && chown -R app:app /app
USER app
EXPOSE 8000
# --preload imports the settings once, so all workers share one generated
# SECRET_KEY when no persistent key is configured.
CMD ["gunicorn", "--preload", "config.wsgi:application", "-b", "0.0.0.0:8000"]
