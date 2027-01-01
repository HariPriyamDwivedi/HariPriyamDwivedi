## Hi, I'm Hari 👋

I'm an AI engineer. I build LLM apps that run in production: multi-agent systems, RAG over company documents, and the tools agents use to act in email and calendars.

In my last role, I built specialist agents for an enterprise multi-agent platform on Google ADK:

- **Safe email sending.** The agent could treat "send an email to Bob" as permission to send. I built a check in code so nothing goes out until the user has seen the draft and approved it in a later message.
- **Reliable reminders.** I built delivery across the web portal, email and WhatsApp, with retries, crash recovery and safeguards against duplicates. I tested the agent with 142 cases, each of which had to pass three times in a row.
- **Email and calendar connectors.** I built MCP servers for Gmail, Microsoft 365 and Google Calendar, so other AI tools can use them.

I also worked on RAG with per-account knowledge bases (Qdrant), scheduling and recruiting agents, A2A communication between agents, and Docker deployments on AWS EC2 and GCP.

That code belongs to the company, so it isn't here. What's here is my own work.

### Featured projects

**[Governed support agent](https://github.com/HariPriyamDwivedi/governed-support-agent)**: a customer-support agent that knows when to stop and ask a person. Built with LangGraph for a fictional Indian store.

- Refunds above ₹5,000 wait for a manager's approval, in a web app with customer and manager logins.
- Personal data such as phone, Aadhaar and PAN numbers is hidden before the agent sees the message, and decisions go into a tamper-evident audit log.
- 90 eval cases and 400+ automated tests, run on every change. It starts with one Docker command and needs no API keys to try.

**[Trip Concierge](https://github.com/HariPriyamDwivedi/trip-concierge)**: a trip-planning assistant on Google ADK. It answers from your uploaded files, travel guides or the web, shows its sources, and builds a trip board with budget and itinerary. Includes an MCP server and an A2A budget service. FastAPI, React and Postgres. (Commits are under my other account, HariPriyamDwivedi25.)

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
