FROM golang:1.22-alpine AS builder
WORKDIR /src
COPY go.mod main.go ./
RUN CGO_ENABLED=0 go build -o /monappgo .

FROM scratch
ENV APP_VERSION=1.0
COPY --from=builder /monappgo /monappgo
EXPOSE 8080
ENTRYPOINT ["/monappgo"]
