# Language and SDK toolchains remain controlled by each consuming workflow.
FROM ghcr.io/actions/actions-runner:2.339.1@sha256:c42d2486c3e48af611257202bf1616cceaa916d5b56d5a1c84a5a138d206e84f

LABEL org.opencontainers.image.source="https://github.com/nmajor/hlkube"

USER root
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
      build-essential ca-certificates file gnupg libicu74 libssl-dev \
      libffi-dev libbz2-dev liblzma-dev libreadline-dev libsqlite3-dev \
      pkg-config procps python3 python3-venv rsync tar unzip util-linux wget xz-utils zip zlib1g-dev \
    && rm -rf /var/lib/apt/lists/*

# A system Node.js on PATH, as GitHub-hosted runners have. Version managers
# such as mise fall back to it when a command runs outside a checkout, where
# no project tool configuration applies. Projects still pin their own version.
ARG NODE_VERSION=24.19.0
ARG NODE_SHA256=14b342e71204f811bde6153be8e04b62aef63c236fef92b55f9c83154b409647
RUN curl -fsSL "https://nodejs.org/dist/v${NODE_VERSION}/node-v${NODE_VERSION}-linux-x64.tar.xz" -o /tmp/node.tar.xz \
    && echo "${NODE_SHA256}  /tmp/node.tar.xz" | sha256sum -c - \
    && tar -xJf /tmp/node.tar.xz -C /usr/local --strip-components=1 --no-same-owner \
         --exclude='*/CHANGELOG.md' --exclude='*/README.md' --exclude='*/LICENSE' \
    && rm /tmp/node.tar.xz
USER runner
