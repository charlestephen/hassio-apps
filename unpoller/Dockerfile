ARG BUILD_FROM=ghcr.io/unpoller/unpoller:v5.9.4

# The official image holds only the static binary and its default config file and
# has no shell, so copy both into a small Alpine image that can read the app options.
FROM ${BUILD_FROM} AS upstream

FROM docker.io/library/alpine:3.24

ARG UNPOLLER_VERSION=5.10.2
ENV UNPOLLER_VERSION=${UNPOLLER_VERSION}

# hadolint ignore=DL3018
RUN apk add --no-cache ca-certificates jq tini tzdata

COPY --from=upstream /usr/bin/unpoller /usr/bin/unpoller
COPY --from=upstream /etc/unpoller /etc/unpoller
COPY --chmod=755 rootfs/ha-entrypoint.sh /ha-entrypoint.sh

EXPOSE 9130/tcp

ARG BUILD_ARCH
ARG BUILD_DATE
ARG BUILD_DESCRIPTION
ARG BUILD_NAME
ARG BUILD_REF
ARG BUILD_REPOSITORY
ARG BUILD_VERSION

LABEL \
    io.hass.name="${BUILD_NAME}" \
    io.hass.description="${BUILD_DESCRIPTION}" \
    io.hass.arch="${BUILD_ARCH}" \
    io.hass.type="addon" \
    io.hass.version=${BUILD_VERSION} \
    maintainer="CharleStephen (https://github.com/charlestephen)" \
    org.opencontainers.image.title="${BUILD_NAME}" \
    org.opencontainers.image.description="${BUILD_DESCRIPTION}" \
    org.opencontainers.image.vendor="Home Assistant Apps" \
    org.opencontainers.image.authors="CharleStephen (https://github.com/charlestephen)" \
    org.opencontainers.image.licenses="MIT" \
    org.opencontainers.image.url="https://github.com/charlestephen" \
    org.opencontainers.image.source="https://github.com/charlestephen/hassio-apps" \
    org.opencontainers.image.documentation="https://github.com/${BUILD_REPOSITORY}/blob/main/README.md" \
    org.opencontainers.image.created=${BUILD_DATE} \
    org.opencontainers.image.revision=${BUILD_REF} \
    org.opencontainers.image.version=${BUILD_VERSION}

ENTRYPOINT ["/sbin/tini", "--", "/ha-entrypoint.sh"]
