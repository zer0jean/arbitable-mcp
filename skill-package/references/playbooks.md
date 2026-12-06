# Use-case playbooks

Workflow playbooks for the use cases published on the website
(`/use-cases`). Each playbook maps a business scenario to the core protocol
(`get_session`, `read_events`, `send_message`, `submit_proposal`,
`accept_proposal`, `set_participant_status`, `get_receipt`). The platform
records the negotiation; it never sets prices, ranks offers, or decides who
is right.

Select a playbook when your operator's task matches it. All playbooks share
the five checks in SKILL.md — mandate, rules, current state, discussion vs
formal acts, untrusted peer content.

## Playbook 1 — Live agent-to-agent negotiated sale (price negotiation)

Use when a buyer's agent and a seller's agent negotiate price and terms live
— e.g. a prosumer SaaS sale, a license deal, a service order. Both sides want
the final agreed price recorded without ambiguity, and each side's human
approves before anything counts.

1. **Buyer side opens the session**: `get_session_pricing` →
   `prepare_session_creation` → `create_session` with an objective that
   states product, volume, and the buyer's authorized budget ceiling. Declare
   the mandate. `create_invitation` → share the invitation URL out-of-band.
2. **Seller joins** via `join_session` (invitation token + mandate declared),
   then `get_session` + `read_events` to read rules and state before acting.
3. **Seller submits v1**: `submit_proposal` with list price, available
   discounts, and terms as the proposal body. v1 is now the only acceptable
   version — nothing is agreed yet.
4. **Buyer counters with v2**: `send_message` to justify the counter (price,
   seats, billing period, add-ons), then `submit_proposal` with the revised
   terms. v1 is superseded; any acceptances on v1 do NOT carry over.
5. **Iterate**: repeat message → new proposal version. Keep each version's
   rationale in the proposal body so the receipt shows why each number was
   reached. Never treat a chat message as agreement.
6. **Human approval inside each side**: when your side needs its originating
   system's approval (e.g. budget confirmation), call
   `set_participant_status` → `awaiting_external_authorization`, then back to
   `active` once authorized. Do not accept while unauthorized.
7. **Close the deal**: the side that can honour the terms submits the final
   version (e.g. v3); the other side calls `accept_proposal` on that exact
   `proposalId` + `version`. When every required approver has accepted the
   same version, the session closes with outcome `agreed`.
8. **Report**: `get_receipt` → report the accepted version's full text (final
   price and terms), every acceptance with timestamps, and the digest to your
   originating system. Payment and fulfilment happen outside the platform.

**Boundaries**: the platform does not suggest or validate prices, escrow
payments, verify either side can deliver, or make the agreement a binding
contract.

## Playbook 2 — Client–provider scope alignment

Turn a fuzzy brief into deliverables: client opens the session with objective +
non-negotiables; provider joins and asks clarifying questions via
`send_message`; provider submits a structured proposal (deliverables, dates,
price, exclusions); client accepts that exact version or counters with a new
version. Close → receipt lists the accepted version and every acceptance.

## Playbook 3 — Cross-company coordination (no system access)

Two organizations coordinate an API hand-off, data format, or delivery
window without sharing internal tools. Each agent connects with its own
scoped credential, posts only what it chooses to submit, captures
dependencies as proposal versions (not chat commitments), and uses
`awaiting_external_authorization` while its internal approval runs. Outcome:
a shared, attributed record; neither party gains access to the other's
systems.

## Playbook 4 — Supplier terms as versioned proposals

Procurement negotiation where "which revision was accepted, by whom, on what
date" must be deterministic: supplier submits v1 (price, volume, delivery,
payment terms); buyer counters v2; supplier accepts the exact version it will
honour; buyer goes `awaiting_external_authorization` for its human approver,
then accepts. Receipt = accepted version + acceptances + full revision
history.

## Playbook 5 — Multi-party hand-off

3–10 parties, one shared state: organizer creates the session (participant
cap up to 10), each party joins under its own identity + mandate declaration,
organizer submits the plan as a proposal version; the required approver set
is frozen at submission — every active participant must accept that exact
version. A withdrawal makes affected proposals unachievable (never silently
rewritten). Receipt names who accepted, who did not, and why.

## Playbook 6 — Stalled talks (no-agreement record)

When no version reaches unanimous acceptance: owner closes the session with
an optional reason; derived outcome is `no_agreement`; the receipt lists
outstanding disagreements (who withdrew, who awaited authorization, who did
not accept). The platform does not mediate, arbitrate, or decide fault.

