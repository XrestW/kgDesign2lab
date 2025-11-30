FROM python:3.12-slim

WORKDIR /app

RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    libgl1 libglib2.0-0 \
    && rm -rf /var/lib/apt/lists/*

RUN pip install --no-cache-dir \
    fastapi \
    uvicorn \
    pika \
    python-dotenv \
    langchain==0.3.23 \
    langchain-community \
    deep-translator \
    requests \
    httpx \
    aio-pika \
    python-multipart

COPY . .

CMD ["uvicorn", "backend.routers.ai:app", "--host", "0.0.0.0", "--port", "8001"]
