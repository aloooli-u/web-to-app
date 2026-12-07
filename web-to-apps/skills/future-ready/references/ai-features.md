# AI features for web/mobile/desktop apps

## High-value patterns
1. **Assistant / support chat** grounded in the app's own content (retrieval over docs/FAQ), with citations and a human handoff.
2. **Semantic search**: embeddings over products/articles/help; works across languages (important for Arabic + English mixed queries).
3. **Smart forms & content**: autofill suggestions, summaries, tone rewriting, alt-text generation.
4. **AI-assisted localization**: LLM draft -> glossary check -> human review -> CI checks (placeholders intact, plural forms complete, RTL layout checked). Keep brand terms in a glossary.
5. **Personalization**: recommendations and notification timing, with opt-out.
6. **On-device AI** for privacy/latency where platform APIs allow (check current OS/vendor support); fall back to cloud with consent.

## Architecture
- Call models from your backend, never from the client with an embedded key. Add per-user rate limits and cost caps.
- Stream responses; show loading and error states; allow cancel.
- Log prompts/outputs with PII redaction; define retention.
- Evaluate with a fixed test set per language; re-run on every prompt/model change.
- Guard against prompt injection when the model reads user-generated content or web pages: treat that content as data, restrict tool permissions, require confirmation for actions.

## Store/compliance
Disclose AI use, handle user-generated-content moderation rules, update privacy labels and policy, provide report/feedback controls for AI output, age-appropriate safeguards.

## Rollout
Pilot behind a feature flag in one language -> measure usefulness, error rate, cost per active user -> expand languages -> add RTL review -> general availability.
