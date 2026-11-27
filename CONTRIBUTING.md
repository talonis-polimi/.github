# Contributing to Talonis

This document outlines the default development and collaboration workflow across repositories in the **[Talonis (`talonis-polimi`)](https://github.com/talonis-polimi)** organization.

## Branching & Pull Requests

* **Never push directly to `main`** (except during initial repository setup).
* Create a focused branch from `main` using a clear prefix:
  * `feat/<short-name>` — new features or modules
  * `fix/<short-name>` — bug fixes or safety patches
  * `docs/<short-name>` — documentation or website copy updates
  * `chore/<short-name>` — tooling, CI, or config changes
* Open a **Pull Request** describing what changed, why, and how it was verified.
* Request at least **one teammate review** before merging, and ensure automated checks pass.

## Engineering & Security Hygiene

* **No Secrets or Client Data:** Never commit `.env` files, API keys, credentials, real customer network topologies, or un-anonymized interview/audit artifacts.
* **Local Sovereignty First (`mvp`):** Keep LLM execution and scan telemetry strictly local (`localhost` / isolated Docker testbed). Do not introduce outbound cloud API calls for scan payloads.
* **Deterministic Safety Guardrails (`mvp`):** Keep safety enforcement purely deterministic (zero LLM calls inside guardrail logic) and verify `pytest tests/test_guardrails.py -v` passes before opening a PR.
* **Keep Modules Focused:** Prefer small, single-responsibility modules and explicit schema validation over monolithic scripts.

## Reporting Security Issues

If you discover a security flaw, do not open a public issue—follow [SECURITY.md](./SECURITY.md) and email **[security@talonis.org](mailto:security@talonis.org)**.