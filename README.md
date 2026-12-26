# Awesome-Global-Spend-Management

# Top Global Spend Management Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Corporate Card & Virtual Card Controls, Multi-Currency Expense & Receipt OCR, Accounts Payable (AP) Automation, Procure-to-Pay (P2P) Approvals & Real-Time ERP Sync*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Global Spend Management**. These platforms unify employee expenses, multi-currency corporate/virtual cards, vendor invoice processing (Accounts Payable), purchase order approvals, travel bookings, and automated general-ledger coding—enforcing real-time department budget policies, AI receipt OCR matching, multi-entity FX consolidation, and instant ERP synchronization.

**Examples** include Rippling Global Spend, Ramp, Brex, Airbase (Paylocity), Mesh Payments, Payhawk, Pleo, Spendesk, Yokoy (Perk), and Navan (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosted expense, receipt OCR & AP automation (`Receipt Wrangler`, `Paperless-ngx`, `Centy / Akaunting`, `Frappe Expenses & ERPNext`, `Odoo Community Expenses & Accounting`, `Crater / Invoice Ninja`), multi-currency virtual-card & spend-control ledgers (`Blnk`, `Formance Ledger`, `Apache Fineract`, `Midaz`, `GoRules ZEN`), e-invoicing & tax compliance (`Invopop GOBL`, `Frappe India Compliance`), and spend analytics (`Apache Superset`, `Metabase`) — ideal for FinTech engineers, CFOs, procurement/AP leads, and open-source builders.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Rippling Global Spend](https://rippling.com)**  
  HRIS-connected global spend management suite uniting multi-currency corporate cards, employee expenses, bill pay/AP, and automated approval policies driven by live org-chart and department data.

- **[Ramp](https://ramp.com)**  
  Finance automation platform combining smart corporate cards with real-time merchant/category spend limits, AI receipt matching, automated bill pay, procurement workflows, and ERP sync.

- **[Brex](https://brex.com)**  
  Global corporate card and spend management platform offering multi-currency local cards in 50+ currencies, travel booking, automated expense policies, and multi-entity NetSuite/ERP consolidation.

- **[Airbase (by Paylocity)](https://airbase.com)**  
  Guided procurement, Accounts Payable (AP) automation, corporate cards, and employee expense management suite with granular multi-tier approval workflows and real-time GL sync.

- **[Mesh Payments](https://meshpayments.com)**  
  Global spend and travel management platform providing virtual cards, SaaS subscription spend tracking, multi-currency local entity payouts, and automated receipt compliance.

- **[Payhawk](https://payhawk.com)**  
  European and global spend management solution uniting corporate Visa cards, AI-powered invoice/receipt OCR, multi-entity VAT recovery, and native ERP integrations.

- **[Pleo](https://pleo.io)**  
  Smart company card and automated expense management platform empowering distributed teams with real-time spending limits, instant mobile receipt capture, and accounting sync.

- **[Spendesk](https://spendesk.com)**  
  All-in-one spend management and procurement platform combining virtual/physical cards, supplier invoice automation, budget tracking, and pre-spend approval workflows.

- **[Yokoy (Perk)](https://yokoy.io)**  
  AI-driven global spend management platform automating employee expenses, supplier invoice processing, and smart corporate cards with multi-country tax and per-diem compliance.

- **[Navan (formerly TripActions)](https://navan.com)**  
  Unified corporate travel and expense management platform pairing global travel inventory with instant corporate card reconciliation, dynamic per-diem policies, and automated VAT capture.

## Open-Source GitHub Projects

- **[ERPNext (`frappe/erpnext`) & Frappe HR (`frappe/hrms`)](https://github.com)**  
  GPL-3.0 100% open-source multi-company, multi-currency ERP and HR suite featuring Purchase Requisitions, Purchase Orders, Supplier Invoices (AP), Employee Expense Claims, department budget limits, and double-entry accounting.

- **[Odoo Community Accounting, Expenses & Purchase (`odoo/odoo`)](https://github.com)**  
  LGPL-3.0 modular open-source ERP suite uniting mobile receipt expense submissions, manager approval workflows, three-way PO-to-bill matching, multi-currency FX rates, and analytic budget controls.

- **[Receipt Wrangler (`Receipt-Wrangler/receipt-wrangler`)](https://github.com)**  
  AGPL-3.0 self-hosted Go/React receipt management and AI OCR line-item extraction application supporting multi-user expense splitting, category tagging, and automated accounting exports.

- **[Blnk (`blnkfinance/blnk`)](https://github.com)**  
  Apache-2.0 open-source developer-first financial ledger in Go engineered for multi-currency department budgets, virtual card authorization holds, escrow settlements, and automated reconciliation.

- **[Formance Ledger (`formancehq/ledger`)](https://github.com)**  
  Apache-2.0 programmable double-entry financial ledger featuring the Numscript DSL to enforce multi-entity spend caps, virtual-card clearing flows, and real-time cost-center allocations.

- **[Akaunting (`akaunting/akaunting`)](https://github.com)**  
  AGPL-3.0 self-hosted PHP/Laravel accounting platform featuring vendor bill tracking, employee expense management, multi-currency ledgers, approval workflows, and rich financial reports.

- **[GoRules ZEN Engine (`gorules/zen`)](https://github.com)**  
  MIT-licensed high-performance Rust/Node/Python decision-table engine used to evaluate real-time virtual-card Merchant Category Code (MCC) rules, per-diem caps, and multi-tier approval thresholds.

- **[Paperless-ngx (`paperless-ngx/paperless-ngx`)](https://github.com)**  
  GPL-3.0 open-source Document Management System with Tesseract OCR used by AP and finance teams to capture, auto-tag, and archive supplier invoices, receipts, and tax audit records.

- **[Invopop GOBL (`invopop/gobl`)](https://github.com)**  
  Apache-2.0 open-source Go business language and JSON/XML engine validating global VAT/GST tax calculations and parsing/generating compliant e-invoices (Peppol, ZATCA, Facturae, CFDI).

- **[Apache Fineract (`apache/fineract`) & Midaz (`LerianStudio/midaz`)](https://github.com)**  
  Apache-2.0 open-source core banking and multi-asset ledger engines powering custom corporate wallet issuance, card-program settlement accounts, and real-time balance enforcement.

- **[Hyperswitch (`juspay/hyperswitch`)](https://github.com)**  
  Apache-2.0 open-source Rust payment switch and orchestration platform connecting AP payout portals to global bank/ACH/SEPA/UPI rails and multi-currency reconciliation workflows.

- **[PaddleOCR (`PaddlePaddle/PaddleOCR`)](https://github.com)**  
  Apache-2.0 multilingual OCR and document layout parsing toolkit used in self-hosted AP and expense engines to extract vendor names, tax IDs, line items, and totals from global receipts.

- **[Dolibarr ERP/CRM (`Dolibarr/dolibarr`)](https://github.com)**  
  GPL-3.0 modular PHP open-source ERP offering employee expense reports, multi-currency supplier purchase orders, vendor invoice approvals, bank reconciliation, and double-entry accounting.

- **[Aureus ERP (`aureuserp/aureuserp`)](https://github.com)**  
  MIT-licensed modern open-source ERP built on Laravel and FilamentPHP covering multi-entity procurement, vendor bills, approvals, and financial accounting.

- **[Bigcapital (`bigcapitalhq/bigcapital`)](https://github.com)**  
  AGPL-3.0 open-source multi-currency accounting and expense management application built with TypeScript, Node.js, and React featuring bill tracking, bank feeds, and real-time P&L reporting.

- **[n8n (`n8n-io/n8n`)](https://github.com)**  
  Fair-code self-hostable workflow automation engine orchestrating Slack/Teams spend-approval notifications, SaaS subscription renewal alerts, and automated receipt-to-ERP pipelines.

- **[Apache Superset (`apache/superset`) & Metabase (`metabase/metabase`)](https://github.com)**  
  Apache-2.0 / AGPL-3.0 self-service BI platforms used to build real-time global spend analytics dashboards tracking burn by department, vendor concentration, budget vs. actuals, and duplicate SaaS licenses.

### Additional Strong Open-Source Options

- **[Firefly III (`firefly-iii/firefly-iii`)](https://github.com)** for an AGPL-3.0 self-hosted double-entry expense and budget tracker adaptable for small-team multi-currency spend monitoring and rule-based categorization.
- **[Frappe India Compliance (`resilient-tech/india-compliance`)](https://github.com)** for automating Indian GST Input Tax Credit (ITC) reconciliation, GSTIN validation, and e-invoicing inside ERPNext AP workflows.
- **[ISO 20022 `pain.001` & Moov ACH (`moov-io/ach`, `moov-io/iso20022`)](https://github.com)** for generating compliant SEPA XML, international wire, and NACHA ACH batch payout files to settle supplier invoices and employee reimbursements.
