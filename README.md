# AGROSUR POS System

> Full-stack local Point-of-Sale system deployed in active production 
> for an agricultural SME in Colombia.

![Python](https://img.shields.io/badge/Python-3.11-blue)
![Flask](https://img.shields.io/badge/Flask-2.x-lightgrey)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-blue)
![Status](https://img.shields.io/badge/Status-Production-green)

---

## Overview

AGROSUR is a web-based POS and inventory management system built 
for AGRO SUR OCCIDENTE, replacing 100% of manual paper invoicing 
and spreadsheet-based inventory control.

Designed, built, and deployed in under 60 days. Currently running 
in active daily commercial operation.

---

## Key Features

- **Point of Sale** — Fast transaction processing with real-time 
  inventory updates
- **Inventory Management** — Centralized database for 500+ 
  agricultural product SKUs
- **Thermal Printing** — ESC/POS receipt generation for 80mm 
  thermal printers (no commercial libraries)
- **ETL Automation** — Data pipelines synced with Google Sheets API 
  for management reporting
- **Production Server** — Waitress WSGI configured for high 
  availability on Windows

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Python 3.11 · Flask |
| Database | PostgreSQL · SQLAlchemy |
| Server | Waitress WSGI |
| Printing | ESC/POS protocol |
| Data | Pandas · NumPy · Google Sheets API |
| Frontend | HTML · CSS · Jinja2 |

---

## Architecture

```
┌─────────────────────────────────────────┐
│           Browser / POS Terminal        │
└─────────────────┬───────────────────────┘
                  │ HTTP
┌─────────────────▼───────────────────────┐
│         Flask Application               │
│  ┌─────────────┐  ┌──────────────────┐  │
│  │   Routes    │  │   Business Logic │  │
│  └─────────────┘  └──────────────────┘  │
└─────────────────┬───────────────────────┘
                  │
┌─────────────────▼───────────────────────┐
│         PostgreSQL Database             │
│  Products · Inventory · Transactions    │
└─────────────────────────────────────────┘
                  │
┌─────────────────▼───────────────────────┐
│      ESC/POS Thermal Printer            │
│      Google Sheets API (ETL)            │
└─────────────────────────────────────────┘
```

---

## Business Impact

- ✅ Eliminated 100% of manual paper invoicing
- ✅ Reduced operational data processing time by 30%
- ✅ Eliminated 100% of duplicate inventory record errors
- ✅ Zero ticket-generation failures since deployment
- ✅ 500+ SKUs centralized with full traceability

---

## Key Technical Challenges Solved

**ESC/POS Integration without commercial libraries**
Direct serial communication with 80mm thermal printer implemented 
from scratch, achieving reliable receipt generation in a Windows 
production environment.

**Waitress WSGI Production Configuration**
Configured concurrency handling and automatic restart for 
uninterrupted daily commercial operation.

**ETL Pipeline with Google Sheets API**
Bidirectional data sync between local PostgreSQL and Google Sheets 
for real-time management reporting, replacing manual consolidation 
that previously took hours per week.

---

## Status

> 🟢 **Active Production** — System is currently in daily use by 
> the client. Source code available upon request due to active 
> commercial relationship.

---

## Contact

**Joan Sebastian Gonzalez Chaves**  
[LinkedIn](https://linkedin.com/in/sebastian-gonzalez-818580274) · 
[GitHub](https://github.com/Jgonsal1)  
sebaschaves1345@gmail.com
