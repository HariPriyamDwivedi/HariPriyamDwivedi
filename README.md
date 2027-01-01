## Hi, I'm Hari 👋

I'm an AI engineer. I build LLM apps that run in production: multi-agent systems, RAG over company documents, and the tools agents use to act in email and calendars.

In my last role, I built specialist agents for an enterprise multi-agent platform on Google ADK:

- **Safe email sending.** The agent could treat "send an email to Bob" as permission to send. I built a check in code so nothing goes out until the user has seen the draft and approved it in a later message.
- **Reliable reminders.** I built delivery across the web portal, email and WhatsApp, with retries, crash recovery and safeguards against duplicates. I tested the agent with 142 cases, each of which had to pass three times in a row.
- **Email and calendar connectors.** I built MCP servers for Gmail, Microsoft 365 and Google Calendar, so other AI tools can use them.

I also worked on RAG with per-account knowledge bases (Qdrant), scheduling and recruiting agents, A2A communication between agents, and Docker deployments on AWS EC2 and GCP.

That code belongs to the company, so it isn't here. What's here is my own work.

### Featured projects

**[Trip Concierge](https://github.com/HariPriyamDwivedi/trip-concierge)**: a trip-planning assistant on Google ADK. The web app runs one agent with about ten tools and agentic RAG over uploaded files and the web. The repo also has a multi-agent version you run from the command line (a coordinator with guide, budget and planner agents), plus an MCP server and an A2A budget service. FastAPI backend, React frontend, Postgres, OAuth, Docker Compose, and a test suite.

**[Governed support agent](https://github.com/HariPriyamDwivedi/governed-support-agent)**: a customer-support agent on LangGraph for a fictional Indian store. It finds answers with hybrid search (keyword + Chroma vector search, merged by reciprocal rank fusion) plus an ontology of the store's policies, so a Gold member asking to return vegetables gets the no-returns rule for perishables, with the rule path cited. It looks up only the customer's own orders, opens tickets, and pauses for a named approver before large refunds. Personal data (phone, Aadhaar, PAN, UPI…) is redacted with Presidio before the agent sees it; guardrails catch prompt injection, uncited answers and unapproved refund promises; every decision goes into a hash-chained audit log, mapped to the OWASP LLM Top 10. Every model call goes through LiteLLM, routed by job with fallback, logged with cost and capped per request. It's measured: 90 eval cases (normal questions, attacks, personal data and a held-out set) gate every change on retrieval, rule paths, approvals, injection blocking and zero PII leaks, and every request is traced to Langfuse or a local file, linked to the audit log. It runs fully offline, so its 190 tests are free. It ships as a FastAPI service in a non-root Docker container that starts with one command. CI runs the evals, scans for secrets and vulnerable packages, and puts a real refund through the built image.

### What I work with

**AI:** Google ADK, LangGraph, LangChain, LiteLLM, guardrails and PII redaction (Presidio), evals and tracing (Langfuse), multi-agent orchestration, RAG (hybrid search, ontology-based retrieval), MCP, A2A, tool calling, structured outputs

**Backend:** Python, FastAPI, PostgreSQL, MongoDB, Qdrant, WebSockets, OAuth 2.0

**Infra:** Docker, GitHub Actions, AWS (EC2, S3), GCP

**Frontend:** React

### Background

B.Tech in Data Science and AI from IIIT Dharwad (2024). Before that role: a Python backend internship at a fintech company and an NLP internship building semantic search and chatbots.

### Get in touch

Open to AI engineer and forward deployed engineer roles, remote or on-site in India.

[LinkedIn](https://www.linkedin.com/in/hari-priyam-dwivedi/)
