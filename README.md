## Currently building: [Leadgrab](https://leadgrab.com.br)

A multi-tenant SaaS for real estate agents in Brazil, currently pre-launch. A solo project, from data modeling to production operations.

**Product**

- An AI assistant that handles the agent's clients on WhatsApp. It understands text and voice messages, identifies what each client is looking for, recommends matching listings and proposes visit times from the agent's calendar, with human confirmation.
- Handoff to the agent when a conversation needs a person, or just a notification, without interrupting the conversation.
- Mortgage paperwork tracking: the agent sets the required documents, the assistant follows up with the client, and the files are stored encrypted.
- Leads from Grupo OLX (ZAP, Viva Real, OLX) through a certified webhook integration, unified with leads from WhatsApp and the agent's website into a single pipeline.
- A website for each agent, with 18 templates, a custom subdomain and a property catalog.
- A PWA dashboard with the lead pipeline, conversations and visit calendar, plus WhatsApp alerts for the agent.

**Engineering**

- **AI:** LLM orchestration without an agent framework, built as a deterministic TypeScript pipeline. The model only generates the text; business rules live in code, and every reply is validated before it is sent. Prompt-injection defenses keep user input separate from instructions, with automatic failover between providers.
- **Security:** multi-tenant isolation with Row-Level Security in PostgreSQL, verified by a test suite that attacks the system itself on a disposable database, trying to read and modify another tenant's data. Also recurring offensive testing with AI agents and independent code and security review before every delivery.
- **Consistency:** idempotent webhooks, jobs, migrations and deploys. LLM and HTTP calls stay outside database transactions, so provider latency never holds locks or connections.
- **Data and operations:** encryption at rest for files and OAuth tokens, scrypt password hashing, PII-free logs and data deletion compliant with the LGPD (Brazil's data protection law). Automated, reproducible deploys with a database backup first, monitoring with alerts, daily backups with tested restores and ~1,200 automated tests, including integration tests against a real PostgreSQL.

Stack: Node.js, TypeScript, PostgreSQL, WhatsApp Cloud API, Google Calendar API, OpenRouter, Linux, Cloudflare.

## Previous experience

**Steel industry (Brazil)**

MES, MES–ERP integrations and enterprise web applications, from legacy VB6 to .NET 9.

- Production support working directly with users: outages, errors and data inconsistencies, plus bug-fix and improvement requests, from requirements to validation.
- Diagnosed and fixed slow screen loading, from ~1.5 min to under 1 s, by rewriting queries as indexed SQL and replacing AutoMapper with manual mapping.
- Evolved the architecture and REST APIs of a financial system used by multiple departments (ASP.NET Web API, DDD, Clean Architecture).
- Automated manual processes with Python, eliminating ~10 h/week of work.

Stack: C#, .NET, ASP.NET MVC / Web API, Entity Framework, NHibernate, SQL Server, Oracle (PL/SQL), Python, Azure DevOps.

## Contact

X: [@gleizi](https://x.com/gleizi)
