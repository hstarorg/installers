# syntax=docker/dockerfile:1
ARG CADDY_RELEASE=2.11.9

FROM --platform=$BUILDPLATFORM caddy:${CADDY_RELEASE}-builder AS builder
ARG TARGETOS
ARG TARGETARCH

RUN --mount=type=cache,target=/go/pkg/mod \
    --mount=type=cache,target=/root/.cache/go-build \
    GOOS="$TARGETOS" GOARCH="$TARGETARCH" CGO_ENABLED=0 \
    xcaddy build --with github.com/caddy-dns/cloudflare@v0.2.4 \
    && go version -m /usr/bin/caddy | grep -F "GOARCH=$TARGETARCH"

FROM caddy:${CADDY_RELEASE}

COPY --from=builder /usr/bin/caddy /usr/bin/caddy
