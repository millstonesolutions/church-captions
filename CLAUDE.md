# CLAUDE.md — Church Captions

Local live captions for church services (Python, FastAPI, mlx-whisper, Apple Silicon). Owner: Heath
(church AV/IT). Church-use license (Millstone Solutions LLC). Target: an 8 GB M1 Mac at the church,
fed from an X32 over X-USB; developed on a MacBook Pro.

## Layout
- `hub/server.py` — FastAPI app: pages, WebSocket fan-out, control API, and the settings `SCHEMA`.
  The settings page is generated from `SCHEMA`; POST `/api/config` only accepts keys listed there,
  coerced and clamped. `ui` picks the control (`channel` dropdown, `segmented`, `number`); numeric
  fields default to slider + box.
- `hub/stt.py` — audio capture → webrtcvad → whisper per utterance. Reads `self.cfg` every frame so
  GUI changes are live; device/channel/model changes restart it (`restart: "stt"` in the schema).
  `_keep()` drops hallucinated segments (confidence, no-speech, compression ratio, stock phrases).
- `hub/vocab.py` — builds Whisper's prompt from the lexicon and fixes near-miss spellings.
- `tools/build_lexicon.py` — WEB verse-per-line text → `data/lexicon.json`. `tools/ab_test.py` A/Bs it.
- `hub/public.py` + `relay/relay.py` — public captions. Hub POSTs to the relay (outbound, Bearer key);
  relay fans out over SSE. Stdlib only on the relay side. Off unless `public.enabled`; heartbeat every
  20 s, relay goes dark after 75 s without one. Production relay: Oracle VM behind Caddy at
  `https://fbcld.first-baptist.church/captions/` (see the fbcld-roku CLAUDE.md for that host).
  `reader.html` uses a *relative* `static/caption-client.js` so the same page works under `/captions/`.
- `run.command` + `tools/make_launcher.sh` — the double-click launcher. The app in /Applications is an
  osacompile applet that runs this checkout's `run.command` detached (start hub + caffeinate if port is
  free, then open /settings). Icon drawn by `tools/launcher_icon.swift`; Assets.car must be deleted or the
  default script icon wins, and the bundle is re-signed ad hoc after editing.
- `config.example.yaml` is committed; `config.yaml` is created from it on first run and is gitignored
  (it holds the settings password).

## Things that bit us
- **Whisper reads only the last ~223 prompt tokens** (`decoding.py`: `prompt_tokens[-(n_ctx//2 - 1):]`),
  and a Bible name costs ~5 tokens. A long vocabulary list is silently truncated, which is why the
  prompt is packed to `vocab.prompt_tokens` and the full lexicon is used for correction instead.
- Book focus only changes on a *cited* book ("Romans 8", "book of Ruth"), never a bare mention, or every
  "Paul wrote to the Philippians" would swap the prompt.
- Whisper invents "Thank you." and loops ("the Holy Spirit, the Holy Spirit…") on room noise. Keep the
  `_keep()` filters; the stock-phrase drop only applies when the segment is borderline, so a real
  "thank you" from the pulpit survives.
- `ruamel.yaml` round-trips `config.yaml` so the GUI keeps its comments, but it re-indents lists —
  don't string-match YAML list layout.
- The hub was started as `.venv/bin/python hub/server.py` (relative), so `pkill -f church-captions/...`
  misses it. Stop it by port: `kill $(lsof -ti tcp:8787 -sTCP:LISTEN)`.
- **PortAudio lists devices once, at init.** A hub left running for a week had the X32's USB card
  replugged under it and every start failed with `PortAudioError ... [PaErrorCode -9986]` (CoreAudio
  -10851 in the log). `start()` now re-initialises PortAudio first; `_PA_LOCK` keeps the once-a-second
  status poll out of the terminate/initialize gap (without it: "PortAudio not initialized -10000").
- **Capture and decode share one thread**, so audio queues while the model is busy. On music the meter
  froze 4-7 s at a time and captions drifted behind the room. Decoding is pinned to `temperature=0.0`
  (no fallback retries), partials are skipped while anything is queued, and past `MAX_BACKLOG_S` the
  queue is dropped to rejoin live. `[stt] slow decode` / `skipped ahead` lines in `captions.log` say when.
- Strictness labels: webrtcvad's default is 2, labelled "Normal". Don't relabel so the default reads as
  anything else — volunteers will "fix" it.
- Reader theme lives on `<html>` (`:root.dark`), not `<body>` — on body only the bar changed colour
  because `<html>` kept painting the dark background. Light is the default.
- Reader scrolling (`reader.html`): lines fill from the bottom like a chat (`#log` is a min-height:100dvh
  flex column, `justify-content:flex-end`). The old `padding-bottom:60vh` parked every new line at the top
  of an empty phone screen. "Has the reader scrolled back?" is decided in `toBottom()` when a line arrives,
  against `min(pinned, maxScroll())` - not in the scroll event (delivered late, after the next line already
  pulled the page down) and not against `pinned` alone (a revised partial that gets shorter shrinks the
  page and the browser drags scrollY up with it). No requestAnimationFrame: a busy phone delays frames.
- Pages and scripts are served `Cache-Control: no-cache` (hub middleware, relay `_send`) - phones kept
  running a stale reader after updates. Test the reader with `?v=N` to dodge the browser pane's cache.
- Password-type settings are masked (`MASK`) in GET /api/config; a POST of the mask means "unchanged".
- Brand (FBC kit) on the pages: black, white, cyan `#02CAF2`, blue `#097DDB`, grays; Lato. **No red.**

## Dev loop
```bash
uv venv --python 3.12 .venv && uv pip install --python .venv/bin/python -r requirements.txt
nohup .venv/bin/python hub/server.py < /dev/null > captions.log 2>&1 &
.venv/bin/python tools/ab_test.py            # vocabulary A/B with `say` audio, no mic needed
say "Turn with me to Philippians chapter four"  # live test through the mic
curl -s localhost:8787/api/transcript
```
