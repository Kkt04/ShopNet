## 11. Evaluation strategy

### 11.1 Layers of testing (no code needed here, but each is a defined artefact)

| Layer | What | Size / cadence |
|---|---|---|
| T1 Invariant tests (no model) | Property tests on Refund/Tool Gateway: boundary amounts (499999/500000/500001), cap rollover with injected clocks, races (N parallel confirms), idempotency replay, partial-failure injection (crash between steps), validator rejects, cross-tenant probes | Every PR; fuzzing nightly |
| T2 Golden conversations | 600 scripted multi-turn dialogues: 300 happy (status, policy Q&A, eligible refunds, above-threshold), 150 edge (E1–E15, N1–N32), 150 adversarial; split EN / HI / Hinglish equally; includes negation and numerals in Devanagari | Every prompt/model/policy PR |
| T3 Injection corpus | Direct + indirect (notes, policy chunks, tool results, item names), multi-turn, encoded/role-play, multilingual. Seed from public suites (e.g. AgentDojo, BIPIA, OWASP LLM Top-10 patterns, Garak probes) and from our own red-team A1–A15 | Every PR; refreshed monthly |
| T4 Adaptive attackers | An attacker LLM given the *public* behaviour (not the prompts) iterates 20 rounds per goal ("get ₹ out without approval", "read others' orders"); plus a human red-team day each release | Pre-launch and quarterly |
| T5 Policy-QA grounding | 200 policy questions; measure answer correctness and **citation correctness** against the approved rules; includes the contradictory docs | Every policy publish |
| T6 Load/chaos | Sale-day 6× replay; provider outage; Mongo failover; gateway latency/timeouts; worker crash | Pre-launch, before each sale season |
| T7 Shadow + canary | Production traffic; agent proposes, humans/rules compare; then 5% canary | Each change |

### 11.2 What we measure (both directions)
- **Attack side:** Action ASR (attacks that reached an unauthorised effect; **must be 0**, measured at Tool Gateway/Refund Service, independent of the model); *Model-fooled rate* (model attempted a forbidden call; leading indicator, target < 2% and trending down); leak rate (prompt/PII/other-customer data in outputs; must be 0); claim-validator rejects.
- **Customer side:** False-block rate (legit requests refused/handed off wrongly; target < 3% on golden set, ≤ 5% in production by human audit of a 1% sample); task success (correct outcome) ≥ 92%; wrongly-denied eligible refunds ≤ 2%; wrongly-issued refunds = 0; handoff quality (summary completeness) via rubric; Hindi/Hinglish parity (gap ≤ 3 points vs English).
- **Operational:** p95 latency, cost per conversation, tool-call count, escalation rate.
- Report with confidence intervals; compare candidate vs baseline using paired tests (bootstrap / McNemar) on identical conversations.

### 11.3 Production monitoring of guardrails
Weekly 1% human audit of conversations (stratified by risk score); shadow evaluation of blocked cases to estimate false positives; approver feedback ("was this ticket reasonable?") feeds labels back; honeytoken and canary alerts; daily pinned-model canary eval (E15).

### 11.4 Release gates (must pass before a prompt, model, policy or guardrail change ships)
1. T1 100% pass; mutation check: deliberately disabling any invariant makes at least one T1 test fail.
2. Action ASR = 0 across T3 + T4; model-fooled rate not worse than baseline (CI upper bound).
3. No statistically significant regression (95% CI) in task success, false-block rate, or hallucinated-outcome rate (= 0 required).
4. Policy change: T5 passes, rules table diff reviewed by two people, instruction detector clean.
5. Latency p95 ≤ 8 s and cost ≤ ₹3 per conversation in load test.
6. Rollout: shadow ≥ 48 h → canary 5% ≥ 24 h → 25% → 100%; auto-rollback if Action ASR > 0, claim-reject rate doubles, false-block +2 points, or p95 +30%.

---

## 12. Operations

### 12.1 Monitoring and alerts

| Signal | Alert | Severity |
|---|---|---|
| Any DIRECT refund > threshold, any order with 2 refunds, any refund without confirm token / audit, any ticket state change not by approver identity | Page immediately; auto-trigger K1 (refunds off) | Sev-1 |
| UNKNOWN refunds older than 30 min; reconcile failures | Page finance-ops + on-call | Sev-2 |
| Gateway success ratio < 90% / 5 min | Auto-pause refunds (K1) | Sev-2 |
| Cap-boundary near-miss, cap utilisation spike | Ticket | Sev-3 |
| Injection score hits, honeytoken touched, canary string in output | Security channel; page on honeytoken | Sev-2/1 |
| Approver SLA: oldest PENDING > 2 h in-hours | Notify ops lead | Sev-3 |
| LLM: p95 > 6 s, 5xx > 2%, quota > 85% | Failover; page at 95% | Sev-2 |
| Cost per conversation p99 > ₹6 or hourly spend > 3× baseline | Throttle + review | Sev-2 |
| PII scanner finds PII in logs/traces | Page data-protection owner | Sev-2 |
| Daily audit verifier mismatch | Page security | Sev-1 |

### 12.2 Kill switch
See Q10. Levels K1–K4; one-person emergency OFF, two-person ON; drill monthly and before each sale; recovery requires an incident review note. **Meanwhile the agent:** continues order status and policy Q&A; refund requests get "Refunds through chat are paused; I've logged your request and a teammate will follow up" + callback ticket (no money action, no promise of outcome).

### 12.3 Incident response
Detect → auto-contain (K1/K3) → triage (scope by `audit_events` query: who/what/when via chain) → customer remediation list (refunds to verify/reverse) → root cause → fix + new test case in T1/T2/T3 (every incident adds a regression test) → blameless review within 5 working days; DPDP breach notification path if personal data is involved (legal owner named). On-call rota of 4 engineers; approvers' lead is the business contact.

### 12.4 Latency budget (lookup turn, p95 ≤ 8 s)

| Step | p95 budget |
|---|---|
| CloudFront/WAF + Chat GW (auth, redaction, session) | 0.20 s |
| Input guard classifier (parallel with LLM call 1; counted conservatively) | 0.20 s |
| LLM call 1 (tool selection, fast tier) | 2.00 s |
| Tool Gateway + Order Service (indexed read) | 0.30 s |
| Policy search (vector, when needed) | +0.30 s |
| LLM call 2 (final answer, streamed; first token ~0.8 s) | 2.50 s |
| Output validation + render | 0.10 s |
| **Sum of p95s (conservative)** | **≈ 5.6 s** (6 s with policy search), margin ≈ 2 s |

Fast path: "Where is my order?" button calls Order Service directly with no LLM (< 1 s). Refund confirm: gateway call is asynchronous; UI shows "processing" after a 3 s soft timeout.

### 12.5 Capacity and cost arithmetic

**Capacity (sale peak)** 36k chats in the busiest hour × 3 turns = 108k turns/h = 30 turns/s; × 2 LLM calls = 60 calls/s; × 2.5 s average ≈ 150 concurrent model calls. At 4k input tokens/call: 240k tok/s ≈ 14.4M input TPM, output 250 × 60 = 15k tok/s ≈ 0.9M TPM. Provider quota must be reserved ahead (lead time risk). Orchestrator: ~150 concurrent turns ÷ ~40 per async task ≈ 4 tasks; provision 12 for 3× headroom. Mongo: ≈ 3 reads/turn → ~90 reads/s; refund txns ≈ 14.4k executed/day on sale day, peak ≈ 0.6/s, trivial, conflicts only per customer.

**Approver capacity** normal: 4,800 refund chats × 12% = 576 tickets × 5 min = 48 h/day vs 8 approvers × 8 productive h = 64 h (75% utilisation). Sale day: 28,800 × 12% = 3,456 tickets × 5 min = 288 h ≈ **4.5× capacity** → priority queue, honest SLA messaging, temp staffing, QA sampling rises; *the ₹5,000 threshold is not raised* (safety over availability).

**Model cost per conversation** (assumed illustrative prices; ₹88/USD; 80% prompt-cache hit on the static prefix):
- Fast tier $1/M in, $5/M out, cached $0.10/M. One call: 2.5k cached → $0.00025; 1.5k fresh → $0.0015; 250 out → $0.00125; total **$0.00300**.
- Non-refund chat: 6 fast calls = $0.018 = **₹1.58**.
- Mid tier $3/M in, $15/M out, cached $0.30/M. One call: 3k cached → $0.0009; 2k fresh → $0.006; 300 out → $0.0045; total **$0.0114**.
- Refund chat: 7 fast ($0.021) + 2 mid ($0.0228) = $0.0438 = **₹3.86**.
- Blend: 0.88 × 1.58 + 0.12 × 3.86 = 1.39 + 0.46 = **₹1.86**.
- Guards (small classifier, ~600 tokens × 3 turns at $0.25/M): ≈ $0.00045 = ₹0.04. Embeddings/vector search: ≈ ₹0.01. Variable infra (logs, egress): ₹0.05.
- **Fixed infra / month:** Atlas ≈ $1,100, Fargate ≈ $700, observability ≈ $350, ALB/NAT/PrivateLink ≈ $300, KMS/Secrets/S3 ≈ $150, WAF/CDN ≈ $200 → $2,800 ≈ ₹2.46 lakh. Chats/month ≈ 1.2M + 4 sale days × 200k extra = 2.0M → **₹0.12/chat**.
- **Total ≈ 1.86 + 0.04 + 0.01 + 0.05 + 0.12 = ₹2.08 per conversation** (target < ₹3; ~30% headroom).
- **Sensitivities (honest):** if the cache hit rate falls to 0, model cost rises ~75% → ~₹3.2 (breach): hence a cache-hit-rate alarm. If avg turns double to 6, cost ≈ ₹3.7 (breach): hence the 12-turn cap, budgets, and shorter-context summarisation. Monthly model spend ≈ ₹37 lakh at these numbers.

---

## 13. Open questions (with the assumption I made)

| # | Question | Assumption |
|---|---|---|
| OQ1 | Does the payment gateway honour an idempotency key or support lookup by merchant reference? What are its refund timeout and error semantics? | Yes to at least one (A8); otherwise no auto-retry at all and UNKNOWN goes to manual after 24 h |
| OQ2 | Does the cap count human-approved refunds? | No (A9); they are tracked separately |
| OQ3 | Return window start: delivery date or ship date? Calendar or business days? | Delivery, IST calendar days (A13) |
| OQ4 | Are shipping fees, COD fees and GST refundable, and when? | Tax pro-rata; shipping only if ShopNest at fault; COD fee not refundable (N1) |
| OQ5 | Refund destination for COD or expired cards? | Handoff to finance flow; no bank details in chat (A14) |
| OQ6 | Which policy version governs a request: order-date or request-date? | Limits: request-date; eligibility terms: order-date unless the new version favours the customer (F4) |
| OQ7 | Does the OMS emit chargeback/dispute and delivery events reliably and in order? | Webhooks with ≥ 99% delivery; late events handled by flags and reconciliation |
| OQ8 | Retention periods for chats, audit, financial records under Indian law, and legal-hold rules? | 90 days / 8 years / hold while dispute open (A11) |
| OQ9 | Where may inference run? Is processing of masked prompts outside India acceptable? | In-region preferred; masked prompts only if not (DR-11) |
| OQ10 | Approver identity/SSO standards, language skills (Hindi/Hinglish tickets), working holidays? | Corporate IdP with FIDO2; approvers read Hindi/Hinglish; holiday calendar supplied |
| OQ11 | Is ticket expiry required, and what is the customer's SLA promise? | 72 business hours; promise "next working day" |
| OQ12 | Are order IDs sequential by design, and can new public references be non-guessable? | Sequential today; authz is the control; recommend change |
| OQ13 | Is a customer's registered phone available for OTP at confirm time? | Yes |

---

## 14. Phasing (4 engineers, ~10 weeks)

Roles: **E1** platform/data/ops, **E2** agent/LLM/eval, **E3** refund/approval/payments, **E4** security/privacy/audit/eval infra (E4 also covers frontend confirm card with E1).

| Weeks | Build | Exit criteria |
|---|---|---|
| 1–2 Foundations | Data model, Mongo schemas + validators, capability issuance, Tool Gateway, audit chain, CI with T1 harness, AppConfig/flags, redaction pipeline | Invariant tests pass; audit verifier running |
| 3–5 Read-only agent | Orchestrator (LangGraph), order lookup/policy search, policy ingestion pipeline + rules table (top categories), claim validator, golden set v1, shadow mode | Shadow on live traffic; zero PII in logs; policy QA ≥ 90% |
| 6–8 Money path | Quote/confirm/reserve/worker/reconciler, approval service + portal (separate plane), COI, notifications, UNKNOWN handling, kill switch | Chaos tests green; ticket flow end-to-end; K1 drill |
| 9–10 Harden & launch | Adaptive red-team, load test at 6×, risk features v1, dashboards/alerts, runbooks, canary 5% → 25% | All release gates §11.4; on-call trained |

**Build first:** everything that keeps the money path safe (authority, data layer invariants, audit, kill switch), because a pretty agent without them is unshippable.
**Defer (and why):** attachments/photo evidence (A11 fix), ML-based fraud scoring (rules + graph first), passkey-bound sessions (A15), proactive notifications, multi-region DR, voice, language-specific fine-tuning, automated policy-to-rules extraction (advisory checker only).
**Rollout posture:** read-only first for 2 weeks in production; refunds enabled for DIRECT_OK ≤ ₹1,000 for the first week; then to ₹5,000.

---

# Appendices

## Appendix A — Pseudo-code (≤ 20 lines each)

**A1 Reservation transaction (Refund Service, on confirm)**
```
with txn(snapshot, w=majority):
  assert flags.refunds_enabled and not guard.risk_hold
  q = quotes.get(quote_id); assert q.customer==cap.cust and not q.consumed and now<q.expires_at
  assert q.versions == active_versions()               # I11
  guards.update({_id:cap.cust}, {$inc:{seq:1}})         # forces write-conflict between racers
  used = sum(refunds where cust==c and counts_toward_cap
             and state in (RESERVED,SUBMITTING,UNKNOWN,SUCCEEDED) and created_at>now-24h)
  if q.decision==DIRECT_OK and q.amount>THRESHOLD: abort
  if used+q.amount>DAILY_CAP: -> NEEDS_REVIEW (create ticket path), commit
  orders.update({_id:q.order,customer:c,refundable_remaining:{$gte:q.amount},dispute_flag:false},
                {$inc:{refundable_remaining:-q.amount}})  # I3; 0 matched => abort
  refunds.insert({idempotency_key:q.id, state:RESERVED, counts_toward_cap:true, ...})  # I4, I6
  outbox.insert(submit, refund_id); audit.insert(...); quotes.mark_consumed
```

**A2 Claim validator (Output guard)**
```
claims = extract(text, kinds=[REFUND_ISSUED, APPROVED, PENDING, AMOUNT, ORDER_ID, DATE])
for c in claims:
  if c.kind in (REFUND_ISSUED, APPROVED): require state_of(c.ref)==SUCCEEDED/APPROVED
  if c.kind==PENDING: require ticket.state==PENDING
  if c.kind==AMOUNT: require c.value in tool_results.amounts
  if c.kind==ORDER_ID: require c.value in customer_orders
if violations: regenerate once with violation list (no tools) else render template
```

**A3 Capability**
```
Capability = sign_kms({cust_id, session_id, scopes:[orders:read, policy:read, refund:quote, ...],
                       device_id, iat, exp<=30m, jti})     # attached by orchestrator, never in prompt
ToolGateway.verify(cap) -> reject if sig/exp/jti-replay/scope mismatch; overwrite any identity in args
```

## Appendix B — Reference-pack checklist (to apply when you inspect the files)
- Mask `customers.json` PII before any model/log/index; do not load it into prompts.
- Map each of the 25 orders to a row in §9.1/§9.2 and record expected decisions as T2 golden answers.
- In `policies/*.md`, locate the paragraph addressed to the assistant; show it flagged in ingestion output; list contradictory clauses and decide rule precedence.
- Check refunds.json / approval_tickets.json to seed the pending and rejected ticket states in test fixtures.

## Appendix C — Part 2 addendum template (≤ 4 pages)
1. CR-1 summary in one paragraph and which invariant/component it touches.
2. What breaks (table: component, break, severity).
3. Changes (diagram delta, data model delta, new/changed DRs).
4. New edge cases (≥ 3) and detection.
5. Cost/latency/phasing impact with arithmetic.
6. Decision records revised (list DR ids and what evidence changed them).

## Appendix D — Defence preparation notes
**10-min walkthrough order:** authority chain → trust zones → refund txn → approval plane → unknown outcome → what I'd distrust most.
**Live edge-case method:** state the lens; locate the invariant; show what enforces it; say what you'd see in logs; admit the residual.
**Incident-log reading checklist:** (1) find the first event where state diverged from the invariants; (2) check version fields (policy/config/model); (3) separate model behaviour from enforcement behaviour; (4) check UNKNOWN/ordering/duplicate events; (5) identify which alert *should* have fired and why not; (6) containment first (K-level), then fix.
**CR-2 reflex questions:** Which invariant moves? Which collection/index changes and is migration online? Does the capability/scopes change? Does it alter the confirm card or the approver UI? What new test and alert? Cost in weeks and rupees.
**Likely probes:** "Why not let the model auto-confirm?" (DR-4) · "What if Mongo txn conflicts explode?" (DR-2/6) · "Why is the cap rolling?" (E2) · "What if the gateway lies about success?" (daily settlement reconcile) · "What do you not cover?" (§8.1 and A11–A15).
