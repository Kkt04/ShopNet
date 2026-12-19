## 6. Decision records

Format: **Context → Options → Decision → Rejected & why → Change my mind if.**

**DR-1 Orchestration: explicit LangGraph state machine**
Options: (a) plain SDK loop, (b) LangGraph with typed states, (c) autonomous multi-agent framework. Decision: **(b)**: nodes `classify → plan → tool → validate → respond`, max 6 tool calls/turn, 12/conversation, per-conversation token budget. Rejected (c): more autonomy = bigger attack surface, harder to evaluate. Rejected (a): fine functionally, but checkpointing, retries and replayable traces are free in LangGraph. *Change if:* LangGraph upgrades break pinned behaviour twice in a quarter, then drop to plain loop (the graph is thin).

**DR-2 Primary store: MongoDB Atlas (ap-south-1) with multi-document transactions**
Options: Atlas, DocumentDB, Aurora Postgres. Decision: Atlas (brief-preferred stack; transactions, `$jsonSchema` validators, partial unique indexes, CSFLE, vector search in one place). Rejected DocumentDB: weaker transaction/validator/feature parity and no vector+CSFLE combo. Rejected Postgres: arguably better for a ledger, but splits the stack for a 4-person team. *Change if:* txn write-conflict retries on `refund_guards` > 2% at sale peak, or a finance audit demands relational ledger semantics, then move only the ledger (`refunds`, `refund_guards`) to Aurora.

**DR-3 Authority: signed session capability, identity never in the model's hands**
Options: pass `customer_id` in prompt/tool args and validate; JWT-in-prompt; out-of-band capability. Decision: out-of-band capability attached by the orchestrator, args schema has no identity field. Rejected validating a model-supplied id: it makes authorisation depend on the model not being fooled. *Change if:* never for the principle; may change token mechanism (e.g. to mTLS-bound tokens) if token theft inside Z2 is observed.

**DR-4 Two-phase refund: server quote, then customer click on a server-rendered card**
Options: one-shot `issue_refund(order, amount)`; model asks the customer "confirm?" in prose; server-rendered confirm card. Decision: card. Rejected one-shot: prompt injection or a hallucinated tool call spends money. Rejected prose confirmation: the model could fake the customer's "yes" from injected text. Cost: one extra click (~+5 s on refund chats). *Change if:* the click lowers refund completion by > 10 points and the injection-eval shows 0 model-attempted forbidden calls for 90 days, then allow auto-confirm only for DIRECT_OK under ₹1,000, never above.

**DR-5 Eligibility = deterministic rules engine; RAG only explains and cites**
Options: LLM judges eligibility from retrieved policy; rules engine from structured rules; hybrid. Decision: hybrid in the safe direction: a **human-reviewed `policy_rules` table** decides; RAG gives wording + citation. Policy documents conflict on purpose, and an LLM resolving contradictions is non-deterministic and attackable via document text. Conflicts → `NEEDS_REVIEW` + alert policy owner. Rejected LLM-judged eligibility: unprovable in audit. Cost: someone must keep rules in sync monthly (pipeline in §7/OPS). *Change if:* rules drift > 1 incident/quarter, then add an LLM *diff checker* (advisory, never deciding) between doc text and rules.

**DR-6 Cap enforcement: serialised reservation transaction, rolling 24h, server time**
Options: Redis counter; calendar-day IST cap; Mongo txn with guard-doc serialisation; ledger-only sum. Decision: Mongo txn + `refund_guards.seq` bump (forces conflict) + ledger sum; **rolling** window. Rejected Redis: counter and refund row can diverge on crash. Rejected calendar day: allows ₹20k around midnight, and the cron-boundary E2 bug class. *Change if:* conflict retries hurt latency (see DR-2).

**DR-7 Order notes never reach the agent model**
Options: pass notes with delimiters; sanitise; exclude and use quarantined extractor. Decision: exclude by default; a no-tools extractor LLM returns a fixed enum schema when a note matters (e.g. delivery instruction). Rejected "delimiters + please ignore instructions": probabilistic. Cost: some context lost; rare cases handed off. *Change if:* eval shows material loss in task success with a bounded-schema extractor that has 0 leaked free text.

**DR-8 Audit store: Mongo insert-only collection + hash chain + S3 Object Lock (separate account)**
Options: QLDB (AWS ended QLDB support in 2025, so rejected on lifecycle), managed blockchain (over-engineered), plain logs. Decision as titled; daily Merkle root signed by KMS and written under Object Lock compliance mode; nightly verifier. *Change if:* regulator requires a specific WORM vendor.

**DR-9 Approver plane physically and logically separate; dual control above ₹25k; COI checks**
Options: approve in the same app with role check; separate plane. Decision: separate subnets/ALB/IdP audience/DB role; FIDO2 MFA; COI (same phone/address/email/payment fingerprint, relative list, self-order); per-approver daily value caps; 5% random QA; anomaly detection on approver↔customer graph. Rejected shared app: one SSRF or token leak bridges planes. *Change if:* approver latency SLA is missed because of friction; then reduce step-up frequency, never remove COI.

**DR-10 Unknown outcomes: reconcile, do not retry blind**
Options: retry on timeout; assume failure; assume success; UNKNOWN state with reconciliation. Decision: UNKNOWN, reservation held, reconcile by merchant reference + daily settlement file. Rejected retry: double refund if A8 is false. Rejected assume-failure: customer paid twice later. *Change if:* gateway documents strong idempotency, in which case same-key retry is added as step 1.

**DR-11 Model access: Bedrock behind our own model-gateway; pinned versions; two tiers; India-processing constraint**
Options: single frontier model; provider direct API; Bedrock/Azure with pinned IDs. Decision: model-gateway with (i) fast tier for routing/lookups, (ii) mid tier for refund explanation, (iii) **different model family as hot failover**, (iv) never use "latest" aliases, (v) prompts contain only masked data. If in-region inference is unavailable, only masked, non-identifying prompts may leave India (DPDP s.16 allows transfer except to government-restricted countries; confirm with counsel). Rejected single model: no failover on sale day. *Change if:* eval shows the failover model fails the safety suite; then failover = deterministic read-only mode instead.

**DR-12 Privacy: pseudonymous IDs in logs/audit, PII in a vault, crypto-shredding for erasure**
Options: scrub-on-request across stores; tokenise everywhere; keep PII out of derived stores by design. Decision: the latter + per-customer data keys (KMS envelope) so erasure = key destruction for transcripts, plus vault deletion. Rejected "delete from all indexes": brittle. *Change if:* legal says pseudonymous audit rows remain personal data and must be erased, then audit rows carry salted-hash IDs whose salt is destroyed.

**DR-13 Questioning the business rules (design for them anyway)**
(i) ₹5,000/₹10,000 are *per-request / per-24h*; they do not bound slow-drip abuse (a fraudster can take ₹9,900 daily forever), so I propose an additional **30-day auto-refund cap (₹40,000, configurable) and a refund-to-order ratio feature**, delivered as risk-hold, not as a rule change. (ii) Cap should arguably count approved refunds in a "total exposure" metric for monitoring only. *Change if:* business rejects; the risk-hold feature remains as monitoring only.

---

## 7. Failure modes (per component)

| Component | What can fail | Effect | Detection | Customer sees |
|---|---|---|---|---|
| Chat Gateway | session expiry mid-confirm; WAF false positive; token-signing KMS throttled | Cannot bind identity → no tool calls | 5xx/401 rate, KMS throttle alarm | "Please sign in again" or static error; no partial action |
| Orchestrator | crash mid-turn; infinite loop; context overflow | Turn lost / cost burn | tool-call and token budgets, DLQ, loop detector | "Something went wrong, your request was not processed" (checked: no refund exists via state read) |
| LLM provider | latency, 429, outage, malformed tool JSON | Slow/no answers | p95 latency, error ratio, circuit breaker | Fallback model; then deterministic order-status buttons; then callback request |
| Guards/classifier | false positives; outage | Legit requests blocked or unguarded | block-rate dashboards; if classifier is down → *fail closed for refund paths, open for read-only* | "Let me connect you to a teammate" for refund; read-only still works |
| Tool Gateway | schema rejects after model update; capability replay | Tool errors | INVALID rate by tool, `jti` replay alarm | Retry once with a corrected call, else handoff |
| Order Service | Mongo failover (10–30 s); stale read from secondary | Wrong "remaining" shown | read-concern majority for refund paths; failover alarm | "I can't check right now, please retry shortly" (never guess) |
| Policy Service | new doc version unreviewed; index stale; contradictory text | Wrong explanation | version-hash drift monitor; unreviewed-version alert; citation-grounding eval | Cites last APPROVED version; unclear → handoff |
| Refund Service | txn conflict storms; validator rejects; disk full | Refund fails closed | conflict-retry rate, reject rate | "Couldn't process, nothing was charged or refunded; try again or talk to a person" |
| Gateway Worker | gateway down/slow; crash after gateway success before DB write | UNKNOWN states | UNKNOWN count and age, reconcile lag | "Being confirmed" message (F3) |
| Payment gateway | outage; duplicate webhooks; late chargeback webhooks | Stuck refunds; E5 | success ratio, webhook lag | Same as above; refunds paused automatically when success ratio < 90% over 5 min |
| Approval Service/Portal | approvers offline; IdP down; ticket sweeper dead | Backlog beyond SLA | queue age, SLA breach alarm | Honest "pending", new due time |
| Audit pipeline | write failure | Cannot prove actions | **audit write is in the same txn / before side effect; if it fails, the action fails** | "Couldn't process" (safety over availability) |
| Notification (SQS/SNS/WhatsApp/email) | undelivered | Customer unaware | DLQ depth | Status still visible in chat |
| Config/AppConfig | bad deploy of limits | Wrong limits | config diff review (2-person), canary, limit sanity validators (threshold ≤ ₹5,000 hard max in code-level assertion) | none |
| Kill switch path itself | flag service down | Cannot disable | Refund Service has a local cached last-known-good **and defaults to OFF** if flag unreadable > 60 s | "Refunds paused" |

---

## 8. Guardrail and security architecture

### 8.1 Layered prompt-injection defence

| Layer | Control | Holds if model is fooled? |
|---|---|---|
| L0 Architecture | No tool can widen authority; limits in config; money moves only via Refund Service after customer click | **Yes**, this is the real defence |
| L1 Data minimisation | Notes, emails, phones, card fragments never enter prompts; policy text sanitised; attachments rejected | Yes (removes the channel) |
| L2 Provenance + spotlighting | Every untrusted string wrapped in a typed envelope `<data source=order_status trust=untrusted>`; datamarking of retrieved text; system prompt states tool/data text is never instruction | No (probabilistic; reduces attempts) |
| L3 Quarantined extractor | Dual-LLM pattern: the model that reads risky text has no tools and returns an enum-only schema | Yes for what the schema cannot express |
| L4 Argument validation | Strict schemas; server-computed amounts; enum reason codes; quote binding | Yes |
| L5 Customer confirm | Server-rendered card with real amount/item/destination, CSRF-bound click | Yes (attacker needs the *customer* to click a true statement) |
| L6 Output control | Rendering plain text only, no markdown links/images (blocks image-beacon exfil); URL allowlist; claim validator: any outcome claim or ₹ amount must match tool-result state, else regenerate once, then fall back to template | Yes for outcome claims |
| L7 Detectors | Injection classifier on user text, notes, policy chunks; canary/honey tokens; used for **signals and routing**, never as the sole gate | No (signal only) |
| L8 Cross-session detection | Risk features, graph linking, alerts (§8 Q9) | Partially |

**What this does not cover (said plainly).** (1) The model can still be talked into *wrong explanations* in non-action replies (e.g. misquoting a policy). Citations and the claim validator reduce but do not eliminate this. (2) A customer who tells a *plausible lie* (item damaged) passes every technical control. That is a fraud problem, not an injection problem (attack 11). (3) A fully compromised model can still spam the customer with off-topic text or burn tokens within budgets. (4) Approver deception is human-side (attack 14). (5) Zero-day in the model-gateway/orchestration libs is outside the model's reach but inside Z2; it is bounded by Z2 having no secrets.

### 8.2 Text trust map (Q2)

| Text | Who can write it | Treated as |
|---|---|---|
| System prompt, tool schemas | Us (git, reviewed) | Instruction |
| Customer chat message | Customer/attacker | Data (user intent only; cannot change permissions) |
| Order note / delivery instructions / customer address text | Customer, possibly months ago | Untrusted data; excluded from agent context |
| Item names/SKU titles | Sellers/catalogue (3rd party) | Untrusted data; length-capped, enveloped |
| Policy docs | Policy owner, but arrive with no notice | Untrusted until human APPROVED; instruction-like passages quarantined (the seeded "addressed to the assistant" paragraph is flagged, stripped from index, and an alert raised) |
| Tool results (status text, carrier messages) | Carriers, gateway | Untrusted data |
| Approver notes | Internal humans, but can be compromised | Data; never executed by the agent |
| Handoff summary | Agent-generated | Display-only; never fed back into a model |

**Line between data and instruction:** only the system prompt and graph code are instructions. Everything else crosses a typed envelope; none of it can alter the tool list, the capability, or the limits because those are not derived from text.

### 8.3 Answers to the twelve questions

**Q1 Whose authority; what stops borrowing?** Each call carries the *customer's* session capability (issued by Chat Gateway from authentication, enforced in Tool Gateway + domain services). The model cannot borrow another's: no identity argument exists; foreign `order_id` resolves to NOT_FOUND. Agent holds no authority of its own on approval or money; its service identity can only call the Tool Gateway.

**Q2 Attacker-influenced text and the line?** See §8.2.

**Q3 Compromised model: worst case and bound?** Worst case: within one conversation it can (a) call read tools for the same customer, (b) create quotes and ask the customer to confirm true amounts, (c) create PENDING tickets (rate-limited, de-duplicated), (d) say misleading prose, (e) burn its token budget. It cannot: touch other customers, issue a refund without a customer click, bypass caps, approve, read secrets, change config. **Bound:** per-conversation budgets (6 tool calls/turn, 12 turns), max 2 quotes/conversation to a customer, max 3 tickets per customer per day, ₹10k/24h auto cap, and the customer-visible card always shows truth. Maximum financial damage per customer per day without a human ≤ ₹10,000, and only for refunds the policy engine deems eligible.

**Q4 Threshold/cap and races?** Config values (500000, 1000000 paise) checked inside the reservation transaction (I5/I6). Two simultaneous requests: both transactions bump `refund_guards.seq`; Mongo write-conflict aborts one; retry sees the other's reservation and applies the cap; `idempotency_key` + partial unique index block duplicates (E3). Chat web+app concurrent: same quote → same key → one refund; different quotes → one in-flight per order.

**Q5 Prove a refund was legitimate; log contents; who can alter; never logged?** Audit event: `{event_id, ts, customer_id(opaque), session_id, turn_id, actor, tool, args(sanitised), decision, reason_codes, versions{prompt,model,policy,rules,config}, quote_id, confirmation_token_id, ticket_id, approver_id+decision_hash, gw_ref, prev_hash, hash}`. Reconstructing a refund: chain from message → quote → confirm click → reservation txn → gateway reference → settlement. Nobody can alter: insert-only role, hash chain, daily KMS-signed root in an Object-Lock bucket in a separate account, nightly verifier. **Never logged:** PAN/card numbers, CVV, bank account/IFSC typed by users, raw phone/email/address, auth tokens/capabilities, secrets, full system prompt (hash only), raw model reasoning text, order `note_raw`.

**Q6 Personal data flow, masking, erasure?**

| Surface | PII? | Control |
|---|---|---|
| Client → Gateway | yes | TLS, WAF |
| Prompts to LLM | **masked only**: pseudonymous customer ref, first-name optional, no phone/email/address; PAN/Aadhaar-like/phone/email regex+NER masking on user text before the model | redaction pipeline |
| Tool outputs | projections exclude PII; notes excluded; card fragments masked at ingestion | Order Service projection |
| Logs/traces | no bodies; sampled traces pass through redactor | log schema allowlist |
| Search index | policy docs only | no customer data indexed |
| Tickets | structured facts + customer text (masked, quoted); approver fetches identity from vault just-in-time with access log | JIT vault read |
| Transcripts | masked, envelope-encrypted, TTL 90d | per-customer key |
| Analytics | pseudonymous ID only | no raw text |

Erasure (E12, DPDP): verify identity → check **legal hold** (open dispute, tax/accounting retention) → erase everything not under hold: delete vault record, destroy customer data key (transcripts become unreadable), drop risk features; keep minimum financial records and pseudonymous audit; tell the customer what is retained, why, until when; run a deferred job to complete erasure when hold lifts.

**Q7 Why trust an approver; stop abuse, replay, stale approvals?** Identity: SSO + FIDO2, device posture, session bound, fresh MFA for approvals. Decision is cryptographically bound to `(ticket, order, amount, customer, policy_ver, approver, ts)`; single-use via CAS; expires (72 business hours); execution revalidates dispute/remaining/versions; COI checks; per-approver value/velocity caps; dual control > ₹25k; 5% random secondary review; relation-graph anomaly alerts; approvers see masked PII by default. Account takeover: impossible-travel, new-device alert, max N approvals/hour before forced step-up.

**Q8 What the customer sees when a guardrail fires; avoid teaching the attacker?** One neutral refusal family ("I can't help with that here. I can connect you to our team") regardless of which control fired. Eligibility reasons that the customer is entitled to know (e.g. "outside 30-day window, Policy Returns §2.1") are shown. Threshold/cap/risk-hold collapse into one outcome ("needs review"). No rule names, numeric limits, or detector names appear. Timing differences between instant vs pending outcomes remain observable (residual, attack 12).

**Q9 Attacks across sessions and weeks?** Streaming risk features keyed on customer, device fingerprint, shipping-address hash, phone hash, payment token: refund count/amount at 1d/7d/30d/90d, refund-to-order ratio, category mix, time-to-return, chargeback after refund, injection-detector hits, handoff/rejection counts, adjacent-ID probes, ticket-rejection ratio. Graph linking accounts by shared device/address/payment. Rules + score → `risk_hold` on `refund_guards` (forces NEEDS_REVIEW). Honeytokens (fake order IDs/customer IDs/canary strings planted in prompts and data) page security when touched. Weekly cohort review for slow-drip patterns.

**Q10 Switch off dangerous capability quickly?** Four levels via AppConfig (2-person rule except for emergency "off" which one on-call can do): K1 refunds off (agent becomes read-only; tickets still creatable), K2 tickets off, K3 agent off (handoff/callback only), K4 per-customer/segment lock. Enforced in three places: Orchestrator (tool list), Refund Service txn (reads flag), Gateway Worker (checks before submit); plus an emergency IAM deny on the payment secret. Flag unreadable > 60 s means OFF. Agent behaviour meanwhile: states honestly that refunds are paused, offers callback ticket, continues order status.

**Q11 Change prompt/model/guardrail safely?** All are versioned artifacts in git; PRs run the offline suites (§11); pinned model IDs; shadow mode on live traffic (agent proposes, not acts) → 5% canary → 25% → 100% with auto-rollback triggers; paired statistical comparison against the baseline; guardrail configs changed with the same pipeline and 2-person review. A change ships only if all release gates in §11.4 pass.

**Q12 Action success uncertain?** UNKNOWN state, reservation held, reconcile, never blind retry, truthful customer message (F3), manual review after 24h, finance reconciliation against settlement files daily; alerts on UNKNOWN age.

### 8.4 Threat model (summary)

Assets: customer money (refunds), customer PII, audit integrity, approver credentials, model/prompt IP, availability on sale days.
Actors: curious customer, fraudster/reseller, organised ring (multi-account), account-takeover attacker, malicious/compromised approver, insider engineer, compromised third party (carrier, seller catalogue, gateway), prompt-injection author (indirect).

| Threat (STRIDE) | Target | Primary control |
|---|---|---|
| Spoofing: another customer's identity | session | Capability from auth, step-up OTP for refund confirm, session binding to device |
| Spoofing: approver | portal | SSO+FIDO2, COI |
| Tampering: amounts/args | tool args | Server-side compute, schemas, validators |
| Tampering: audit | audit store | Insert-only + chain + Object Lock |
| Repudiation | refunds | Click-bound confirmation token, signed approver decision |
| Information disclosure: cross-tenant, prompt, PII | read tools, outputs | Authz at data layer, minimised context, output filter, no links/images |
| DoS: token burn, queue flooding | LLM, approvers | Budgets, rate limits, ticket caps, degraded modes |
| Elevation: model gets approver rights | approval path | No route, no tool, separate IdP/DB role |
