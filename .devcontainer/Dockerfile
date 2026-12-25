FROM mcr.microsoft.com/devcontainers/base:bookworm

ARG HUGO_VERSION=0.114.0

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        ca-certificates \
        curl \
        golang-go \
        nodejs \
        npm \
    && curl -fsSLo /tmp/hugo.deb \
        "https://github.com/gohugoio/hugo/releases/download/v${HUGO_VERSION}/hugo_${HUGO_VERSION}_linux-$(dpkg --print-architecture).deb" \
    && dpkg -i /tmp/hugo.deb \
    && npm install --global sass@1.77.8 \
    && rm /tmp/hugo.deb \
    && rm -rf /var/lib/apt/lists/*
