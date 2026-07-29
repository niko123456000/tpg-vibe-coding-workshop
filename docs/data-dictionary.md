# Data Dictionary

All fields map to standard **Salesforce** object fields. `ExternalId` / `*ExternalId` columns are
helper keys for wiring up relationships on import — map them to an External ID field (or use them
to resolve lookups) in your import tool.

> **Import caveat — Account.Rating:** In some orgs `Rating` is configured as a formula field and is
> therefore not writable via the Bulk API. If your import drops `Rating`, that is expected and safe —
> every other column still loads. Remove the column if your tool errors on unwritable fields.

## accounts.csv → Account

| Column | Salesforce API Name | Type | Notes |
|--------|--------------------|------|-------|
| ExternalId | (map to External ID) | Text | ACCT-### unique key |
| Name | Name | Text(255) | Required |
| Type | Type | Picklist | Customer - Direct, Customer - Channel, Prospect |
| Industry | Industry | Picklist | Standard Industry values |
| Phone | Phone | Phone | AU format |
| Website | Website | URL | |
| BillingStreet/City/State/PostalCode/Country | Billing address | Text | AU states: NSW, VIC, QLD, WA, SA, TAS, NT, ACT |
| AnnualRevenue | AnnualRevenue | Currency | AUD |
| NumberOfEmployees | NumberOfEmployees | Number | |
| Rating | Rating | Picklist | Hot/Warm/Cold — see caveat above |
| AccountSource | AccountSource | Picklist | Standard source values |
| Description | Description | Long Text Area | |

## contacts.csv → Contact

| Column | Salesforce API Name | Type | Notes |
|--------|--------------------|------|-------|
| ExternalId | (map to External ID) | Text | CONT-### unique key |
| AccountExternalId | AccountId (via lookup) | Ref | → Account.ExternalId |
| FirstName / LastName | FirstName / LastName | Text | LastName required |
| Title | Title | Text | |
| Email | Email | Email | |
| Phone / MobilePhone | Phone / MobilePhone | Phone | |
| MailingCity / MailingState | Mailing address | Text | |
| LeadSource | LeadSource | Picklist | |

## products.csv → Product2

| Column | Salesforce API Name | Type | Notes |
|--------|--------------------|------|-------|
| ExternalId | (map to External ID) | Text | PROD-### unique key |
| Name | Name | Text | Required |
| ProductCode | ProductCode | Text | |
| Family | Family | Picklist | Fixed Internet, Mobile, Voice, Networking, Security |
| Description | Description | Long Text Area | |
| IsActive | IsActive | Checkbox | |
| UnitPrice | (Pricebook entry) | Currency | Monthly recurring, AUD — set on PricebookEntry |

## opportunities.csv → Opportunity

| Column | Salesforce API Name | Type | Notes |
|--------|--------------------|------|-------|
| ExternalId | (map to External ID) | Text | OPP-### unique key |
| AccountExternalId | AccountId (via lookup) | Ref | → Account.ExternalId |
| Name | Name | Text | Required |
| StageName | StageName | Picklist | Required — standard sales stages |
| Amount | Amount | Currency | AUD |
| CloseDate | CloseDate | Date | Required — YYYY-MM-DD |
| Probability | Probability | Percent | |
| Type | Type | Picklist | |
| LeadSource | LeadSource | Picklist | |
| NextStep | NextStep | Text | |
| Description | Description | Long Text Area | |

## cases.csv → Case

| Column | Salesforce API Name | Type | Notes |
|--------|--------------------|------|-------|
| ExternalId | (map to External ID) | Text | CASE-### unique key |
| AccountExternalId | AccountId (via lookup) | Ref | → Account.ExternalId |
| ContactExternalId | ContactId (via lookup) | Ref | → Contact.ExternalId |
| Subject | Subject | Text | |
| Description | Description | Long Text Area | |
| Status | Status | Picklist | New, In Progress, Escalated, Closed |
| Priority | Priority | Picklist | Low, Medium, High |
| Origin | Origin | Picklist | Phone, Web, Email |
| Type | Type | Picklist | Problem, Question, Feature Request |
| Reason | Reason | Picklist | Standard case reasons |

## assets.csv → Asset

| Column | Salesforce API Name | Type | Notes |
|--------|--------------------|------|-------|
| ExternalId | (map to External ID) | Text | ASST-### unique key |
| AccountExternalId | AccountId (via lookup) | Ref | → Account.ExternalId |
| ContactExternalId | ContactId (via lookup) | Ref | → Contact.ExternalId |
| ProductExternalId | Product2Id (via lookup) | Ref | → Product2.ExternalId |
| Name | Name | Text | Required |
| SerialNumber | SerialNumber | Text | |
| Status | Status | Picklist | Installed, Registered, Obsolete |
| Quantity | Quantity | Number | |
| Price | Price | Currency | AUD |
| PurchaseDate / InstallDate | PurchaseDate / InstallDate | Date | YYYY-MM-DD |
| Description | Description | Long Text Area | |
