# MoviePilot for LazyCat MicroServer

LazyCat LPK packaging for [MoviePilot](https://github.com/jxxghp/MoviePilot) V3 (`docker.io/jxxghp/moviepilot-v3:3.4.1`).

- **Package ID**: `shiery.moviepilot`
- **Web UI**: single port 3000 — the container nginx proxies the frontend, `/api`, and SSE
- **First run**: the app opens an initialization wizard — create the admin account and save the generated API Key
- **Rex integration**: point Rex「自建服务订阅」at the app domain with the admin account; supply the API Key when prompted
- **Privacy**: Packaging templates only; no personal domains, tokens, or media data are stored in this repository.
