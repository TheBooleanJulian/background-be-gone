<p align="center"><img src=".github/assets/hero.png" alt="Background Begone: Image background remover as a Telegram bot and a web app, sharing one rembg cutout core" width="100%"></p>

# Background Begone: web app + Telegram bot

One shared cutout core (`bgremove/core.py`, powered by `rembg`/ONNX) with two front ends:

<!-- tbj:badges:start · managed by thebooleanjulian-brand — edits inside are overwritten -->
[![License](https://img.shields.io/badge/license-AGPLv3%20%2F%20Commercial-00E5FF)](LICENSE)
[![thebooleanjulian.dev](https://img.shields.io/badge/by-thebooleanjulian.dev-05060D)](https://thebooleanjulian.dev)
<!-- tbj:badges:end -->

- **Telegram bot** (polling): send, forward, or upload-as-file any image and get a transparent PNG back.
- **Web app** (FastAPI + one `static/index.html`): drag/drop, paste, or pick multiple images, preview on
  different backdrops, download each as PNG. Also usable as a Telegram Mini App.

Both call the same `core.remove_background`, so results are identical. A process-wide semaphore
(`MAX_CONCURRENCY`) keeps web and bot requests from overloading the host.

This repo replaces [transparent-bg](https://github.com/TheBooleanJulian/transparent-bg) (retired 2026-12-10): its photo and
image-file handling, alpha-preserving `send_document` replies and `REMBG_MODEL` switch all live here.

## Screenshots

![Page with the image drop area and preview colours](docs/screenshots/home.png)

## Run

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env      # set BOT_TOKEN (optional for web-only)
set -a && source .env && set +a

python main.py            # web + bot in one process (default)
python main.py web        # web only
python main.py bot        # bot only
```

Web UI at `http://localhost:8080`. API: `POST /api/remove` (multipart field `file`) returns `image/png`.
Health check: `GET /healthz`.

## Telegram Mini App

Set `WEB_URL=https://your-domain` and `/start` will show an "Open web app" button that opens the
web UI inside Telegram. Must be HTTPS.

## Tests

```bash
pip install -r requirements-dev.txt
pytest -q
```

The suite stubs the ONNX model, so it needs no model download and runs fast in CI.

## Hosting note

`rembg` needs Python + onnxruntime and a few hundred MB of RAM, so this **cannot run on Cloudflare
Workers/Pages**. Run it on your own machine (the default, as Zeabur closes on 2026-12-31: `python main.py`),
or on a small VPS, Fly.io, Railway, or any Docker host:

```bash
docker build -t bg-begone .
docker run -d --restart unless-stopped -p 8080:8080 --env-file .env bg-begone
```

The image bakes in the default model so restarts are instant. Put Cloudflare (proxy + DNS, and
optionally Cloudflare Access) in front of the VPS if you want the domain handled there.

The web endpoint is open by default. If you expose it publicly, add Cloudflare Access or rate
limiting, since each request costs CPU.

## Tuning

- `REMBG_MODEL=isnet-general-use` for cleaner hair/fur edges (slower).
- `MAX_DIM` caps the longest side before inference (default 2048).
- Multiple subjects are kept automatically; everything detected as foreground survives.
- Telegram bots can only download files up to 20MB; the bot says so rather than failing silently.

## Stack

- Python, `rembg` (ONNX, CPU) for the cutout, Pillow
- Telegram bot: `python-telegram-bot` (polling)
- Web app and Mini App: FastAPI + Uvicorn serving one `static/index.html`
- Tests: pytest

<!-- tbj:license:start · managed by tbj-brand — edits inside are overwritten -->
## License

This project is dual licensed.

- **Community Edition** — [GNU Affero General Public License v3 (AGPLv3)](LICENSE). Free to use, modify, and self-host. If you distribute a modified version or run it as a network service, you must make the corresponding source available.
- **Commercial License** — for organisations that want to embed, modify, or distribute this software without AGPLv3's obligations. See [COMMERCIAL-LICENSE.md](COMMERCIAL-LICENSE.md).
<!-- tbj:license:end -->

<!-- tbj:footer:start · managed by thebooleanjulian-brand — edits inside are overwritten -->
---

<div align="center">
<sub>Built by <a href="https://github.com/TheBooleanJulian">@TheBooleanJulian</a> · <a href="https://thebooleanjulian.dev">thebooleanjulian.dev</a></sub>
</div>
<!-- tbj:footer:end -->
