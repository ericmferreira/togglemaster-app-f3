# --- Builder ---
FROM golang:1.27-alpine AS builder

ENV GOTOOLCHAIN=local

RUN apk upgrade --no-cache && \
    apk add --no-cache git ca-certificates tzdata

WORKDIR /app

# Copy original source code
COPY . .

# Build-time compatibility fixes
# Original repository files remain unchanged
RUN sed -i '/github.com\/jackc\/pgx\/v4\/stdlib/d' go.mod && \
    sed -i '/"crypto\/sha256"/d' handlers.go && \
    sed -i '/"encoding\/hex"/d' handlers.go && \
    sed -i '/"fmt"/d' key.go && \
    sed -i '/"fmt"/d' main.go && \
    sed -i 's|"github.com/jackc/pgx/v4/stdlib"|_ "github.com/jackc/pgx/v4/stdlib"|g' main.go

# Resolve and remediate vulnerable dependencies
RUN go mod tidy && \
    go get golang.org/x/crypto@v0.55.0 \
           golang.org/x/text@v0.41.0 && \
    go mod tidy && \
    go mod download && \
    go mod verify

# Verify compiler version
RUN go version

# Compile static binary
RUN CGO_ENABLED=0 GOOS=linux go build \
    -mod=readonly \
    -ldflags="-s -w" \
    -o /app/server .

# --- Runtime ---
FROM gcr.io/distroless/static-debian13:nonroot

WORKDIR /app

COPY --from=builder /app/server /app/server

USER 65532:65532

EXPOSE 8001

ENTRYPOINT ["/app/server"]