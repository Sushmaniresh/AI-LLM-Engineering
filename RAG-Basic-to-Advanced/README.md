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
| 1 | RAG fundamentals | What RAG is, its architecture, benefits, why we use it | | ⏳ |
| 2 | Large language models | Open vs closed source models, context and context limits, which model to use when | Run an open-source model locally | ⏳ |
| 3 | Vector databases and embeddings | How vector DBs differ from normal DBs; FAISS (local), Pinecone (cloud); Annoy and HNSW, speed vs accuracy | Turn text, images and audio into vectors and visualize them | ⏳ |
| 4 | LangChain | Document loaders, why it's the go-to RAG framework | Split text into chunks | ⏳ |
| 5 | Advanced techniques | Advanced chunking, query expansion, indexing, retrieval, prompt caching (cost and speed) | | ⏳ |
| 6 | Projects: 3 chatbots | Website chatbot with memory, SQL chatbot (can do sums/averages, unlike CSV), multimodal PDF chatbot (text + images) | Build all three; AWS deploy guides | ⏳ |

## 🧩 The 4 parts of a RAG pipeline (from the roadmap)
1. **Documents:** the data we want the model to answer from
2. **LLM:** the model that writes the answer
3. **Vector database + embeddings:** turn text into numbers and find the most relevant pieces
4. **Framework (LangChain):** connects all of the above

---

## 🧠 Notes

### In simple words: what is RAG?
_(write in my own words after the first section)_

## ❓ Interview questions I should answer after this course
- What is RAG and why use it instead of fine-tuning?
- What is an embedding? How does vector search find "similar" text?
- How do you choose a chunk size? What goes wrong if chunks are too big or too small?
- What is the difference between keyword search, vector search and hybrid search?
- What is reranking and when does it help?
- How do you evaluate a RAG system (retrieval quality vs answer faithfulness)?
