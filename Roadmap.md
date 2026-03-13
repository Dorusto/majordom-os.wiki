# Roadmap

Majordom Finance is built in public, milestone by milestone. Each milestone has a clear "done" definition before development starts.

**Track live progress:** [GitHub Issues](https://github.com/Dorusto/majordom-os/issues) · [Project Board](https://github.com/users/Dorusto/projects/3)

---

## Milestone 0 — Docker Foundation
> **Done when:** `docker-compose up && python scripts/test_connections.py` returns ✅ for all services.

- [ ] `docker-compose.yml` with 4 services: postgres, ollama, app, telegram-bot
- [ ] Ollama auto-pulls `llama3` model on first start
- [ ] PostgreSQL schema: `accounts`, `transactions`, `postings` tables
- [ ] `.env.example` with all variables documented
- [ ] `.gitignore` protecting all private data
- [ ] Connection test script

---

## Milestone 1 — AI Engine
> **Done when:** `python scripts/add_transaction.py "spent 200 RON on fuel"` saves a valid transaction to the database.

- [ ] Ollama client wrapper (Python)
- [ ] System prompt engineering for Llama3 (Romanian language support)
- [ ] Transaction service with double-entry validation (`sum == 0`)
- [ ] Account service (create, list accounts)
- [ ] SQLAlchemy models
- [ ] Seed SQL with initial account hierarchy (Assets, Expenses, Income)
- [ ] CLI test script

---

## Milestone 2 — Streamlit Dashboard
> **Done when:** I can open `localhost:8501`, add a transaction in plain text, and see Net Worth update.

- [ ] Main layout with sidebar navigation
- [ ] Dashboard page — Net Worth card + 6-month chart
- [ ] Add Transaction page — text input → AI preview → confirm → save
- [ ] Transaction history page
- [ ] Reports page — expenses by category (bar chart)

---

## Milestone 3 — Telegram Bot
> **Done when:** Sending `/add spent 5 RON on bread` via Telegram saves the transaction to the database.

- [ ] Bot setup with user ID authentication (private — only your Telegram)
- [ ] `/add <text>` — natural language transaction with inline confirm/cancel
- [ ] `/balance` — current Net Worth
- [ ] `/last` — last 5 transactions
- [ ] `/month` — current month expenses by category

---

## Milestone 4 — Release
> **Done when:** Someone with no experience can install Majordom Finance in 10 minutes following only the README.

- [ ] `data/demo_data.sql` — fictional transactions for testing (no personal data)
- [ ] `README.md` — complete installation guide
- [ ] `setup.sh` — one-command install script
- [ ] Docker healthchecks for all services
- [ ] (Optional) CasaOS app descriptor

---

## Backlog (Post-MVP)

Features planned after the MVP is stable:

- **Fuelino CSV import** — historical auto/moto data migration
- **Bank statement import** — CSV from BCR/ING with auto-reconciliation
- **Budget alerts** — Telegram notification when monthly limit is exceeded
- **Multi-currency** — RON/EUR/USD with automatic exchange rates
- **Beancount export** — plain-text export for auditing via Fava
- **Sankey chart** — visualize money flow (income → expenses)
- **FastAPI + React frontend** — UI migration when user base grows
- **Bare metal installer** — custom ISO for MiniPC/homelab

---

## Contributing

This project is built in public. Follow the development on:
- [YouTube — Building in Public](https://youtube.com/@dorulian)
- [Substack DevLog](https://dorulian.substack.com/)

Issues and PRs welcome after Milestone 0 is complete.