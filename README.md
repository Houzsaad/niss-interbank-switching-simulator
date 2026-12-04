# NISS — Nigerian Interbank Switching Simulator

[![Backend CI](https://github.com/Houzsaad/niss-interbank-switching-simulator/actions/workflows/ci.yml/badge.svg)](https://github.com/Houzsaad/niss-interbank-switching-simulator/actions/workflows/ci.yml)

**How does money move from one bank to another?**

Imagine transferring ₦5,000 from an OPay account to a Moniepoint account.

You enter the recipient's account number, confirm their name, authorize the transfer, and a few seconds later the recipient receives the money.

But what happens behind the scenes?

- How does the sending bank identify the recipient's bank?
- How is the transaction routed to another financial institution?
- How does the receiving bank process the credit request?
- How are debits and credits recorded?
- What happens when a transaction times out after the sender has already been debited?
- How do financial institutions reconcile transactions and calculate their settlement obligations?

These questions inspired **NISS (Nigerian Interbank Switching Simulator)**.

NISS is an educational, backend-focused project designed to simulate the engineering concepts behind interbank payment switching and transaction processing.

The project explores how independent financial institutions can communicate, route transactions, maintain accurate financial records, and recover from transaction failures.

---

## Project Objectives

The primary objectives of NISS are to:

- Understand the architecture behind interbank payment switching.
- Simulate communication between independent financial institutions.
- Implement account name enquiry and bank identification.
- Explore transaction routing and processing.
- Understand idempotency and concurrency control in financial systems.
- Implement double-entry bookkeeping.
- Explore transaction failure handling and recovery.
- Simulate settlement calculations and reconciliation.
- Practise backend engineering principles used in financial infrastructure.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python 3.11 | Primary programming language |
| Django | Backend framework |
| Django REST Framework | API development |
| PostgreSQL | Relational database |
| Git & GitHub | Version control and collaboration |
| GitHub Actions | Continuous Integration |
| Automated tests | Application reliability |

## Architecture

NISS will initially follow a **modular monolithic architecture**.

The system will have separate business modules with clearly defined responsibilities while running within one Django application.

### High-level architecture

```text
                 Simulated Bank Clients
              /          |           \
           OPay       Moniepoint    FirstBank
              \          |           /
               \         |          /
                 NISS API Layer
                       |
                Switching Engine
                       |
          +------------+------------+
          |            |            |
      Directory     Transaction   Bank Adapters
       Service       Manager       |
          |            |       +---+---+
          |            |       |       |
          |            |    Bank A  Bank B
          |            |
          +------------+
                       |
                 Ledger Engine
                       |
                  PostgreSQL
                       |
           Recovery / Settlement /
               Reconciliation
```

*This is the intended conceptual architecture. Individual components will be implemented progressively.*

### Planned core modules

| Module | Responsibility |
|---|---|
| Banks | Manage simulated financial institutions |
| Accounts | Manage customer bank accounts |
| Directory | Identify banks and resolve account information |
| Switching | Route requests between financial institutions |
| Transfers | Manage interbank transfer processing |
| Ledger | Maintain financial records using double-entry bookkeeping |
| Recovery | Handle uncertain and failed transaction outcomes |
| Settlements | Calculate interbank net positions |
| Reconciliation | Identify inconsistencies between financial records |
| Audit | Record important system activities |

Modules will be introduced as their respective development phases begin.

## Transaction Lifecycle

A typical simulated interbank transfer will follow this conceptual process:

1. **Initiation:** A customer requests a transfer through a simulated sending bank.
2. **Name Enquiry:** The system identifies the destination bank and verifies the beneficiary account.
3. **Validation:** The sending bank validates the transaction request.
4. **Routing:** NISS routes the credit request to the destination bank.
5. **Processing:** The destination bank processes the credit request.
6. **Response:** The transaction result is returned to the switching system.
7. **Ledger Recording:** Financial movements are recorded.
8. **Recovery:** Uncertain outcomes are investigated rather than blindly retried.
9. **Settlement:** Interbank obligations are calculated.
10. **Reconciliation:** Transaction and ledger records are compared.

The actual implementation will account for independent transaction boundaries, timeouts, duplicate requests, and other distributed-system challenges.

## Key Engineering Concepts

The project will explore several important backend and financial engineering concepts:

- **Idempotency:** Preventing duplicate financial operations when requests are repeated.
- **Concurrency Control:** Protecting account balances and financial records during simultaneous operations.
- **Database Transactions:** Maintaining consistency during individual financial operations.
- **Double-Entry Bookkeeping:** Ensuring financial journal entries balance.
- **Transaction State Management:** Tracking the lifecycle of a transfer.
- **Failure Recovery:** Handling timeouts and uncertain transaction outcomes safely.
- **Settlement:** Calculating obligations between participating financial institutions.
- **Reconciliation:** Comparing records to identify discrepancies.
- **Auditability:** Maintaining traceable records of important operations.

## Development Roadmap

NISS will be developed incrementally.

| Phase | Focus | Status |
|---|---|---|
| 0 | Project foundation and CI | Completed |
| 1 | Banks and accounts | Planned |
| 2 | Bank directory and name enquiry | Planned |
| 3 | Bank adapter architecture | Planned |
| 4 | Ledger engine | Planned |
| 5 | Interbank transfer engine | Planned |
| 6 | Failure handling and recovery | Planned |
| 7 | Settlement simulation | Planned |
| 8 | Reconciliation and audit | Planned |
| 9 | Security and production-style hardening | Planned |

## Continuous Integration

NISS uses GitHub Actions to automate backend quality checks.

The CI workflow currently performs:

1. Repository checkout.
2. Python environment setup.
3. Dependency installation.
4. PostgreSQL service initialization.
5. Django system checks.
6. Missing migration checks.
7. Database migrations.
8. Automated tests.

The workflow runs on pushes to `main` and pull requests targeting `main`.

Continuous Deployment will be considered when the application is ready for hosting.

## Getting Started

### Prerequisites

- Python 3.11
- PostgreSQL
- Git

### 1. Clone the repository

```bash
git clone https://github.com/Houzsaad/niss-interbank-switching-simulator.git

cd niss-interbank-switching-simulator
```

### 2. Navigate to the backend

```bash
cd backend
```

### 3. Create and activate a virtual environment

Windows PowerShell:

```powershell
py -3.11 -m venv venv
venv\Scripts\activate
```

### 4. Install dependencies

```bash
python -m pip install --upgrade pip

pip install -r requirements.txt
```

### 5. Configure environment variables

Create a `.env` file inside the `backend/` directory.

```env
SECRET_KEY=your-secret-key
DEBUG=True

DB_NAME=niss_db
DB_USER=postgres
DB_PASSWORD=your-postgres-password
DB_HOST=localhost
DB_PORT=5432
```

Create the PostgreSQL database named `niss_db` before proceeding.

### 6. Apply database migrations

```bash
python manage.py migrate
```

### 7. Run the development server

```bash
python manage.py runserver
```

The backend will be available at:

```text
http://127.0.0.1:8000/
```

## Project Structure

```text
niss-interbank-switching-simulator/
│
├── .github/
│   └── workflows/
│       └── ci.yml
│
├── backend/
│   ├── apps/
│   │   ├── banks/
│   │   └── accounts/
│   │
│   ├── config/
│   ├── manage.py
│   ├── requirements.txt
│   ├── .env.example
│   └── .env
│
├── docs/
│   ├── architecture.md
│   ├── database-design.md
│   ├── transaction-lifecycle.md
│   ├── api-specification.md
│   └── development-roadmap.md
│
├── .gitignore
└── README.md
```

Additional Django applications will be introduced as the project evolves.

## Project Scope and Disclaimer

NISS is an independent educational simulation.

It is not an official NIBSS implementation, is not affiliated with the Central Bank of Nigeria (CBN), NIBSS, or any financial institution, and does not connect to real banking infrastructure.

It does not process real money or use real customer financial data.

The project is intended to explore general engineering principles behind payment switching and interbank transaction processing, not reproduce proprietary banking infrastructure.

## Author

**Huzaifa Sa'ad**

IT Student | Python / Django Backend Developer

GitHub: [@Houzsaad](https://github.com/Houzsaad)

---

*Building NISS to understand not just how money moves between banks, but how the systems behind those movements maintain reliability, consistency, and trust.*
