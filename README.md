# Amjad Khabbas

AI engineer. I build LLM systems I can measure: retrieval pipelines, tool-using agents, and the evals that show whether they actually work.

## Featured project

### [crypto-narrative-rag](https://github.com/AmjadKhabbas/crypto-narrative-rag)
Ask *"what's driving crypto this week?"* and get a short answer where every claim cites its source article, and the answer never claims a headline *caused* a price move.

- Hybrid retrieval: BM25 + `all-MiniLM-L6-v2` embeddings, fused with reciprocal rank fusion and a recency boost
- Claude research agent with tools (`search_news`, `get_prices`, `find_event`, `biggest_moves`), capped at 6 calls
- A relevance gate that refuses to answer when coverage is weak, instead of hallucinating
- Eval suite for retrieval, agent answers and time-phrase parsing, run in GitHub Actions
- Scheduled ingestion of RSS news + CoinGecko prices into SQLite

`Python` `Anthropic SDK` `sentence-transformers` `SQLite` `Streamlit` `GitHub Actions`

## Experience

Engineering work at **Mondelez**, **3E Robotic Technology** and **MacEwan University**:

- ML pipeline on Azure ML: **29% faster inference**, **14% higher accuracy**
- Python + SQL fault detection: **30% less factory downtime**
- Automated manufacturing insights: **$3.4M in product waste saved**

Also built:

- **Shippal**: cross-border shipping marketplace, **300+ signups**
- A multi-threaded product-listing automation SaaS used by real businesses (**85% vendor efficiency gain**)

## Tools I use

Python · TypeScript · SQL · Anthropic API · RAG (BM25, embeddings, reranking) · Azure ML · Next.js · Stripe · GitHub Actions
