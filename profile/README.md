# Operational Knowledge System (OKS)

A governed system for capturing, governing, and retrieving an organization's **operational knowledge** — runbooks, SOPs, controls, workflow maps, and taxonomies — as first-class, auditable artifacts rather than free-floating documents.

## Why OKS

Operational knowledge tends to rot: it scatters across wikis and chat, drifts out of date, and offers no way to tell trustworthy guidance from stale guesswork. OKS treats each piece of knowledge as a **governed artifact** with an explicit lifecycle, so what surfaces in front of an operator is current, authorized, and accountable.

## What it does

- **Governed lifecycle.** Every artifact moves through an auditable state machine — draft → in&nbsp;review → approved → published — with distinct lifecycle, validation, and status axes. Scheduled governance sweeps keep published knowledge honest (stale detection and needs-review escalation).
- **Context-aware retrieval.** A retrieval request assembles a governed *context object* (identity, session role, access pathway, risk) in a fixed precedence order, then ranks results through eligibility gating, applicability rules, and an explainable scoring pipeline — so the right knowledge reaches the right role, on the right pathway, at the right risk level.
- **Access pathways and planes.** Requests are bound to interface planes and access pathways, letting one governed corpus serve chat, API, embedded-workflow, and automation consumers under a single governance model.
- **Auditable by design.** Governance transitions, retrievals, and scheduled jobs emit structured events through an outbox, giving a complete operational trail.

## Architecture

OKS runs as a **modular monolith** (Node.js, Fastify, PostgreSQL) for request/response work, paired with a **per-environment worker** that hosts scheduled governance jobs. PostgreSQL is the single datastore; there is no external bus or job runner — the worker uses in-process commands with advisory-lock single-flight.

## Repositories

- [**oci-oks-service**](https://github.com/so-sigh-eh-T/oci-oks-service) — the executable service: API process + worker.
- [**oci-oks-implementation-v1**](https://github.com/so-sigh-eh-T/oci-oks-implementation-v1) — the planning workspace: work packets, milestone audits, compliance checks, and release gates.

## About

OKS is built by **Smaller Circle** — [smallercircle.com](https://smallercircle.com/).
