ARG GO_VERSION=1.21
ARG ALPINE_VERSION=3.19

# ---- Build stage ----
FROM golang:${GO_VERSION}-alpine AS builder

WORKDIR /src

# Pre-copy go.mod (and go.sum if present) for better layer caching.
COPY go.mod ./
RUN if [ -f go.sum ]; then go mod download; fi

# Copy the rest of the source.
COPY . .

# Build a fully static binary.
RUN CGO_ENABLED=0 GOOS=linux go build -ldflags="-s -w" -o /out/hello-api .

# ---- Runtime stage ----
FROM alpine:${ALPINE_VERSION}

RUN apk add --no-cache ca-certificates \
    && addgroup -S app && adduser -S app -G app

WORKDIR /app
COPY --from=builder /out/hello-api /app/hello-api

USER app

EXPOSE 9090

ENTRYPOINT ["/app/hello-api"]
