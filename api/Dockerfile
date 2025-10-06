FROM golang:alpine as builder
WORKDIR /build

COPY go.mod go.sum ./
RUN go mod download

COPY . .

RUN CGO_ENABLED=0 GOOS=linux go build -o main .

FROM alpine
WORKDIR /app
COPY --from=builder /build/main .
COPY --from=builder /build/.env .
RUN ls -lh /app
EXPOSE 3000
CMD ["./main"]
