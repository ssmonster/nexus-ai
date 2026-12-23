# Nexus AI

A full-stack AI chat application starter built with **React + TypeScript** and **FastAPI**.

## Get the complete source

The complete project is packaged as `nexus-ai-source.tar.gz.b64` in this repository. It is base64-encoded so it can be stored through GitHub's text-file interface.

Download that file, then decode it:

```bash
base64 -d nexus-ai-source.tar.gz.b64 > nexus-ai-source.tar.gz
tar -xzf nexus-ai-source.tar.gz
cd nexus-ai
```

On macOS, use `base64 -D -i nexus-ai-source.tar.gz.b64 -o nexus-ai-source.tar.gz`.

## Included

- React + TypeScript frontend
- FastAPI backend with JWT authentication
- Persistent conversations and messages
- Server-Sent Events (SSE) chat streaming
- Configurable mock and OpenAI-compatible LLM providers
- PostgreSQL / Redis Docker Compose configuration
- Alembic migrations and backend tests
- GitHub Actions workflows and implementation documentation

## Quick start

From the extracted project root:

```bash
cp .env.example .env
# Set a strong SECRET_KEY in .env
docker compose up --build
```

Then open:

- Frontend: http://localhost:8080
- API documentation: http://localhost:8000/docs

The mock provider works without an external model API key. Configure a provider in `.env` to use a hosted model.

## Project status

This is an initial starter release. Document ingestion / RAG and usage analytics are planned follow-up milestones. See `docs/IMPLEMENTATION_STATUS.md` in the source package for current implementation boundaries.

## Security

Do not commit real credentials, production secrets, access tokens, or private user documents. Start from `.env.example` and use unique secrets locally and in production.

## License

MIT.
