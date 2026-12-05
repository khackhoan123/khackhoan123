### Ta Khac Khoan

Full-stack software engineer based in Ho Chi Minh City, Vietnam.  
Currently interning at **LAZTAR**, building enterprise web/mobile features and automated test suites (500+ tests), after graduating in Software Engineering from FPT University (Korean BrSE track).

I care about clean interfaces, predictable backend systems, and fast feedback loops.

**Stack**  
`TypeScript` · `React` · `Next.js` · `Tailwind CSS` · `React Native`  
`Java (Spring Boot)` · `C# (.NET 8 / ASP.NET Core)` · `PostgreSQL` · `SQL Server`  
`Playwright` · `xUnit` · `Docker` · `Gemini API`

**Selected Work (Private / NDA)**  
- **PickCourt Platform** — Enterprise booking features (.NET 8, ABP Framework, React Native) backed by 500+ automated xUnit & UI validation tests.
- **FreshLink Mini-WMS** — Served as Team Lead & BA, defining domain workflows, ERDs, and acceptance criteria for a 5-member team.

## Applied AI Architecture
- **Async AI Pipeline & Model/Cost Routing**: Decoupled `@Async` execution with retries, scheduled failure recovery, API fallbacks, and strict transaction boundaries. Routes lightweight checks (NSFW / profanity moderation) to Moderation APIs and reserves VLMs for complex visual tasks to minimize latency and token cost.
- **Cross-Domain Hybrid Search (2D Anime → Real Costume)**: In-memory Dual-Vector search using Cosine Similarity with dynamic weighting (default `0.7` visual / `0.3` text), paired with VLM garment-attribute extraction to remove background noise and lexical keyword filtering for exact character/anime matching.
- **Controlled Dynamic RAG & Human-in-the-Loop (HITL)**: Cosplay pose/style scoring combines Admin-defined rubrics with community-sourced RAG (rate-limited to 1 entry/account/IP, hard-capped at `50/50` weight) behind a Human-in-the-loop moderation gate to prevent **Data Poisoning** and **Rule Drift**.
- **Defense in Depth (AI Security)**: Protects scoring, review sentiment analysis, and auto-description flows against text and image **Prompt Injection** via strict user-data isolation, **Structured Outputs (JSON Schema)** enforcement, and RAG-based cosplay domain validation.
- **Deterministic Features & Quantitative Evals**: Implemented Virtual Try-On and a Euclidean-distance character quiz (decoupling offline AI question generation from deterministic code-based scoring), alongside curated **Evals** datasets to measure search relevance and catch regressions during prompt tuning.

**Links**  
[Portfolio](https://takhackhoan-portfolio.vercel.app/) · [Email](mailto:takhackhoan@gmail.com)
