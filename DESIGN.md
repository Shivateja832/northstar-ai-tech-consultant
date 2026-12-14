# AI Tech Consultant — Design

## 1. Problem

Brilliant Directories-style support teams lose time finding product facts, writing customer replies, and converting meetings into quoted work. The system centralizes support memory, requires human review, and preserves source evidence.

## 2. Architecture

```text
Public help center sitemap
          |
          v
Knowledge Brain (Python/FastAPI)
SQLite/FTS + source metadata + optional model gateway
          |
          +--> Inbox Agent (TypeScript/Node)
          |    Draft, learning, human send, guarded Gmail/SMTP
          |
          +--> Meeting Agent (Python/FastAPI)
               Chunk transcript, extract scope, estimate, compare, approve
```

The static workspace calls all three APIs. The Inbox and Meeting agents call the Knowledge Brain API rather than copying its indexing or retrieval code.

## 3. Features and reasons

- Full-text/keyword retrieval instead of a hosted vector dependency keeps the demo reproducible and source-citable.
- Screenshots are stored with article URL and alt text. Vision analysis is optional because provider credentials, consent, billing, and privacy terms are external dependencies.
- Sitemap change detection updates changed articles and deactivates removed articles.
- Draft replies require human review and retain learning feedback only after a human records the sent answer.
- Auto-send is disabled by default and requires repeated unchanged, positively rated sends, a safe intent, and provider credentials.
- Scope extraction supports revision comparison and human internal approval. Proposals are never automatically sent.

## 4. Data and reliability

SQLite stores knowledge, expert answers, meeting revisions, and Inbox learning locally. Render free-tier filesystems are ephemeral, so the current demo is not a durable production system. Retry/recovery behavior is resumable for sitemap crawling, but vision failures are recorded as warnings and text indexing continues.

## 5. Model choice

The implementation uses an OpenAI-compatible API because the deployed service already had a configured hosted model endpoint. Claude is not the deployed central model. Model-backed behavior is therefore not claimed unless service health reports `ai_model_configured: true`. Without a model, retrieval and rule-based fallbacks remain usable and clearly labeled.

## 6. Security and safety

- Non-health APIs require the shared bearer token in hosted deployments.
- API docs are disabled while bearer protection is enabled.
- Gmail, SMTP, and provider keys are environment variables only.
- Recording and vision processing require consent.
- Sensitive/refund/billing intents stay human-reviewed.

## 7. Dropped or deferred features

- Paid persistent databases and backups were intentionally not enabled on the free demo tier.
- Real Gmail delivery depends on valid OAuth values and a live consented mailbox.
- Real recording transcription depends on a valid provider key and consented audio.
- Production identity, per-user authorization, monitoring, backups, and model cost budgets were not implemented.

