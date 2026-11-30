# Basic to Advanced RAG · Notes

> Retrieval Augmented Generation from the ground up: embeddings, chunking, vector databases and retrieval, then advanced techniques to make answers more accurate and grounded.

**Course:** [Basic to Advanced Retrieval Augmented Generation (RAG) Course](https://www.udemy.com/course/basic-to-advanced-retreival-augmented-generation-rag-course/) (Udemy)
**Started:** Nov 30, 2026

## 🎯 Why I'm taking it
RAG depth (embedding models, vectorization, retrieval quality) was a gap in past interviews. Goal: be able to explain every step of a RAG pipeline simply and build one end to end.

## 📋 Progress

✅ done · 🟡 in progress · ⏳ not started

| # | Section | What it covers | Hands-on | Status |
|---|---|---|---|---|
| 0 | Course roadmap | The 6 sections and the 4 parts of a RAG pipeline | | ✅ |
| 1 | RAG fundamentals | What RAG is, its architecture, benefits, why we use it | | 🟡 |
| 2 | Large language models | Open vs closed source models, context and context limits, which model to use when | Run an open-source model locally | ⏳ |
| 3 | Vector databases and embeddings | How vector DBs differ from normal DBs; FAISS (local), Pinecone (cloud); Annoy and HNSW, speed vs accuracy | Turn text, images and audio into vectors and visualize them | ⏳ |
| 4 | LangChain | Document loaders, why it's the go-to RAG framework | Split text into chunks | ⏳ |
| 5 | Advanced techniques | Advanced chunking, query expansion, indexing, retrieval, prompt caching (cost and speed) | | ⏳ |
| 6 | Projects: 3 chatbots | Website chatbot with memory, SQL chatbot (can do sums/averages, unlike CSV), multimodal PDF chatbot (text + images) | Build all three; AWS deploy guides | ⏳ |

### Section 1 lectures (Udemy section 2: RAG fundamentals)

| Lecture | Title | Length | Status |
|---|---|---|---|
| 3 | Section Intro | 1 min | ✅ |
| 4 | Intro to RAG & Core Concepts ([notes](#11-what-is-rag)) | 3 min | ✅ |
| 5 | Principles, Traditional Methods vs RAG ([notes](#12-rag-vs-fine-tuning)) | 4 min | ✅ |
| 6 | Real-world applications and use cases ([notes](#13-rag-use-cases)) | 2 min | ✅ |
| 7 | Understanding Retrieval-Augmented Generation architecture | 4 min | ⏳ |

## 🧩 The 4 parts of a RAG pipeline (from the roadmap)
1. **Documents:** the data we want the model to answer from
2. **LLM:** the model that writes the answer
3. **Vector database + embeddings:** turn text into numbers and find the most relevant pieces
4. **Framework (LangChain):** connects all of the above

---

## 🧠 Notes

### 1.1 What is RAG?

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

### 1.2 RAG vs fine-tuning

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

### 1.3 RAG use cases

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
