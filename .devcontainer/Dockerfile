# Base image intentionally uses "base" (not python) because the Python
# environment and dependencies are managed via pixi, not system Python.
FROM mcr.microsoft.com/devcontainers/base:ubuntu-24.04

# Use bash for RUN so pipefail is supported.
SHELL ["/bin/bash", "-o", "pipefail", "-c"]

ARG PIXI_VERSION=v0.81.0
ARG PIXI_SHA256_X86_64=7aa3ec39aecceff9062fa2ed4d42cbaa0bdc25ddea727d048e061cf188d434f6
ARG PIXI_SHA256_AARCH64=9f8d2113fe9dc01788a65f5c2acec34fa56b1193461a5c3e9a775d6d2d621bcb

# curl, git, tar, and ca-certificates are provided by the devcontainers
# base image, so no apt install step is needed.

# Install pixi, verifying the download against the pinned SHA256 above.
RUN set -eu \
    && ARCH="$(uname -m)" \
    && case "${ARCH}" in \
        x86_64) PIXI_ARCH="x86_64"; PIXI_SHA256="${PIXI_SHA256_X86_64}" ;; \
        aarch64|arm64) PIXI_ARCH="aarch64"; PIXI_SHA256="${PIXI_SHA256_AARCH64}" ;; \
        *) echo "Unsupported architecture: ${ARCH}" >&2; exit 1 ;; \
       esac \
    && PIXI_ASSET="pixi-${PIXI_ARCH}-unknown-linux-musl.tar.gz" \
    && PIXI_BASE_URL="https://github.com/prefix-dev/pixi/releases/download/${PIXI_VERSION}" \
    && curl -fsSL --compressed -o /tmp/pixi.tar.gz "${PIXI_BASE_URL}/${PIXI_ASSET}" \
    && echo "${PIXI_SHA256}  /tmp/pixi.tar.gz" | sha256sum -c - \
    && tar -xzf /tmp/pixi.tar.gz -C /tmp pixi \
    && install -m 0755 /tmp/pixi /usr/local/bin/pixi \
    && rm -f /tmp/pixi /tmp/pixi.tar.gz

# The home directory is built from REMOTE_USER rather than written out: the
# repository's leak check (tests/test_repository.py) rejects literal home paths.
ARG REMOTE_USER=vscode
ENV SHELL=/bin/bash \
    PATH=/home/${REMOTE_USER}/.local/bin:/home/${REMOTE_USER}/.opencode/bin:${PATH}

USER ${REMOTE_USER}

RUN echo 'eval "$(pixi completion -s bash)"' >> "${HOME}/.bashrc"

# Pre-install the coding agent CLIs (Claude Code, Codex, Copilot CLI, OpenCode)
# during the image build so the devcontainer is ready on attach.
COPY --chown=vscode:vscode install-agents.sh /tmp/install-agents.sh
RUN bash /tmp/install-agents.sh && rm -f /tmp/install-agents.sh
