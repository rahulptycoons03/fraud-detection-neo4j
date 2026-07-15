# FDE Simulation: Fraud Entity Resolution Across Legacy Systems

A self-contained simulation of a Forward Deployed Engineer engagement, built
entirely on open-source tooling. It's structured the way a real 48-hour FDE
take-home or Day 1–3 client engagement is structured: messy handoff data,
no shared schema, a working system by the end.

## 1. Problem Statement (as given by "the customer")

> "We think the same people are filing multiple fraudulent claims, but our
> claims system, our policy admin system, and our adjusters' notes don't talk
> to each other. Give us one place to see if a person, phone number, device,
> or address is showing up more than it should."

This is the standard shape of an FDE engagement: the ask is vague, the data
is fragmented across systems nobody designed to work together, and "success"
means a working tool, not a slide deck.

## 2. Scoping (first few hours on-site)

| Source | Format | Problem |
|---|---|---|
| `claims_export.csv` | Legacy claims system CSV | Own phone format, own name fields |
| `policyholders_legacy.csv` | Policy admin system CSV | Different phone format, freeform address |
| `adjuster_notes.txt` | Free text | No structure at all — has to be parsed |

Decision made in scoping: **normalize on phone number** as the strongest
identity signal available across all three systems, with name-similarity as
a confidence check — not a silver bullet, but the fastest path to a working
v1. (A production engagement would add DOB, ABN, or a customer's internal
ID as second-pass signals; flagged as a follow-up, not a blocker.)

## 3. Architecture

```
claims_export.csv ─┐
policyholders_legacy.csv ─┼──▶ ingest/resolve.py ──▶ Neo4j (entity graph) ──▶ FastAPI ──▶ Streamlit
adjuster_notes.txt ─┘         (normalize + resolve)                      (customer-facing API)  (investigator UI)
```

- **`data/generate_customer_data.py`** — generates the synthetic "customer
  handoff" data (stand-in for what a real customer would export on Day 1),
  with deliberate near-duplicate identities injected so entity resolution
  has something real to solve.
- **`ingest/resolve.py`** — the integration-wall logic: phone/address/name
  normalization, regex parsing of free text, and phone-keyed entity
  resolution with a confidence score.
- **Neo4j Community Edition** — the entity graph (Person, Claim, Device,
  Address), reusing the same pattern as a Quantexa-style ISM: overlinking
  (shared device/address) and underlinking (same person, different spelling)
  are both first-class query patterns, not afterthoughts.
- **FastAPI** — customer-facing API layer. Designed to sit behind whatever
  auth/gateway the customer already runs (this is deliberately *not* tied to
  any one cloud's identity stack).
- **Streamlit** — investigator dashboard, talks to the API (not directly to
  Neo4j) so it exercises the same integration path an external tool would.
- **Docker Compose** — one-command deploy. In a real engagement this is the
  difference between "works on my laptop" and "customer's security team will
  actually let this run."

## 4. Runbook

```bash
# 1. Generate the messy customer data
cd data && python3 generate_customer_data.py && cd ..

# 2. Bring up the full stack
docker compose up --build

# 3. Run entity resolution + load into Neo4j (in a new terminal)
cd ingest
pip install -r requirements.txt --break-system-packages
python3 resolve.py --load-neo4j

# 4. Open the dashboard
#    http://localhost:8501   (investigator view)
#    http://localhost:8000/docs  (API — try /fraud-signals/shared-device)
#    http://localhost:7474   (Neo4j Browser, user: neo4j / fde-project-pw)
```

Dry run without Docker (just to see the resolution logic work):
```bash
cd ingest && python3 resolve.py --dry-run
```

## 5. What this demonstrates (mapped to FDE interview criteria)

- **Scoping ambiguity into a concrete plan** — see Section 2.
- **Shipping a full-stack system fast** — ingestion → graph → API → UI, all runnable in one command.
- **Working against legacy/inconsistent data** — three formats, zero shared schema, deliberately messy.
- **Customer-facing deliverable, not just a backend** — the dashboard is the thing a non-technical investigator would actually use.
- **Reusable pattern** — the resolution logic generalizes past fraud: any engagement with fragmented customer/identity data across legacy systems.

## 6. Known limitations / next steps (would raise with the customer)

- Phone-only resolution will miss cases where phone numbers genuinely differ (shared households, number changes). Next pass: name + address fuzzy scoring as a secondary signal.
- No confidence threshold tuning yet — current version flags all phone matches as resolved; a production version would expose a confidence slider before auto-merging identities.
- No authentication on the API — intentionally left out since it should slot into the customer's existing SSO, not invent a new one.
