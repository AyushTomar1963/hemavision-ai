# Container for the HemaVision API. Used by the Hugging Face Space
# (see deploy/huggingface/) and works on any Docker host.
FROM python:3.11-slim

# OpenCV's headless wheel still needs glib at runtime.
RUN apt-get update \
 && apt-get install -y --no-install-recommends libglib2.0-0 \
 && rm -rf /var/lib/apt/lists/*

# Hugging Face runs Spaces as user 1000.
RUN useradd -m -u 1000 app
WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY --chown=app:app main.py .
COPY --chown=app:app hemavision ./hemavision

USER app
ENV PORT=7860
EXPOSE 7860
CMD ["sh", "-c", "uvicorn main:app --host 0.0.0.0 --port ${PORT}"]
