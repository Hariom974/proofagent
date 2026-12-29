# ProofAgent — Agents chat. ProofAgent finishes.
Customer-support agent for **Future AGI Hacks** (Track: Best agent for a real job; also memory + evals story).
Resolves cases end-to-end (refund, delivery, billing, warranty, subscription, account), recalls customer memory, runs guardrails (injection/PII/policy), self-evaluates before sending, and shows trace + eval score on every run.
## Future AGI integration
Follows Future AGI evaluate/guard/observe pattern and Omega Memory pattern (docs.futureagi.com; open-source future-agi/omega, future-agi/future-agi, traceAI). In-app eval engine scores groundedness/policy/resolution/tone; benchmark suite 8/8; trajectory recorded per run. To connect cloud tracing: create free Future AGI account, set FI_API_KEY/FI_SECRET_KEY/FI_PROJECT_NAME and instrument with traceAI (fi-instrumentation-otel) — keys never in repo.
## Run
npm install && npm run dev · npm test · npm run build
Working demo: 60 sample cases clearly labelled. Agent logic is deterministic policy engine in src/lib.ts (BYOK LLM can replace reply drafting; actions/evals stay).
Built by Hariom Kushwaha (solo). AI assistance disclosed.
