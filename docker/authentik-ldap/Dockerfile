# syntax=docker/dockerfile:1

# Interim image: the 2026.11.1 LDAP outpost plus the memory-searcher DN index
# (upstream PR #27120, open; lab record in frontend-cotak
# docs/scratches/outpost-lab/dn-index-lab-2026-10-16.md). The builder compiles
# /ldap with the toolchain and flags of upstream's ldap.Dockerfile; the runtime
# stage is the official image with only /ldap replaced. Revert to a plain
# FROM ghcr.io/goauthentik/ldap:<version> once a release carries the fix.
#
# BEFORE DEPLOYING: from 2026.11.0 the outpost does not cache a bind whose
# session cookie has no expiry (upstream PR #28191), so the login stage of the
# LDAP bind flow (ldap-authentication-login) needs a session duration above
# zero or every bind runs the whole flow. A changed password or a disabled
# account keeps binding from the cache for that long. Start at 60 minutes.

# lab/2026.11.1-dn-index = version/2026.11.1 + the DN-index commit
ARG AUTHENTIK_REF=002c51f3f884ce89df513188b68d855c00933837

FROM --platform=${BUILDPLATFORM} docker.io/library/golang:1.27-trixie@sha256:0927a69e8e51ee2a7c8a9eebd81faf0dc9b363f3192a7e84f8c9b41635565f3c AS builder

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

FROM ghcr.io/goauthentik/ldap:2026.11.1

LABEL org.opencontainers.image.source=https://github.com/dfpc-coe/auth-infra
LABEL org.opencontainers.image.description="Authentik server for TAK server auth via LDAP"
LABEL org.opencontainers.image.licenses=MIT

# Shown in the outpost's version string and user agent
ARG AUTHENTIK_REF
ENV GIT_BUILD_HASH=${AUTHENTIK_REF}

COPY --from=builder /go/ldap /ldap
