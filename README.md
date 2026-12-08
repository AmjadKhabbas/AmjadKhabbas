# Amjad Khabbas

**Software engineer building production AI**: RAG and retrieval systems, LLM agents, and the evals that prove they work. Python · FastAPI · AWS. Toronto.

[Portfolio](https://amjadkhabbas.up.railway.app) · [LinkedIn](https://linkedin.com/in/AmjadKhabbas)

## Projects

### [crypto-narrative-rag](https://github.com/AmjadKhabbas/crypto-narrative-rag)
Ask *"what's driving crypto this week?"* and get a short answer where every claim cites its source article. The app shows what *coincided* with price moves and never claims a headline caused one.

- Hybrid retrieval: BM25 + `all-MiniLM-L6-v2` embeddings, fused with reciprocal rank fusion and a recency boost
- Claude research agent with tools (`search_news`, `get_prices`, `find_event`, `biggest_moves`), capped at 6 calls
- Relevance gate: returns "no relevant coverage" instead of guessing when retrieval is weak
- Eval suite (retrieval, agent answers, time-phrase parsing) and scheduled ingestion in GitHub Actions

`Python` `Anthropic SDK` `sentence-transformers` `SQLite` `Streamlit` `GitHub Actions`

### docs-rag
RAG over the FastAPI docs, built from first principles (no LangChain).

- Hand-written BM25 (NumPy) + BGE dense embeddings (ChromaDB), fused with RRF and reranked by a cross-encoder
- Structure-aware chunking that keeps code blocks intact; found the changelog was **46%** of chunks and outranked current docs, so removed it
- Eval harness comparing BM25, dense, hybrid and reranked retrieval on Recall@k, MRR and latency, tested with pytest in CI

`Python` `sentence-transformers` `ChromaDB` `NumPy` `pytest`

### [GTA Auction](https://gtaauction.com): production LLM app
End-to-end AI listing platform for a weekly auction business: listing time cut from **minutes per item to seconds**, with an always-on AWS agent and a **1–3 s** inference pipeline (async workflows, streaming, caching). Closed source.

`Python` `FastAPI` `OpenAI` `AWS`

## Experience

- **Solutions Engineer, Brock Solutions**: LLM tools that summarize log traces and draft knowledge articles; AI agents with Copilot + Power Automate; document-processing scripts for **50+ client sites**, saving **250+ hours** of manual work
- **AI Engineering Intern, 3E Robotic Technology**: AI patient monitoring in production for **1,500+ patients**; **35%** lower data-pipeline latency through async Python and SQL optimization
- **Solutions Optimization Intern, Mondelez International**: digital maintenance platform that cut downtime **23%** and saved **$1.2M**; trained **400+ users**
- **Software Engineer, MacEwan University**: assessment platform for **11,000+** students and faculty, with an async backend that holds up under peak exam load

B.Sc. Computer Science (Specialized Honours), York University

## Stack

**AI:** LLMs (Claude, OpenAI, Gemini) · RAG · hybrid search · cross-encoder reranking · ChromaDB · retrieval evals (Recall@k, MRR) · AI agents
**Engineering:** Python · TypeScript · SQL/PostgreSQL · FastAPI · React · Flutter · AWS · Azure · GitHub Actions · pytest
