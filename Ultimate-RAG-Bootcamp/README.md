# Ultimate RAG Bootcamp (LangChain, LangGraph, LangSmith) · Notes

> Building RAG systems end to end with LangChain, then agentic RAG with LangGraph, and tracing/evaluating them with LangSmith.

**Course:** [Ultimate RAG Bootcamp Using LangChain, LangGraph & LangSmith](https://www.udemy.com/course/ultimate-rag-bootcamp-using-langchainlanggraph-langsmith/) (Udemy)
**Instructor:** Krish Naik · 26 sections · 126 lectures
**Started:** Nov 30, 2026

## 🎯 Why I'm taking it
RAG depth (embedding models, vectorization, retrieval quality) was a gap in past interviews. Goal: explain every step of a RAG pipeline simply and build one end to end, including agentic RAG and evaluation.

## 📋 Progress

✅ done · 🟡 in progress · ⏳ not started

| # | Section | Status |
|---|---|---|
| | **Part 1: RAG foundations** | |
| 1 | Introduction | 🟡 |
| 2 | Introduction To RAG | ⏳ |
| 3 | Core Components In RAG | ⏳ |
| 4 | VS Code And Anaconda Installation | ⏳ |
| 5 | Data Ingestion And Data Parsing Techniques | ⏳ |
| 6 | Vector Embedding And Vector Databases | ⏳ |
| 7 | Vector Stores And Vector Databases | ⏳ |
| 8 | Advanced Chunking And Preprocessing Techniques | ⏳ |
| 9 | Hybrid Search Strategies | ⏳ |
| 10 | Query Enhancement | ⏳ |
| 11 | Multi-Modal RAG | ⏳ |
| | **Part 2: Agentic RAG with LangGraph** | |
| 12 | Getting Started With AI Agents And Agentic AI | ⏳ |
| 13 | LangGraph Basics | ⏳ |
| 14 | Agents Architecture | ⏳ |
| 15 | Agentic RAG | ⏳ |
| 16 | Autonomous RAG | ⏳ |
| 17 | Multi-Agent RAG | ⏳ |
| 18 | Corrective RAG | ⏳ |
| 19 | Adaptive RAG | ⏳ |
| 20 | RAG With Persistent Memory | ⏳ |
| 21 | Cache RAG With LangGraph | ⏳ |
| | **Part 3: Evaluation, GraphRAG and project** | |
| 22 | Chatbot And RAG Evaluation | ⏳ |
| 23 | Graph Databases And Cypher With LangChain | ⏳ |
| 24 | Practical GraphDB With LangChain | ⏳ |
| 25 | End-to-End RAG Document Search Project | ⏳ |
| 26 | RolePlay | ⏳ |

---

## 🧠 Notes

## RAG basics (carried over from my first RAG lectures)

### What is RAG?

**In simple words:** an LLM only knows what it learned in training and can't look things up. RAG lets it look things up first:

1. **Retrieve:** find relevant info (documents, a database, web search)
2. **Augment:** add that info to the prompt with the user's question
3. **Generate:** the LLM answers using that info

Without RAG, answers can be **hallucinated** (made up) or **outdated**.

**Examples:** Perplexity (searches the web, answers with sources), Claude Projects (answers from documents you upload).

**How the right info is found (vector search):** split documents into **chunks** → turn each chunk into numbers (**embeddings**) → store them in a **vector database** → at question time, pull out the most similar chunks and give them to the LLM.

**3 core ideas:**
- **External knowledge:** the model uses data it was never trained on
- **Fresh data:** new documents are picked up without retraining the model
- **Grounded answers:** answers come from real context, so less hallucination

**My explanation:** _(to add)_

### RAG vs fine-tuning

**2 principles of RAG:**
1. **Ground answers in facts:** LLMs confidently make things up (e.g. yesterday's news); RAG gives them real facts first.
2. **Add knowledge without retraining:** fine-tuning is slow and expensive; RAG fetches info when needed.

| | Fine-tuning | RAG |
|---|---|---|
| **Where knowledge lives** | Inside the model's weights | In a separate database the model reads from |
| **Updating** | Retrain the model (slow, costly) | Add or delete a document |
| **Removing data** | Almost impossible once trained | Delete it from the database |
| **Accuracy** | Can still hallucinate | More grounded in given context |
| **Explainability** | Black box | Know which document was used (citations) |

**Interview bonus:** not opposites. **Fine-tuning changes how a model behaves** (tone, format, a special task). **RAG changes what it knows** (facts, fresh data). Real systems often use both.

**My explanation:** _(to add)_

### RAG use cases

| Use case | Example |
|---|---|
| **Content creation** | News/blog writing grounded in real sources |
| **Customer feedback analysis** | Store feedback from all channels, ask "what do customers complain about most?" |
| **Market intelligence / research** | Perplexity: reads documents, answers with facts |
| **Personalized recommendations** | Per user group; financial reports grounded in live market data |
| **Chatbots over docs** | "Talk to your documentation": support bots, help desks |

**Link to my project:** market intelligence + finance reports = my **market-news-agent** (fetch real market news, LLM writes a grounded research brief).

**Catch:** grouping users (clustering) is classic ML, not RAG. RAG comes in when the LLM explains or writes the recommendation using retrieved data.

## ❓ Interview questions I should answer after this course
- What is RAG and why use it instead of fine-tuning?
- What is an embedding? How does vector search find "similar" text?
- How do you choose a chunk size? What goes wrong if chunks are too big or too small?
- What is the difference between keyword search, vector search and hybrid search?
- What is reranking and when does it help?
- How do you evaluate a RAG system (retrieval quality vs answer faithfulness)?
