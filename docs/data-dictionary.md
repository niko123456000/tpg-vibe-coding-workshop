# Data Dictionary

All fields map to standard **Salesforce Account** object fields.

## accounts.csv

| Column | Salesforce API Name | Type | Notes |
|--------|--------------------|------|-------|
| Name | Name | Text(255) | Account name (required) |
| Type | Type | Picklist | e.g. Customer - Direct, Customer - Channel, Prospect |
| Industry | Industry | Picklist | Standard Industry values |
| Phone | Phone | Phone | AU format |
| Website | Website | URL | |
| BillingStreet | BillingStreet | Text | |
| BillingCity | BillingCity | Text | |
| BillingState | BillingState | Text | AU state/territory code (NSW, VIC, QLD, WA, SA, TAS, NT, ACT) |
| BillingPostalCode | BillingPostalCode | Text | |
| BillingCountry | BillingCountry | Text | Australia |
| AnnualRevenue | AnnualRevenue | Currency | AUD |
| NumberOfEmployees | NumberOfEmployees | Number | |
| Rating | Rating | Picklist | Hot / Warm / Cold |
| AccountSource | AccountSource | Picklist | Standard lead/account source values |
| Description | Description | Long Text Area | Free text context |
