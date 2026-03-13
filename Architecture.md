<!-- obsidian --><h1 data-heading="Architecture">Architecture</h1>
<p>Majordom Finance uses a layered architecture where AI interprets language but math is validated by strict accounting rules.</p>
<p><strong>Core principle: "Logic over AI"</strong> — the LLM translates text, but it cannot save an unbalanced transaction.</p>
<hr>
<h2 data-heading="System Overview">System Overview</h2>
<pre><code>┌─────────────────────────────────────────────────────────┐
│                    USER INPUT                           │
│         Web UI (Streamlit)  │  Mobile (Telegram Bot)   │
└─────────────────┬───────────┴──────────────┬────────────┘
                  │                          │
                  ▼                          ▼
┌─────────────────────────────────────────────────────────┐
│                  PYTHON BACKEND                         │
│                                                         │
│   ┌─────────────────┐    ┌──────────────────────────┐  │
│   │   AI Layer      │    │   Validation Layer       │  │
│   │                 │    │                          │  │
│   │  Ollama/Llama3  │───▶│  Double-Entry Check      │  │
│   │  text → JSON    │    │  sum(postings) == 0      │  │
│   └─────────────────┘    └──────────┬───────────────┘  │
│                                     │                   │
└─────────────────────────────────────┼───────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────┐
│                   POSTGRESQL                            │
│                                                         │
│   accounts │ transactions │ postings                   │
│                                                         │
└─────────────────────────────────────────────────────────┘
</code></pre>
<hr>
<h2 data-heading="Docker Services">Docker Services</h2>
<p>All components run as Docker containers, orchestrated by a single <code>docker-compose.yml</code>.</p>
<pre><code>docker-compose.yml
├── postgres        ← Database (port 5432, internal only)
├── ollama          ← Local AI — auto-pulls llama3 on first start
├── app             ← Streamlit web UI (port 8501)
└── telegram-bot    ← Telegram bot (no exposed port)
</code></pre>
<p>Each service communicates through a private Docker network. Only the Streamlit UI is exposed to the host machine.</p>
<hr>
<h2 data-heading="Data Flow">Data Flow</h2>
<p><strong>1. User Input</strong></p>
<pre><code>"spent 200 RON on fuel, paid from ING"
</code></pre>
<p><strong>2. AI Processing (Ollama/Llama3)</strong></p>
<pre><code class="language-json">{
  "date": "2026-03-14",
  "description": "Fuel",
  "postings": [
    { "account": "Expenses:Auto:Fuel",  "amount":  200.00, "currency": "RON" },
    { "account": "Assets:ING",          "amount": -200.00, "currency": "RON" }
  ]
}
</code></pre>
<p><strong>3. Validation (Python)</strong></p>
<pre><code>sum(postings) = 200.00 + (-200.00) = 0.00 ✅
</code></pre>
<p><strong>4. Storage (PostgreSQL)</strong><br>
Transaction saved atomically (BEGIN/COMMIT). If validation fails, nothing is saved.</p>
<p><strong>5. Dashboard Update (Streamlit)</strong><br>
Net Worth and expense charts refresh from the database.</p>
<hr>
<h2 data-heading="Database Schema">Database Schema</h2>
<pre><code class="language-sql">accounts
  id, name, type (Assets/Liabilities/Income/Expenses/Equity),
  currency, created_at

transactions
  id, date, description, payee, status (confirmed/pending),
  created_at

postings
  id, transaction_id → transactions.id,
  account_id → accounts.id,
  amount DECIMAL(19,4), currency, note
</code></pre>
<p><strong>Constraint:</strong> <code>SUM(postings.amount) WHERE transaction_id = X</code> must equal <code>0</code>.</p>
<hr>
<h2 data-heading="Tech Stack">Tech Stack</h2>

Component | Technology | Version
-- | -- | --
Database | PostgreSQL | 16-alpine
Local AI | Ollama + Llama3 | latest
Web UI | Python + Streamlit | 3.12 / latest
Mobile Bot | python-telegram-bot | v20+ (async)
Containerization | Docker Compose | v2


<hr>
<h2 data-heading="Design Decisions">Design Decisions</h2>
<p><strong>Why PostgreSQL instead of plain-text files (Beancount)?</strong><br>
PostgreSQL enables complex queries, fast aggregations for charts, and scales well as transaction volume grows. Beancount export may be added later as an audit feature.</p>
<p><strong>Why Streamlit instead of a full frontend?</strong><br>
Streamlit lets a single Python developer build a functional, decent-looking UI without JavaScript. The business logic lives in a separate <code>services/</code> layer, making a future migration to FastAPI + React straightforward.</p>
<p><strong>Why Ollama instead of a cloud API?</strong><br>
Your financial data never leaves your machine. Ollama runs Llama3 locally. No API keys, no usage costs, no data sent to third parties.</p>
<p><strong>Why Telegram for mobile?</strong><br>
Telegram bots require zero app installation on the user's side and the API is simple. The bot accepts commands only from a whitelisted user ID defined in <code>.env</code>.</p>