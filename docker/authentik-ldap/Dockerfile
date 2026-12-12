# syntax=docker/dockerfile:1

# Interim image: authentik 2026.11.0 LDAP outpost with two fixes that the
# release does not carry:
#   - the memory-searcher DN index (upstream PR #27120, open; lab record in
#     frontend-cotak docs/scratches/outpost-lab/dn-index-lab-2026-10-16.md)
#   - the session binder caching successful binds only (the one-condition
#     change from upstream PR #24582, open)
# The third fix the 2026.8.6 image carried, the cached binder applying
# provider changes on refresh (upstream PR #27402), is in 2026.11.0 itself.
# The builder compiles the outpost binary from the release tag plus the two
# patch commits, using the same toolchain image and flags as upstream's
# lifecycle/container/ldap.Dockerfile at that tag; the runtime stage is the
# unmodified official image with only /ldap replaced. Revert to a plain
# FROM ghcr.io/goauthentik/ldap:<version> once a release carries both.
#
# BEFORE THIS IMAGE IS DEPLOYED: from 2026.11.0 the outpost does not cache a
# bind whose session cookie has no expiry (upstream PR #28191). The user login
# stage of the LDAP bind flow (ldap-authentication-login) must therefore have
# a session duration above zero, or every bind runs the whole flow. That
# duration is also how long a changed password or a disabled account keeps
# binding from the cache. 60 minutes is the agreed starting value.

# lab/2026.11.0-dn-index = version/2026.11.0 + the DN-index commit + the
# successful-binds-only commit
ARG AUTHENTIK_REF=751360c03a25278b9daa9c8e60b01b31ffb3d7b5

FROM --platform=${BUILDPLATFORM} docker.io/library/golang:1.27-trixie@sha256:f18c3d73a184fb0582828510722e723b63a93f7188d11dd223d9be6f6880e65d AS builder

ARG AUTHENTIK_REPO=https://github.com/dfpc-coe/authentik.git
ARG AUTHENTIK_REF
ARG TARGETOS
ARG TARGETARCH
ARG TARGETVARIANT

WORKDIR /go/src/goauthentik.io

RUN git init -q . \
    && git fetch -q --depth 1 "${AUTHENTIK_REPO}" "${AUTHENTIK_REF}" \
    && git checkout -q FETCH_HEAD

RUN --mount=type=cache,target=/go/pkg/mod \
    go mod download

RUN --mount=type=cache,target=/go/pkg/mod \
    --mount=type=cache,target=/root/.cache/go-build \
    --mount=type=cache,id=apt-cross,sharing=locked,target=/var/cache/apt \
    --mount=type=cache,id=apt-cross-lists,sharing=locked,target=/var/lib/apt/lists \
    if [ "$TARGETARCH" = "arm64" ] && [ "$(dpkg --print-architecture)" != "arm64" ]; then \
        apt-get update && apt-get install -y --no-install-recommends gcc-aarch64-linux-gnu libc6-dev-arm64-cross \
        && export CC=aarch64-linux-gnu-gcc; \
    fi \
    && CGO_ENABLED=1 GOFIPS140=latest GOOS="${TARGETOS}" GOARCH="${TARGETARCH}" GOARM="${TARGETVARIANT#v}" \
    go build -o /go/ldap ./cmd/ldap

FROM ghcr.io/goauthentik/ldap:2026.11.0

LABEL org.opencontainers.image.source=https://github.com/dfpc-coe/auth-infra
LABEL org.opencontainers.image.description="Authentik server for TAK server auth via LDAP"
LABEL org.opencontainers.image.licenses=MIT

# stamp the patched build into the outpost's version string / user agent
ARG AUTHENTIK_REF
ENV GIT_BUILD_HASH=${AUTHENTIK_REF}

COPY --from=builder /go/ldap /ldap
