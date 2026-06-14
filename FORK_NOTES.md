# Fork Notes

This is a fork of **[pewdiepie-archdaemon/odysseus](https://github.com/pewdiepie-archdaemon/odysseus)**
(AGPL-3.0-or-later). All original copyright and license notices are preserved per
the license. This file documents what this fork changes and why — it is **not** a
plain copy.

Tested on: Apple Silicon (M1, 8 GB RAM), macOS, native install via `start-macos.sh`,
local models served by Ollama.

---

## Fixes in this fork

### 1. Discovered local model servers are now auto-registered on startup  (`app.py`)
**Problem.** On a fresh install, Odysseus discovers local model servers (Ollama,
llama.cpp, LM Studio, Apfel) and logs them, but the model picker is built only
from `ModelEndpoint` rows saved in the database. Nothing seeds those rows from
discovery, so a brand-new install shows **zero models** until the user manually
adds an endpoint in Settings. This reads as "the app is broken" to a first-time
user.

**Fix.** Added a fire-and-forget startup task `_seed_local_endpoints()` that runs
discovery and inserts a `ModelEndpoint` for each reachable **loopback** server
that isn't already registered. Only `localhost`/`127.0.0.1` hosts are seeded (so a
reachable Docker host alias can't create a duplicate of the same server), existing
rows are never duplicated, and the whole thing is wrapped so a failure can never
block startup. Verified by wiping `model_endpoints` and confirming the picker
repopulates automatically on the next boot.

### 2. No more spurious embedding-endpoint warning on boot  (`src/embeddings.py`)
**Problem.** `get_embedding_client()` always probed a hardcoded Ollama embeddings
URL (`/v1/embeddings` with model `all-minilm:l6-v2`) even when no embedding
endpoint was configured. On a default install that model isn't pulled, so Ollama
returns 404 and the app logs `HTTP embedding API unavailable` on every boot before
falling back to FastEmbed — contradicting the module's own documented behaviour
("FastEmbed is the zero-config fallback").

**Fix.** Only probe the HTTP embedding API when an endpoint is actually configured
(`EMBEDDING_URL` or a persisted admin endpoint). Otherwise go straight to
FastEmbed. Behaviour for users who *do* configure an endpoint is unchanged.

### 3. No more follow-on "Custom embedding lane unavailable" warnings  (`src/embedding_lanes.py`)
**Problem.** `build_embedding_lanes()` always tried to build the custom (HTTP)
lane and logged a warning when it failed — which, after fix #2, it always does on
a default install (×3, once per collection).

**Fix.** Only attempt the custom HTTP lane when an embedding endpoint is actually
configured (reusing the existing `_load_custom_endpoint()` helper). When one *is*
configured but fails, it still warns legitimately.

---

## Observed but intentionally NOT changed

These are real rough edges, but changing them carries risk that outweighs the
benefit, so they are documented rather than patched:

- **`/api/models` ignores `LOCALHOST_BYPASS`.** Its inline auth gate 401s loopback
  callers even when `LOCALHOST_BYPASS=true`, unlike `require_user` everywhere else.
  Fixing it touches auth and deserves dedicated tests before shipping.
- **`requirements.txt` ships `chromadb-client`.** It conflicts with the embedded
  ChromaDB used by the native install (worked around in `start-macos.sh`), but the
  HTTP-only client is the *intended* package for the Docker deployment, which talks
  to a standalone ChromaDB container. A blanket change would break Docker.

---

## Credit
Original project and its design by **pewdiepie-archdaemon** and contributors.
See [`ACKNOWLEDGMENTS.md`](ACKNOWLEDGMENTS.md) and [`LICENSE`](LICENSE).
