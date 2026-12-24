FROM golang:1.16

WORKDIR /usr/src/app


ENV PORT=8080

ENV REQUEST_ORIGIN=https://example.com

COPY . .

RUN go test ./...

RUN go build

RUN chmod +x ./server


CMD ["./server"]


