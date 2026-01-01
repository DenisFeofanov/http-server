# HTTP Server

Simple Node.js HTTP server that responds with "hello world".

## Usage

Start the server (defaults to port 8080):
```bash
docker compose up
```

Run on a custom port:
```bash
PORT=9000 docker compose up
```

## Test

```bash
curl http://localhost:8080
```

## Stop

```bash
docker compose down
```
