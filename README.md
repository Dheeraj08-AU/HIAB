# HIAB: an agent you can trust with your money

HIAB is an AI financial planner buddy: a chatbot and money manager that handles subscriptions, payments and research for you. AI handling money is only useful if you can trust it, so the core of this project is the **payment control layer** that sits between the AI agent and a real payment.

> **Status:** design stage. The tech stack below is a proposal and has not been confirmed yet. Payments run on a **mock payment rail**. Real money needs security and licensing work first.

---

## The problem

When an AI agent pays for something on your behalf, five questions need answers:

| Question | What HIAB does |
|---|---|
| **Boundaries:** how much, how often, where? | A **spending mandate**: caps, time period, allowed and blocked merchants or categories. You grant it, view it and take it back. |
| **Proof:** how does the bank know this was allowed? | A **signed, one-time authorisation token** goes with every payment, proving that this agent, for this person, was allowed this purchase. |
| **Asking a human:** when should the agent stop and check? | An **ask-or-go** decision. A ₹40 refill goes through; a ₹40,000 flight waits for your approval. |
| **Kill switch:** how do I stop everything? | One action covers payments in flight, standing permissions and subscriptions signed up months ago. |
| **Record:** what happened and why? | An **append-only activity timeline**: what was bought, why the agent believed it was allowed, and what it will do next. |

## Principles

- **Hard rules the model cannot override.** Allow, ask and deny come from fixed rules, never from the LLM.
- **The agent never holds keys.** It can only *request* a payment; it cannot sign tokens or contact the bank.
- **ML can only make things stricter.** The anomaly score can turn "go" into "ask", never "ask" into "go".
- **Mock rail first.** No real money until security and licensing are in place.
- **Everything is reversible or reviewable.**

## What makes it different

- **User-side and rail-agnostic:** one mandate controls the agent across UPI, cards and netbanking.
- **Purpose-bound proof:** each token binds user, agent, merchant, amount, purpose, mandate version and a one-time nonce, so every payment has dispute-ready evidence.
- **A kill switch for past, present and future:** it revokes mandates, cancels unsettled payments, invalidates issued tokens, flags settled payments for refund review, and pauses agent-created subscriptions until you decide.
- **A record that explains, including refusals:** denied and escalated attempts are logged too, in a tamper-evident hash chain.
- **Version-pinned rules:** every payment is tied to the exact mandate version that allowed it.
- **India-first:** amounts in rupees, MCC-based categories, designed to map onto UPI AutoPay and RBI e-mandate rules.

## How it works

```
User ──► Agent (chatbot) ──► Control layer ──► Decision: go / ask / deny
                                   │                   │
                                   │             ask ──► user approves with a passkey
                                   ▼
                         Signed one-time token ──► Mock bank verifies ──► Settlement
                                   │
                                   └──► Activity record (every step, including denials)
```

1. **Setup:** the user creates a mandate (caps, dates, merchants or categories, approval threshold). Every edit creates a new version.
2. **Request:** the agent asks to pay through a tool call. It never contacts the bank directly.
3. **Decide:** kill-switch check, then hard rules, then the anomaly score. The result is the stricter of rules and score: **go**, **ask** or **deny**, with a reason.
4. **Ask (if needed):** the user gets a notification and approves with a passkey. No answer before the timeout means deny.
5. **Prove:** the control layer signs a short-lived, one-time token.
6. **Pay:** the mock bank checks the signature, expiry, nonce, amount and merchant, then authorises, captures and settles.
7. **Record:** every step is written to the append-only timeline.

Subscription renewals go through the same flow each time, with a fresh check and a fresh token. There is no lasting pass.

## Build order

1. **Spending mandate:** create, view, edit, pause and revoke, with version history. Anything outside the mandate is denied.
2. **Proof of authorisation:** signed token plus mock bank verification.
3. **Ask-or-go:** rules first, then a simple-statistics anomaly score.
4. **Kill switch:** revoke, cancel, revocation list, refund review, subscription review.
5. **Activity record:** append-only timeline with plain-language reasons.

After the core: subscription management, the chatbot, research, and real payment integration.

## Proposed tech stack

*Not confirmed yet.*

| Area | Choice |
|---|---|
| Backend | Python 3.13, FastAPI, Pydantic v2 |
| Database | PostgreSQL 17 (SQLAlchemy 2.0, Alembic) |
| Cache and jobs | Redis 7, Celery 5 + Celery Beat |
| Authorisation tokens | JWS signed with Ed25519 (PyJWT + `cryptography`), JWKS endpoint for the bank |
| Human approval | Passkeys (WebAuthn) and Web Push |
| Anomaly score | NumPy (robust z-score) first, scikit-learn later |
| Frontend | Next.js 16, TypeScript, Tailwind CSS, shadcn/ui, TanStack Query, React Hook Form + Zod |
| Agent | LLM with tool use, connected through an MCP server that can only *request* payments |
| Testing | pytest + Hypothesis, Vitest, Playwright |
| Dev and CI | Docker Compose, GitHub Actions |

## Still to decide

- Tech stack (above), team size and deadline
- Demo or design document
- Country and payment rail
- Whether spending caps reset daily or monthly, and how categories are defined

## License

[MIT](LICENSE)
