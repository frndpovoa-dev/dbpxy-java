ARG VERSION
ARG TARGETOS
ARG TARGETARCH

FROM alpine:3 AS builder
WORKDIR /staging
RUN true \
    && apk add --no-cache curl ca-certificates \
    && curl -L https://github.com/grpc-ecosystem/grpc-health-probe/releases/latest/download/grpc_health_probe-linux-${TARGETARCH} -o grpc_health_probe

FROM localhost:5000/dbpxy-server:${VERSION}-${TARGETARCH}
COPY --from=builder --chmod=755 /staging/grpc_health_probe /workspace/grpc_health_probe
USER 1002
HEALTHCHECK NONE
