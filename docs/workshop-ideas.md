# Workshop Build Ideas

Concepts attendees can vibe-code against the sample data. Each lists the objects it draws on and a
starter prompt to paste into Agentforce Vibes. Difficulty is a rough guide for pacing the session.

---

## 1. Email templates & automation

**a) "Case escalation" notification email** — *Easy*
Objects: Case, Contact, Account
Build an email that fires when a Case is set to `Escalated`, addressed to the account's contact, with
the subject, priority, and description merged in.
> *Prompt:* "Create a Salesforce email template for support case escalations that merges the contact
> name, case subject, priority and description, plus a link to the case."

**b) "Opportunity closed-won" welcome email** — *Easy*
Objects: Opportunity, Contact
Congratulate the customer on a new service and outline next steps (provisioning, install date).

**c) "Renewal / upsell nudge" email** — *Medium*
Objects: Asset, Account, Product2
Target accounts whose assets are approaching a review date and suggest an upgrade (e.g. Fibre 100 → 400).

---

## 2. Lightning Web Components (LWC)

**a) Account 360 "service summary" card** — *Medium*
Objects: Account, Asset, Case
A card on the Account record page showing installed assets, open case count, and a health indicator.
> *Prompt:* "Build an LWC that shows on an Account record page: a list of the account's installed
> Assets with product and install date, and a badge with the number of open Cases."

**b) Case priority triage list** — *Medium*
Objects: Case, Account
A component listing open cases sorted by priority with colour-coded pills and a one-click "Escalate".

**c) Product catalog picker** — *Easy/Medium*
Objects: Product2
A searchable, filterable tile grid of TPG products by Family with monthly price — reusable in quoting flows.

**d) Opportunity pipeline kanban** — *Harder*
Objects: Opportunity
A drag-to-stage kanban board grouped by `StageName` showing amount and close date per card.

---

## 3. Reports & dashboards

**a) Sales pipeline dashboard** — *Easy*
Objects: Opportunity
- Pipeline by stage (funnel)
- Total pipeline $ vs closed-won $ (gauge)
- Opportunities by lead source (donut)
> *Prompt:* "Create a report and dashboard showing open Opportunity pipeline grouped by stage, total
> amount by lead source, and closed-won revenue this quarter."

**b) Support operations dashboard** — *Medium*
Objects: Case
- Open cases by priority and status (matrix)
- Cases by origin channel
- Escalated cases by account

**c) Customer footprint dashboard** — *Medium*
Objects: Account, Asset
- Accounts and revenue by state (map/bar)
- Installed assets by product family
- Top accounts by installed asset value

---

## 4. Stretch: Agentforce / automation

**a) Support agent** — *Harder*
Objects: Case, Asset, Account
An Agentforce agent that, given an account, summarises open cases and installed services and suggests
next actions.

**b) Auto-create renewal opportunities** — *Medium*
Objects: Asset → Opportunity
A Flow that generates a renewal Opportunity for assets past a threshold age.

---

## Suggested session arc

1. **Import** a dataset (start with Accounts — already proven to work).
2. **Report/dashboard** first — fastest visible win, no code.
3. **LWC** — the "wow" moment of generating a working component.
4. **Email/automation** — tie it together with a business process.
5. **Stretch** to Agentforce for groups moving fast.
