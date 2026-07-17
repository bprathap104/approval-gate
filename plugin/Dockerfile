# Build from repo root:
#   docker build -f approval-gate/plugin/Dockerfile -t jit-approval/approval-plugin:local .
FROM golang:1.25 AS builder
ARG TARGETOS
ARG TARGETARCH

WORKDIR /workspace

COPY argocd-ephemeral-access /argocd-ephemeral-access
COPY approval-gate/plugin /workspace/plugin

WORKDIR /workspace/plugin
RUN go mod tidy
RUN CGO_ENABLED=0 GOOS=${TARGETOS:-linux} GOARCH=${TARGETARCH:-amd64} go build -a -o /out/plugin ./cmd/

FROM quay.io/argoprojlabs/argocd-ephemeral-access-plugin:v1.2.0

WORKDIR /workspace
COPY --from=builder --chmod=500 --chown=65532 /out/plugin .
USER 65532
