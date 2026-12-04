# --- Builder ---
FROM golang:1.27-alpine AS builder

ENV GOTOOLCHAIN=local

RUN apk upgrade --no-cache && \
    apk add --no-cache git ca-certificates tzdata

WORKDIR /app

COPY . .

# Build-time compatibility fixes
# Original repository files remain unchanged
RUN sed -i 's|"context"|"os"|g' evaluator.go

# Resolve and verify dependencies
RUN go mod tidy && \
    go get golang.org/x/net@v0.62.0 && \
    go mod tidy && \
    go mod download && \
    go mod verify

RUN go version

RUN CGO_ENABLED=0 GOOS=linux go build \
    -mod=readonly \
    -ldflags="-s -w" \
    -o /app/server .

# --- Runtime ---
FROM gcr.io/distroless/static-debian13:nonroot

WORKDIR /app

COPY --from=builder /app/server /app/server

USER 65532:65532

EXPOSE 8004

ENTRYPOINT ["/app/server"]