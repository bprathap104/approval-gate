# Build from repo root:
#   docker build -f approval-gate/api/Dockerfile -t jit-approval/approval-gate-api:local .
FROM golang:1.25 AS builder
ARG TARGETOS
ARG TARGETARCH

WORKDIR /workspace
COPY argocd-ephemeral-access /argocd-ephemeral-access
COPY approval-gate/api /workspace/api

WORKDIR /workspace/api
RUN go mod tidy
RUN CGO_ENABLED=0 GOOS=${TARGETOS:-linux} GOARCH=${TARGETARCH:-amd64} go build -a -o /out/approval-gate-api .

FROM gcr.io/distroless/static:nonroot
WORKDIR /
COPY --from=builder /out/approval-gate-api /approval-gate-api
USER 65532:65532
EXPOSE 8090
ENTRYPOINT ["/approval-gate-api"]
