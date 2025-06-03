FROM golang:1.24 AS builder
WORKDIR /app
COPY . .
RUN CGO_ENABLED=0 GIT_DEPTH=0 go build -o api ./cmd/api

FROM alpine:3.21
COPY --from=builder /app/api /bin/app
EXPOSE 8081
ENTRYPOINT [ "/bin/app" ]