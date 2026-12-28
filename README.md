# FrontDesk AI

An AI front-desk assistant for clinics, sold to UK/EU small businesses.
Phase 1: a chat widget that answers questions from the clinic's own knowledge base (RAG),
collects leads, escalates emergencies, and always discloses it is an AI.

**youtube Live demo:** [https://www.youtube.com/watch?v=SEJeC2w_OSU&list=PLWcPfBV5VbQQ&index=3)

**Live demo:** [web-tau-silk-53.vercel.app](https://web-tau-silk-53.vercel.app)
**Demo clinic:** Bright Smile Dental (fictional)


---




## Tech stack

| Layer | Technology |
|---|---|
| API | NestJS 11, TypeScript, Node 20 |
| Web | Next.js 15 App Router, React 19, TypeScript |
| Database | MongoDB Atlas (free M0), Mongoose |
| Vector search | Atlas Vector Search (768-dim, L2-normalised) |
| LLM | Google Gemini 2.5 Flash |
| Embeddings | Gemini `gemini-embedding-001` (768 dims) |
| API hosting | Render (Frankfurt, EU) |
| Web hosting | Vercel |
| Monorepo | npm workspaces |




## Compliance

- **EU AI Act Art. 50:** widget discloses AI identity in welcome message and footer; bot answers "I am an AI" if asked.
- **No medical advice:** no diagnosis, no medicine recommendations; urgent cases directed to call clinic / 999 / NHS 111.
- **GDPR:** explicit consent checkbox on lead form; TTL indexes delete conversations after 30 days and leads after 90 days.
- **Multi-tenant isolation:** every DB document has `tenantId`; every query filters by it.

---

## Deployment

See [DEPLOY.md](DEPLOY.md) for Render + Vercel step-by-step instructions.
