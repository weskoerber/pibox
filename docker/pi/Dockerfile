ARG NODE_VERSION=26.13.1

FROM debian:stable-slim

ARG DEBIAN_FRONTEND=noninteractive
ARG NODE_VERSION

ADD --unpack=true https://nodejs.org/dist/v${NODE_VERSION}/node-v${NODE_VERSION}-linux-x64.tar.xz /opt/

RUN rm -f /etc/apt/apt.conf.d/docker-clean; echo 'Binary::apt::APT::Keep-Downloaded-Packages "true";' > /etc/apt/apt.conf.d/keep-cache
RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    apt update && \
    apt install -y --no-install-recommends \
        libatomic1 \
        fd-find \
        ripgrep && \
    ln -s /usr/bin/fdfind /usr/bin/fd

ENV PATH="/opt/node-v${NODE_VERSION}-linux-x64/bin:${PATH}"

RUN npm install -g --ignore-scripts --no-fund --loglevel=error --no-audit --progress=false "@earendil-works/pi-coding-agent"

CMD ["pi"]
