# The upstream prebuilt image, used as-is. Pinned by digest because the server
# holds a bank key; Renovate proposes new versions (read upstream's changes
# before merging).
FROM ghcr.io/noskillish/bankmcp:0.1.16@sha256:3bd0416e9aa6c651e408d125374abb7d69e85a334c6b0f6f77ae2299eb630d4d

ARG BUILD_VERSION
ARG BUILD_ARCH
LABEL \
    io.hass.version="${BUILD_VERSION}" \
    io.hass.type="app" \
    io.hass.arch="${BUILD_ARCH}" \
    org.opencontainers.image.title="Home Assistant App: BankMCP" \
    org.opencontainers.image.source="https://github.com/bjorngadde/home-assistant-apps"
