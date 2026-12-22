FROM python:3.15-slim-trixie AS build

RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    gfortran \
    libopenblas-dev \
    liblapack-dev \
    zlib1g-dev \
    libjpeg-dev \
    libpcre2-dev \
    && rm -rf /var/lib/apt/lists/*

ENV PIP_EXTRA_INDEX_URL=https://www.piwheels.org/simple

RUN addgroup --gid 1000 appuser && \
    useradd -rm -d /home/appuser -s /bin/bash \
    -g 1000 -u 1000 appuser

USER appuser
WORKDIR /home/appuser

ENV VIRTUAL_ENV=/home/appuser/venv
RUN python3 -m venv $VIRTUAL_ENV
ENV PATH="${VIRTUAL_ENV}/bin:${PATH}"

RUN pip install --no-cache-dir --upgrade pip wheel

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt


# Runtime stage
FROM python:3.15-slim-trixie

RUN apt-get update && apt-get install -y --no-install-recommends \
    libopenblas0-pthread \
    liblapack3 \
    libjpeg62-turbo \
    libpcre2-8-0 \
    zlib1g \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

COPY --chown=1000:1000 --from=build \
    /home/appuser/venv /home/appuser/venv

ADD --chown=1000:1000 . /app

ENV PATH="/home/appuser/venv/bin:${PATH}"
ENV MPLCONFIGDIR=/tmp/

CMD ["uwsgi", "app.ini"]
