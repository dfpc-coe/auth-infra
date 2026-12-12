# Commercial and GovCloud RDS CAs are published as separate bundles
FROM --platform=$BUILDPLATFORM docker.io/library/alpine:3 AS rds-ca

ADD https://truststore.pki.rds.amazonaws.com/global/global-bundle.pem /tmp/commercial.pem
ADD https://truststore.pki.us-gov-west-1.rds.amazonaws.com/global/global-bundle.pem /tmp/govcloud.pem

RUN cat /tmp/commercial.pem /tmp/govcloud.pem > /tmp/global-bundle.pem \
    && [ "$(grep -c 'BEGIN CERTIFICATE' /tmp/global-bundle.pem)" -ge 20 ]

FROM ghcr.io/goauthentik/server:2026.11.0

LABEL org.opencontainers.image.source=https://github.com/dfpc-coe/auth-infra
LABEL org.opencontainers.image.description="Authentik server for TAK server auth via LDAP"
LABEL org.opencontainers.image.licenses=MIT

COPY --from=rds-ca --chmod=644 /tmp/global-bundle.pem /etc/rds/global-bundle.pem
COPY --chown=authentik:authentik user_settings.py /data/user_settings.py
