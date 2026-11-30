# ---------------------------------------------------------------------------
# MySQL build variant of 2-keycloak/26.8.2 (YP6M-3593).
#
# Identical to the postgres sibling in every respect except the single
# `kc.sh build --db=` value below. Same Keycloak tarball, same VERSION, same
# DIST_SHA256, same four other build flags.
#
# Two variants exist because `kc.sh build --db=` takes exactly one vendor:
# Keycloak cannot produce a multi-vendor optimized image, and under
# `start --optimized` the KC_DB runtime env var is ignored. Which tag you
# deploy is therefore a DEPLOYMENT decision driven by the consuming chart's
# database backend, not a runtime switch. Use this tag for a MySQL backend
# and the postgres `26.8.2` tag for PostgreSQL. The vendor this image bakes
# in must match the database the deployment points at.
#
# Keep the two Dockerfiles in lockstep: any change to VERSION, DIST_SHA256 or
# the flag list must be made in both.
# ---------------------------------------------------------------------------
ARG REGISTRY_PREFIX=ybor

# ---------------------------------------------------------------------------
# Build stage: fetch the official Keycloak distribution, verify its checksum,
# and produce an optimized (pre-augmented) server.
#
# Build options are BAKED into the image here. Consumers must run
# `start --optimized`, and runtime env vars for build options (KC_DB,
# KC_HEALTH_ENABLED, KC_METRICS_ENABLED, KC_FEATURES_DISABLED,
# KC_EVENT_METRICS_USER_ENABLED) are ignored.
# Downstream images that add provider JARs MUST re-run `kc.sh build` with
# these exact same flags (see 2-keycloak/README.md).
# ---------------------------------------------------------------------------
FROM ${REGISTRY_PREFIX}/debian:trixie-slim AS build

ARG VERSION=26.8.2
# sha256 of keycloak-${VERSION}.tar.gz from the GitHub release asset digest.
# Must be updated in lockstep with VERSION.
ARG DIST_SHA256=dd124787283918bc597628887168333465ee2a811a389e0003569e52be7e487f

RUN apt-get update && \
    DEBIAN_FRONTEND=noninteractive \
    apt-get install -y --no-install-recommends \
    ca-certificates \
    openjdk-21-jre-headless \
    wget \
    && rm -rf /var/lib/apt/lists/*

RUN wget -q -O /tmp/keycloak.tar.gz \
      "https://github.com/keycloak/keycloak/releases/download/${VERSION}/keycloak-${VERSION}.tar.gz" && \
    echo "${DIST_SHA256}  /tmp/keycloak.tar.gz" | sha256sum -c - && \
    tar -xzf /tmp/keycloak.tar.gz -C /opt && \
    mv /opt/keycloak-${VERSION} /opt/keycloak && \
    rm /tmp/keycloak.tar.gz

# --event-metrics-user-enabled is a BUILD-TIME option (EventOptions.java:
# .buildTime(true)), so it cannot be turned on with KC_EVENT_METRICS_USER_ENABLED
# under `start --optimized` — it has to be baked here. It replaces the Aerogear
# keycloak-metrics-spi that the Bitnami lineage shipped (YP6M-3411). The
# `user-event-metrics` feature itself needs no --features flag: it is Type.DEFAULT
# (supported, enabled by default) as of Keycloak 26.2.
# Tag set and event filter stay runtime options (KC_EVENT_METRICS_USER_TAGS,
# default `realm`; KC_EVENT_METRICS_USER_EVENTS).
RUN /opt/keycloak/bin/kc.sh build \
      --db=mysql \
      --health-enabled=true \
      --metrics-enabled=true \
      --event-metrics-user-enabled=true \
      --features-disabled=impersonation

# ---------------------------------------------------------------------------
# Runtime stage
# ---------------------------------------------------------------------------
FROM ${REGISTRY_PREFIX}/debian:trixie-slim

LABEL MAINTAINER="ybor"

RUN apt-get update && \
    DEBIAN_FRONTEND=noninteractive \
    apt-get install -y --no-install-recommends \
    ca-certificates \
    openjdk-21-jre-headless \
    && rm -rf /var/lib/apt/lists/* && \
    useradd --system --uid 1001 --gid 0 --home-dir /opt/keycloak --shell /usr/sbin/nologin keycloak

COPY --from=build --chown=1001:0 /opt/keycloak /opt/keycloak

# Group-writable so downstream provider images can re-augment as USER 1001
RUN chmod -R g+rwX /opt/keycloak

ENV LANG=C.UTF-8 \
    KC_RUN_IN_CONTAINER=true \
    PATH="/opt/keycloak/bin:${PATH}"

USER 1001

# smoke test
RUN kc.sh --version

EXPOSE 8080 8443 9000

ENTRYPOINT ["/opt/keycloak/bin/kc.sh"]
CMD ["start", "--optimized"]
