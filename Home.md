Welcome to the majordom-os wiki!
<!-- obsidian --><h1 data-heading="Majordom Finance">Majordom Finance</h1>
<blockquote>
<p><strong>Your money. Your server. Your rules.</strong></p>
</blockquote>
<p>Majordom Finance is a self-hosted personal finance assistant that understands plain language and stores your data locally — no subscriptions, no Big Tech, no compromises.</p>
<p>You describe your transactions in natural language. The AI (running locally via Ollama) converts them into structured accounting entries. Everything is stored in your own PostgreSQL database.</p>
<hr>
<h2 data-heading="Why Majordom Finance?">Why Majordom Finance?</h2>
<p>Most finance apps ask you to hand over your most sensitive data — bank accounts, spending habits, net worth — to third-party servers. Majordom Finance runs entirely on your own hardware.</p>
<ul>
<li><strong>No cloud.</strong> Your data never leaves your machine.</li>
<li><strong>No subscriptions.</strong> Install once, run forever.</li>
<li><strong>No lock-in.</strong> PostgreSQL is standard SQL. Export anytime.</li>
<li><strong>AI that works offline.</strong> Powered by Ollama + Llama3 running locally.</li>
</ul>
<hr>
<h2 data-heading="How it works">How it works</h2>
<p>You type (or send via Telegram):</p>
<pre><code>spent 200 RON on fuel, paid from ING account
</code></pre>
<p>The AI understands, validates the double-entry bookkeeping rule (debits = credits), and saves the transaction to your database. You see your Net Worth update instantly on the dashboard.</p>
<hr>
<h2 data-heading="Current Status">Current Status</h2>
<blockquote>
<p>🚧 <strong>Active development — MVP in progress</strong></p>
</blockquote>

Milestone | Description | Status
-- | -- | --
M0 — Docker Foundation | docker-compose up starts everything | 🔄 In Progress
M1 — AI Engine | Natural language → database | ⬜ Planned
M2 — Streamlit Dashboard | Web UI for transactions and reports | ⬜ Planned
M3 — Telegram Bot | Add transactions from your phone | ⬜ Planned
M4 — Release | README, demo data, one-command install | ⬜ Planned


<p>Follow progress: <a href="../../issues" data-href="../../issues" class="internal-link">GitHub Issues</a> · <a href="../../projects" data-href="../../projects" class="internal-link">Project Board</a></p>
<hr>
<h2 data-heading="Quick Install (coming at M4)">Quick Install (coming at M4)</h2>
<pre><code class="language-bash">git clone https://github.com/Dorusto/majordom-os.git
cd majordom-os
cp .env.example .env
# Edit .env with your settings
./setup.sh
</code></pre>
<p>Then open <code>http://localhost:8501</code></p>
<hr>
<h2 data-heading="Philosophy">Philosophy</h2>
<p>Majordom Finance is part of the <strong><a class="tag" href="#DEPPSiT">#DEPPSiT</a></strong> movement — <em>Dacă Eu Pot, Poți și Tu</em> ("If I can do it, so can you"). The goal is to make self-hosting accessible, not just for developers.</p>
<ul>
<li><a href="https://majordom.dorustoica.ro" class="external-link" target="_blank" rel="noopener nofollow" aria-label="https://majordom.dorustoica.ro" data-tooltip-position="top">Website</a></li>
<li><a href="https://dorulian.substack.com" class="external-link" target="_blank" rel="noopener nofollow" aria-label="https://dorulian.substack.com" data-tooltip-position="top">Substack DevLog</a></li>
<li><a href="https://youtube.com/@dorulian" class="external-link" target="_blank" rel="noopener nofollow" aria-label="https://youtube.com/@dorulian" data-tooltip-position="top">YouTube — Building in Public</a></li>
</ul># Majordom Finance

> **Your money. Your server. Your rules.**

Majordom Finance is a self-hosted personal finance assistant that understands plain language and stores your data locally — no subscriptions, no Big Tech, no compromises.

You describe your transactions in natural language. The AI (running locally via Ollama) converts them into structured accounting entries. Everything is stored in your own PostgreSQL database.

---

## Why Majordom Finance?

Most finance apps ask you to hand over your most sensitive data — bank accounts, spending habits, net worth — to third-party servers. Majordom Finance runs entirely on your own hardware.

- **No cloud.** Your data never leaves your machine.
- **No subscriptions.** Install once, run forever.
- **No lock-in.** PostgreSQL is standard SQL. Export anytime.
- **AI that works offline.** Powered by Ollama + Llama3 running locally.

---

## How it works

You type (or send via Telegram):
```
spent 200 RON on fuel, paid from ING account
```

The AI understands, validates the double-entry bookkeeping rule (debits = credits), and saves the transaction to your database. You see your Net Worth update instantly on the dashboard.

---

## Current Status

> 🚧 **Active development — MVP in progress**

| Milestone | Description | Status |
|---|---|---|
| M0 — Docker Foundation | `docker-compose up` starts everything | 🔄 In Progress |
| M1 — AI Engine | Natural language → database | ⬜ Planned |
| M2 — Streamlit Dashboard | Web UI for transactions and reports | ⬜ Planned |
| M3 — Telegram Bot | Add transactions from your phone | ⬜ Planned |
| M4 — Release | README, demo data, one-command install | ⬜ Planned |

Follow progress: [[GitHub Issues](https://github.com/Dorusto/issues)](../../issues) · [[Project Board](https://github.com/Dorusto/projects)](../../projects)

---

## Quick Install (coming at M4)

```bash
git clone https://github.com/Dorusto/majordom-os.git
cd majordom-os
cp .env.example .env
# Edit .env with your settings
./setup.sh
```

Then open `http://localhost:8501`

---

## Philosophy

Majordom Finance is part of the **[#DEPPSiT](https://github.com/Dorusto/majordom-os/wiki/_new#DEPPSiT)** movement — *Dacă Eu Pot, Poți și Tu* ("If I can do it, so can you"). The goal is to make self-hosting accessible, not just for developers.

- [[Website](https://majordom.dorustoica.ro/)](https://majordom.dorustoica.ro)
- [[Substack DevLog](https://dorulian.substack.com/)](https://dorulian.substack.com)
- [[YouTube — Building in Public](https://youtube.com/@dorulian)](https://youtube.com/@dorulian)