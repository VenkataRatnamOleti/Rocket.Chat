FROM mcr.microsoft.com/devcontainers/base:ubuntu-24.04

SHELL ["/bin/bash", "-o", "pipefail", "-c"]

COPY package.json /tmp/package.json
COPY apps/meteor/.meteor/release /tmp/meteor-release

RUN apt-get update && apt-get install -y \
    apt-transport-https \
    build-essential \
    ca-certificates \
    curl \
    git \
    jq \
    libssl-dev \
    python3 \
    g++ \
    unzip \
    make \
    && rm -rf /var/lib/apt/lists/*

ENV NVM_DIR=/usr/local/nvm

RUN mkdir -p "$NVM_DIR" && \
    curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.6/install.sh | bash && \
    source "$NVM_DIR/nvm.sh" && \
    NODE_VERSION=$(jq -r '.volta.node' /tmp/package.json) && \
    nvm install "$NODE_VERSION" && \
    ln -s "$NVM_DIR/versions/node/v$NODE_VERSION/bin/node" /usr/local/bin/node && \
    ln -s "$NVM_DIR/versions/node/v$NODE_VERSION/bin/npm" /usr/local/bin/npm && \
    ln -s "$NVM_DIR/versions/node/v$NODE_VERSION/bin/npx" /usr/local/bin/npx

RUN npm install -g corepack@latest && \
    corepack enable && \
    corepack prepare yarn@4.18.1 --activate

ENV METEOR_INSTALL=/usr/local/meteor

RUN curl "https://install.meteor.com/?release=$(cat /tmp/meteor-release)" | sh && \
    mv /root/.meteor "$METEOR_INSTALL"

ENV PATH="${METEOR_INSTALL}/bin:${PATH}"

CMD ["bash"]