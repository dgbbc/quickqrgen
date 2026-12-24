# quickqrgen

A static 25mm QR code printer page served by nginx in a Docker container.

## Run

```sh
docker compose up -d --build
```

Then open http://localhost:8080.

Or without Compose:

```sh
docker build -t quickqrgen .
docker run -d -p 8080:80 quickqrgen
```

The page is in `html/index.html`.
