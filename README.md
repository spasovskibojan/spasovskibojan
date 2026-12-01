# Bojan Spasovski

Full-stack AI engineer. I build AI products that real clients use, and the parts that keep the AI honest: answers that cite a source or refuse, a person in the loop for risky cases, and evals in CI.

For the past 1.5+ years I've been at FinqUP, where I joined as an intern in May 2025 and have been a Full-Stack AI Engineer since September 2025. On an **AI bookkeeping SaaS** used by 14 companies I design how the agents reason: the steps from vision-model extraction of invoices and bank statements to a proposed journal entry, the prompts and structured output, and the accounting rules that check each entry balances before an accountant approves it. I also work full-stack on it; it saves about 11 minutes per invoice. With our product owner I built **EmailAuto**: three LLM agents (classifier, reasoner, writer) that sort incoming email and draft replies. In automatic mode it answers 86.6% of emails without a person and saves about 5 minutes per email, while a criticality score holds sensitive ones back for a human. I also build the applications for an **on-premise appliance running fine-tuned local LLMs**, so client data stays on the client's hardware.

That code is private, so what you see here is what I build on my own.

Final-year Software Engineering student at FINKI, Skopje (GPA 9.19 / 10), graduating June 2027.

## Featured

**[DocuBrain](https://github.com/spasovskibojan/DocuBrain)**: RAG document assistant ([live demo](https://spasovskibojan.github.io/DocuBrain/) · [demo video](https://www.youtube.com/watch?v=r9romrPRgfE)). Ask questions over your PDFs and get answers that cite the exact file, page and passage, or a refusal when the documents don't contain the answer: 3/3 unanswerable questions refused, expected fact in 30/30 answers. I compared four retrieval strategies on a 33-question golden set: hybrid search (dense + BM25 with RRF) in Qdrant reached Hit@1 0.97 vs 0.80 dense-only, and the cross-encoder reranker lowered accuracy on this corpus, which I report instead of hiding. Error analysis found the model citing the wrong contract version even when the right passage was retrieved; grouping passages by file fixed it, and I fixed the same blind spot in the RAGAS judge. Per-user data isolation, JWT auth, rate limiting, 35 tests against a real PostgreSQL database in GitHub Actions, Langfuse tracing on every request, Docker and Kubernetes. `Python` `FastAPI` `LangGraph` `Qdrant` `PostgreSQL` `Redis` `Langfuse` `React` `Kubernetes`

## More projects

**[Smart Routing App](https://github.com/spasovskibojan/Smart-routing-app)**: multi-stop route planner ([live](https://smart-routing-app-1.onrender.com)) with 29 users since launch, including 2 dispatchers who use it every day. Add stops on the map or by address, get the shortest order for a round trip or one-way route by car, bike or on foot, with turn-by-turn directions. JWT login, saved routes per user, CSV import. `React 19` `React Leaflet` `Django REST Framework` `PostgreSQL` `OpenRouteService`

**[StockMind](https://github.com/spasovskibojan/stockmind-ai)**: AI-powered store management ([live](https://stockmind-web-7x89.onrender.com), demo login `demo` / `demo12345`; free tier, so the first load can take about a minute). Inventory, sales and suppliers, with four AI features: product description generation, daily insights, restock recommendations, and a chat assistant with tool calling. JWT auth, English and Macedonian UI, Docker Compose locally, deployed on Render with Neon PostgreSQL. `Django` `Django REST Framework` `PostgreSQL` `React` `Vite` `Groq` `Docker`

**[CryptoAnalysis](https://github.com/spasovskibojan/CryptoAnalysis)**: crypto market dashboard ([live](https://cryptoanalysis-web.onrender.com)). Three deployed services for technical analysis, news sentiment and LSTM price prediction, with fallbacks when external APIs rate-limit. `Python` `Django` `FastAPI` `TensorFlow`

## Stack

- **AI / LLM:** LLM agents, LangGraph, LangChain, RAG, hybrid search (BM25 + dense), Qdrant, local LLMs, Gemini, Groq, RAGAS, Langfuse
- **Backend:** Python, FastAPI, Django REST Framework, Flask, background workers, IMAP / SMTP, C# / .NET
- **Data:** PostgreSQL, Redis, Qdrant, Supabase
- **Frontend:** TypeScript, React, Angular
- **DevOps and quality:** Docker, Kubernetes, GitHub Actions, pytest
- **Security:** JWT, role-based access, per-user and per-tenant data isolation, rate limiting

## How I work

I measure before I trust: golden sets and evals decide retrieval and prompt changes, even when the result goes against me. When the AI isn't sure or the case is sensitive, it refuses or a person decides. I use AI coding tools every day and I'm accountable for every line I ship.

## Get in touch

Open to remote full-stack AI engineering roles (CET).

[Portfolio](https://bojanspasovski.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/bojan-spasovski-mk2004/) · bojan.business04@gmail.com
