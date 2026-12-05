# Doiron Labs — Umbrel Community App Store

A personal Umbrel app store for self-hosted services that the official store
does not carry.

## Add this store

Umbrel dashboard → **App Store** → **Community App Stores** → **Add app store** →
paste this repository's URL.

## Apps

| App | What it is |
|---|---|
| [doiron-honcho](doiron-honcho/) | Honcho memory server — reasoning long-term memory for AI agents, with Postgres/pgvector and Redis. Needs the Ollama app for embeddings and an OpenAI-compatible chat model for background reasoning. |

## Notes

- Apps are pinned to image digests so an install is reproducible.
- Updating an app means changing `version`, the digest, and `releaseNotes` in its
  manifest; Umbrel then offers the update.
- No secrets live in this repository. Per-install secrets come from `APP_SEED`,
  which umbrelOS generates on the device.