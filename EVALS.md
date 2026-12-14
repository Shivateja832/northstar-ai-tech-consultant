# AI Tech Consultant — Evaluation Matrix

The following cases define the quality and failure expectations. Automated tests cover the cases marked **Automated**; provider and Gmail live checks cover the remaining integration boundaries only when valid credentials are available.

## Knowledge Brain

1. Cancel subscription — verify source URL and cancellation guidance.
2. Refund policy — answer only from sources; low-confidence fallback otherwise.
3. Search filter setup — identify settings versus custom development.
4. Homepage layout changes — distinguish settings and custom work.
5. Duplicate listing behavior — retrieve relevant support article.
6. Member login failure — show troubleshooting source.
7. Payment renewal — human review for refund/billing decisions.
8. CRM integration — identify product capability and requirements.
9. Removed sitemap page — deactivated and excluded.
10. Updated sitemap article — changed content refreshes.
11. Long article — bounded and searchable.
12. Screenshot alt text — preserved with article.
13. Vision provider 429 — text crawl continues and warning is recorded.
14. No model key — retrieval-only answer.
15. Invalid model key — no crash; retrieval fallback.
16. Empty question — HTTP 400.
17. Expert task fallback — task created when evidence is insufficient.
18. Expert answer — answer indexed into memory.
19. Plain text upload — accepted.
20. Unsupported document extension — HTTP 415.

## Inbox Agent

1. Billing email — drafts human-review reply.
2. Refund email — never promises refund.
3. Search request — cites Knowledge Brain evidence.
4. Design request — clearly proposes verification.
5. Integration request — identifies external/custom work.
6. Member access — no account-action claim.
7. Complaint — empathetic, fact-grounded draft.
8. Unknown email — human follow-up.
9. Recipient validation — missing recipient rejected.
10. Empty email — HTTP 400.
11. At least 50 sample emails — automatic count check.
12. Human send feedback — streak can advance.
13. Edited draft — streak resets.
14. Low rating — qualification removed.
15. Twenty unchanged sends — eligibility reached.
16. Sensitive category — no auto-send.
17. Gmail invalid grant — actionable safe error.
18. Gmail successful read — newest inbox messages parsed.
19. Gmail successful send — MIME message posted.
20. Copyable reviewed reply — UI state updates.

## Meeting Agent

1. Homepage layout request — requirement extracted.
2. Search filters — requirement extracted.
3. CRM integration — separate custom quote.
4. Billing/refund language — sensitive human review.
5. Long transcript — bounded chunks.
6. Follow-up adds CRM — change marked added.
7. Follow-up removes item — change report identifies removal.
8. No transcript — HTTP validation error.
9. Structured JSON scope — schema valid.
10. Product setting can solve request — lower-cost alternative.
11. Estimate range — total hours and tasks present.
12. Proposal wording — assumptions and unknowns visible.
13. Missing reviewer — approval rejected.
14. Reject scope — internal status only.
15. Approve scope — internal status only.
16. Revision two — saved under same project.
17. Legacy database migration — revision key preserved.
18. Transcript chunk overlap — context retained.
19. Product lookup uses Knowledge Brain API.
20. Proposal is never auto-delivered.

## Cost, speed and provider checks

- Capture model response cost only from provider dashboard usage; do not infer cost from health.
- Measure Knowledge, Inbox, and Meeting response latency separately at least five runs.
- Compare retrieval-only, model-backed, and rule-only modes.
- Record HTTP 429/quota, invalid OAuth, and missing-recording behavior as expected failure cases.
- The repository is protected by unit tests, strict TypeScript type-check, and hosted health smoke checks, not a claim of zero defects.

