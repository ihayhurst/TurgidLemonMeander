
FROM python:3.15-slim-trixie

ARG VERSION
ENV DOCKER_RPI_GPIO_VERSION=${VERSION}

ENV PYTHONUNBUFFERED=1
ENV TZ=Europe/London

WORKDIR /app

COPY requirements.txt .

RUN python -m pip install --no-cache-dir --upgrade pip && \
    python -m pip install --no-cache-dir -r requirements.txt

COPY *.py .

VOLUME ["/data-log"]

CMD ["python", "log.py"]

