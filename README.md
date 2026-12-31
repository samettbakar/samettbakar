# Samet Bakar
**Senior AI Engineer & AI Solutions Architect | AI Agents, LLM, RAG, Python**

I build LLM agents, RAG and automation and take them from the first requirement to live use. I start where AI will make money, measure it before release and leave the final decision to a person. Behind that are 10+ years in retail, where I made these decisions myself.

## Live systems

**Decision Audit System, fashion retail** · [live](https://samettbakar.github.io/decision-audit-system/) · [code](https://github.com/samettbakar/decision-audit-system)
An AI agent checks the written reason behind a stock decision against meeting notes and emails, then shows its profit or loss. A person decides.
- Ran on 36 weeks of real sales and stock data from 40 stores
- In a separate test, correctly told whether the reason for extra stock was sound in 55 of 56 cases; without AI it was 26
- The LLM only reads the evidence; fixed, zero-token rules give the verdict
- 55% fewer tokens on long documents, at the same accuracy
- Python, SQL, hybrid RAG, MCP, Gemini API, n8n, Docker, CI/CD. New version: pgvector, Langfuse, FastAPI

**Decision Audit System, grocery** · [live](https://samettbakar.github.io/decision-audit-system-fmcg/) · [code](https://github.com/samettbakar/decision-audit-system-fmcg)
Checks every supermarket order against what the store needed.
- 39,469 real orders audited, 5,148 (13%) above need
- 3.4% less average stock in simulation, with profit nearly unchanged

## In use
- **SENSE:** 6 agents share my daily work and an auditor agent checks every output. Built with Claude Code.
- **Voice receptionist:** finds an open slot, books it once the caller confirms and emails a summary. Adapted to 4 lines of business. ElevenLabs, Zapier, MCP, TypeScript.
- **Customer request triage:** sorts requests in two languages by topic and urgency in under 4 seconds. Make, Gemini.

## Stack
- **LLM and agents:** Gemini API, prompt engineering, tool calling, MCP, multi-agent
- **RAG:** embeddings, vector search, BM25, RRF
- **Automation:** n8n, Make, Zapier, ElevenLabs, webhooks
- **Software and cloud:** Python, SQL, TypeScript, Docker, GitHub Actions, REST API, Firebase
- **AI coding agents:** Claude Code, Codex, Cursor
- **Evals and security:** LLM evaluation, LLM-as-judge, human-in-the-loop, OWASP Top 10

## Background
Led the planning side of a 62-store retailer's first AI system through go-live, after planning roles at LC Waikiki and Brooks Brothers.

## Contact
[Website](https://samet-bakar.netlify.app) · [Portfolio](https://samettbakar.github.io) · [LinkedIn](https://linkedin.com/in/sametbakar) · samettbakar@gmail.com
