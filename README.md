# TPG Vibe Coding Workshop — Sample Datasets

Sample **Salesforce Core** (standard object) datasets for an *Introduction to Vibe Coding* workshop,
themed around **TPG**, an Australian telecommunications business.

These CSVs are designed to be accessed via **Agentforce Vibes** so workshop attendees can upload
them and build various concepts — data models, apps, reports, dashboards, LWC components and agents —
from realistic, relationally-linked sample data.

> **Note:** This is standard **Salesforce Core CRM** data — *not* Data Cloud / CDP. All data is
> fictional and generated for training purposes only.

## Datasets

| File | Salesforce Object | Rows | Description |
|------|-------------------|------|-------------|
| [`datasets/accounts.csv`](datasets/accounts.csv) | Account | 15 | Australian telco business customer accounts |
| [`datasets/contacts.csv`](datasets/contacts.csv) | Contact | 20 | Key contacts, linked to accounts |
| [`datasets/products.csv`](datasets/products.csv) | Product2 | 15 | TPG product catalog (fibre, NBN, mobile, voice, networking, security) |
| [`datasets/opportunities.csv`](datasets/opportunities.csv) | Opportunity | 12 | Sales deals across pipeline stages, linked to accounts |
| [`datasets/cases.csv`](datasets/cases.csv) | Case | 18 | Support tickets, linked to accounts and contacts |
| [`datasets/assets.csv`](datasets/assets.csv) | Asset | 18 | Installed products per account, linked to contacts and products |

## Relationships

Records are linked with human-readable **external ID** columns so attendees can practice building
lookups and relationships:

```
Account (ExternalId = ACCT-###)
├── Contact        (AccountExternalId)
├── Opportunity    (AccountExternalId)
├── Case           (AccountExternalId, ContactExternalId)
└── Asset          (AccountExternalId, ContactExternalId, ProductExternalId → Product2)

Product2 (ExternalId = PROD-###)
└── Asset          (ProductExternalId)
```

## How to use with Agentforce Vibes

1. Copy the raw URL of a dataset file, e.g.
   `https://raw.githubusercontent.com/niko123456000/tpg-vibe-coding-workshop/main/datasets/accounts.csv`
2. Reference it from the Agentforce Vibes interface to import / build against.
3. Load order for clean relationships: **Accounts → Products → Contacts → Opportunities → Assets → Cases.**

## Docs

- [`docs/data-dictionary.md`](docs/data-dictionary.md) — field-level definitions for every dataset.
- [`docs/workshop-ideas.md`](docs/workshop-ideas.md) — sample assets attendees can build (email, LWC, dashboard, and more).
