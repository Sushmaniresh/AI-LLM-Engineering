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
| 1 | Introduction | ✅ |
| 2 | Introduction To RAG ([notes](#section-2-introduction-to-rag)) | 🟡 |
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

## Section 2: Introduction to RAG

### 2.1 What is RAG?

**In simple words:** a normal LLM is like a student in a **closed-book exam**: it can only use what it memorized during training. A RAG system is a student in an **open-book exam**: it looks up the right pages first, then answers.

**The problem:** an LLM only knows its training data, up to a cutoff date (say July 2023). Two kinds of questions it can't answer alone:

| Question | Why the LLM fails | Fix |
|---|---|---|
| "What's today's AI news?" | Happened after the cutoff | Give it a **web search tool**: the LLM calls the API, gets results, answers |
| "What's the latest leave policy at my company?" | Private data, never in training | **RAG**: company docs live in a **vector database**; the chatbot retrieves the matching policy text and answers from it |

**R, A, G:**
1. **Retrieval:** find the relevant information (using a vector database and similarity search)
2. **Augmentation:** add that information, plus useful **metadata**, to the prompt
3. **Generation:** the LLM writes the answer from that context

**Why metadata matters:** a chunk that just says "Revenue increased by 10%" is useless on its own. With metadata it becomes useful:
```json
{"text": "Revenue increased by 10%", "source": "Tesla Annual Report 2023", "date": "2023"}
```
Now the LLM knows *whose* revenue and *when*, and can cite the source.

**The full architecture (3 phases):**

```mermaid
flowchart LR
  subgraph A[1. Ingestion: done once, ahead of time]
    D[PDFs, web pages, databases] --> S[Split into chunks] --> E1[Embedding model] --> V[(Vector database<br/>FAISS, Pinecone)]
  end
  subgraph B[2. Query: every question]
    Q[User question] --> E2[Embed the question] --> SS[Similarity search<br/>top-k chunks]
    V --> SS
    SS --> C[Prompt = question + chunks]
  end
  subgraph G[3. Generation]
    C --> L[LLM] --> R[Answer to user]
  end
```

- **Ingestion:** load documents → split into chunks → turn each chunk into a vector (embedding) → store in a vector database
- **Query:** turn the question into a vector with the *same* embedding model → find the closest chunks (cosine similarity / k-nearest neighbours)
- **Generation:** send question + retrieved chunks to the LLM → answer

**Chef analogy:** an LLM is a chef asked for a dish from a country it doesn't know. Without a recipe book it either **guesses (hallucination)** or says "I don't know". With a recipe book (the vector database) it can make the real dish.

**How the "books" get stored:** text (and also images, audio or video) is turned into vectors with an **embedding model**, and those vectors go into the vector database. Searching the database means finding the vectors closest to the question's vector.

**Example: customer support**
- *Without RAG:* "What's your return policy for Black Friday items?" → "Most companies offer 30-day returns..." (generic, useless)
- *With RAG:* searches the company policy docs → "Black Friday items have a 60-day window until Jan 31; electronics 15 days" (specific, cites the policy version)

### 2.2 Why companies use RAG

| Benefit | What it means |
|---|---|
| **Cost** | Cheaper than retraining/fine-tuning a model every time data changes |
| **Accuracy** | Fewer hallucinations, because answers come from real documents |
| **Freshness** | Update the database hourly or daily; no retraining |
| **Compliance** | Answers can cite approved sources, with an audit trail of which document was used |

**Where it's used most:** finance, e-commerce, healthcare, manufacturing, legal and education. The common thread is lots of private documents that change often.

> ⚠️ The slides show big numbers (e.g. "$150M saved", "94% fewer hallucinations", "312% ROI"). I couldn't verify them, so I won't quote them in interviews. The 4 reasons above are what matter.

### 2.3 Prompt engineering vs fine-tuning vs RAG

Three ways to make an LLM work for your use case:

| | Prompt engineering | Fine-tuning | RAG |
|---|---|---|---|
| **Idea** | Teach through **instructions** | Teach through **training** | Teach through **retrieval** |
| **How** | Write clear instructions and examples in the prompt ("Act as a chef...") | Train the base model on your own data; its **weights change** | Store docs in a vector DB, retrieve relevant ones for each question |
| **Model changes?** | No | Yes (new specialized model) | No |
| **Pros** | Free, instant, no expertise, works with any LLM | Deep domain knowledge, consistent style/behaviour | Always up to date, no training, cites sources, works with private data |
| **Cons** | Limited to what the model already knows, inconsistent, token limits, can't add new knowledge | Expensive (GPUs), needs ML expertise, retrain for every update, can forget general knowledge | Needs infrastructure, **bad retrieval = bad answers**, extra latency, context window limits |
| **Best for** | Prototypes, general tasks, small apps | A specific style/tone or domain language, high-volume consistent tasks | Knowledge bases, fast-changing info, support bots, regulated industries |

**How I'd decide:** start with prompt engineering → if the model needs *knowledge* it doesn't have, add RAG → if it needs a *behaviour or style* prompts can't get, fine-tune. They can be combined.
