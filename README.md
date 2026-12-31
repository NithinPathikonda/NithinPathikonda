## Nithin Pathikonda

**Backend Engineer · Go, Python, Kubernetes · Distributed Systems · Agentic AI (MCP, LangGraph)**
Software Developer (SDE 1) at Hewlett Packard Enterprise, Bangalore.

[Portfolio](https://nithinpathikonda.github.io/) · [LinkedIn](https://www.linkedin.com/in/nithin-pathikonda) · [Email](mailto:nithinpathikonda360@gmail.com)

| Role | Company | Dates |
| :--- | :--- | :--- |
| Software Developer (SDE 1) | Hewlett Packard Enterprise | Oct 2024 – present |
| Software Engineering Intern, Automation & AI Systems | Hewlett Packard Enterprise | Feb 2024 – Sep 2024 |

---

### What I work on at HPE

- **Microservices:** Migrated monolithic backends to 20+ FastAPI and Go (Gin) REST services handling 100K+ daily workflow executions at sub-50ms latency (40% faster responses, 3x horizontal scaling headroom).
- **Developer platform:** Built backend services and interactive terminal execution for an internal cloud developer platform used by 300+ engineers and running 5,000+ workflows a week.
- **Agentic AI:** Built Model Context Protocol (MCP) servers that expose Trino and AWS RDS to LLM agents, with LangGraph multi-agent routing at 99.2% task-completion reliability.
- **Data and ML:** Own Dgraph ingestion pipelines behind an enterprise knowledge graph, and an XGBoost hierarchical classifier (30+ classes, 500K+ records) with drift detection and automated retraining.
- **Reliability:** Run 10+ Kubernetes CronJobs and health-monitoring services that removed 15+ hours/week of manual operations at 99.9% availability.
- **Internship:** Built an evaluation framework for agentic AI workflows (tool-calling accuracy, determinism, reliability) and 75+ Pytest cases covering 40+ backend APIs, wired into CI/CD.

### Selected projects

| Project | The problem and how it solves it | Stack |
| :--- | :--- | :--- |
| [llm-gateway-platform](https://github.com/NithinPathikonda/llm-gateway-platform) ([live demo](https://gateway-production-35172179.up.railway.app/agent)) | **Apps that call AI models directly can go down with one provider, overspend, or leak customer data.** This gateway puts one OpenAI-compatible API in front of many models. It switches provider when one fails, enforces budgets in rupees, hides personal details such as PAN and Aadhaar, and traces every request. Built for India AI Open, Round 2. | Python, FastAPI, PostgreSQL, Redis, Docker |
| [Rewove](https://play.google.com/store/apps/details?id=com.kanso.habits) | **One bad day can wipe out a habit streak, and the motivation with it.** Rewove forgives one missed day and only breaks the streak after two in a row. It includes a focus timer, works offline without an account, and has optional cloud sync. Live on Google Play (formerly Kanso). | React Native, Expo, TypeScript, Supabase |
| [build-vocab](https://github.com/NithinPathikonda/build-vocab) | **AI tools give vague results when you don't know the right term.** Describe what you mean ("it charged twice") and get the exact word ("idempotency"), what it connects to, and a sentence to give your AI. Covers 1,414 terms in 37 fields, works offline in the browser, and plugs into coding agents as a skill. | Python, JavaScript, HTML |
| [relentless-interviewer](https://github.com/NithinPathikonda/relentless-interviewer) | **Mock interviews rarely test your own code or return to what you got wrong.** This AI interviewer talks with you by voice, asks about your actual repository, and checks answers against the code. You get a scored report, and weak spots come back after 1, 3 and 14 days until you fix them. | Python, JavaScript, SQLite, Antigravity CLI |
| [mcp-data-bridge](https://github.com/NithinPathikonda/mcp-data-bridge) | **An AI agent with raw database access can be tricked into deleting data.** This gateway sits between the agent and a SQLite database. The agent can explore the schema and run single `SELECT` queries; stacked statements and write commands are blocked, results stop at 100 rows, and every query decision is logged. | Python, FastAPI, Pydantic, SQLite |
| [personal-open-router](https://github.com/NithinPathikonda/personal-open-router) | **Using free AI models across many projects means copying your API key everywhere and risking a surprise bill.** This local proxy keeps the OpenRouter key in one place, works with any OpenAI-compatible client, rejects paid models and add-ons before they are sent, and alerts you if a charge ever appears. | Python, HTTPX, OpenAI SDK |

### Stack

| Area | Tools |
| :--- | :--- |
| Languages | Go, Python, C++, Java, SQL, Bash |
| Backend | FastAPI, Gin, Django, REST API design, API gateways, RBAC, Redis |
| AI and agents | Model Context Protocol, LangGraph, LangChain, multi-agent orchestration, agent evals |
| Cloud and infra | Kubernetes, Docker, AWS (RDS, S3), Jenkins, CI/CD, Linux |
| Data | PostgreSQL, MySQL, Dgraph, Trino |
| ML | XGBoost, scikit-learn, drift detection, retraining pipelines |

### Background

- B.E. in Information Science and Engineering, JSS Science and Technology University (SJCE), 2024. GPA 9.60/10, top 3 in department.
- 500+ algorithm problems solved in C++. Practice repos: [ads_leetcode_cdforces](https://github.com/NithinPathikonda/ads_leetcode_cdforces), [algorithms-leetcode](https://github.com/NithinPathikonda/algorithms-leetcode). Study notes: [ai-mlops-vault](https://github.com/NithinPathikonda/ai-mlops-vault), [system-design-mastery](https://github.com/NithinPathikonda/system-design-mastery).
