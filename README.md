# Emir Coşkun

AI Developer at **Carbonorm**, building retrieval and reasoning systems for EU packaging
regulation compliance. Undergraduate in **Artificial Intelligence and Data Engineering** at
Istanbul Aydın University.

Most of what I have built started as a real problem someone actually had: a tour operator
losing hours to manual price checks, students needing practice questions that did not exist,
a compliance team facing a 200-page regulation. I care about systems that survive contact
with production, and about knowing where a language model should and should not be trusted
inside one.

**Working on:** retrieval and reasoning over legal text (knowledge graphs, provenance
tracking, keeping deterministic logic separate from generation) · Turkish NLP, where
English-centric tokenizers break down · production scraping and scheduling infrastructure.

**Tools:** Python, C#/.NET 8, JavaScript, SQL · RAG and knowledge graphs, evaluation design,
fine-tuning, agent tool-use · Redis, Celery, SQLite, WPF, Selenium · Linux, systemd, nginx,
VPS deployment, open-weight models on rented GPUs.

📧 emir@coskun.tech

---

### Not on GitHub

Some of my work cannot be published: it holds client data, credentials, or code owned by my
employer. Writeups covering the architecture, the decisions, and the measured results are
coming.

**Penalyze** and **PenalyzeActive** are a price monitoring and competitor analysis suite for a
tour operator in Antalya. Scraping and normalization across booking platforms, currency
conversion, per-person comparison against competitors, plus a scheduled layer that scans
around 500 hotels per run and flags properties falling behind. Replaced a manual process that
took roughly five minutes per hotel; the current system checks about five hotels per minute.
Over 300,000 analyses by 20+ active users, in production for more than a year.

**CarbonormAI** is a compliance agent for EU packaging regulation. Details pending my
employer's approval.

---

I use AI coding assistants heavily, the way I would use any other tool: I decide what gets built and why, and I check what comes back. The architecture, the data modeling, and the evaluation methodology in these projects are mine. Ask me about any decision in them.
