FROM mcr.microsoft.com/devcontainers/base:resolute

ARG TARGETARCH=amd64
ARG AGE_VERSION=1.4.0
ARG SOPS_VERSION=3.13.3

RUN apt-get update && apt-get install -y \
    curl \
    wget \
    tar \
    unzip \
    ca-certificates \
    gnupg \
    bash-completion \
    && rm -rf /var/lib/apt/lists/*

RUN curl -fsSL \
    "https://github.com/FiloSottile/age/releases/download/v${AGE_VERSION}/age-v${AGE_VERSION}-linux-${TARGETARCH}.tar.gz" \
    | tar -xz -C /usr/local/bin --strip-components=1 age/age age/age-keygen \
    && chmod +x /usr/local/bin/age /usr/local/bin/age-keygen

RUN curl -fsSL \
    "https://github.com/getsops/sops/releases/download/v${SOPS_VERSION}/sops-v${SOPS_VERSION}.linux.${TARGETARCH}" \
    -o /usr/local/bin/sops \
    && chmod +x /usr/local/bin/sops