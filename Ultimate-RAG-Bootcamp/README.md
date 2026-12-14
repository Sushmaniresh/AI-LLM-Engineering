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
| 2 | Introduction To RAG ([notes](#section-2-introduction-to-rag)) | ✅ |
| 3 | Core Components In RAG ([notes](#section-3-core-components-in-rag)) | ✅ |
| 4 | VS Code And Anaconda Installation | ✅ |
| 5 | Data Ingestion And Data Parsing Techniques ([notes](#section-5-data-ingestion-and-data-parsing-techniques) · [cheatsheet](cheatsheets/01-data-ingestion-and-parsing.md)) | ✅ |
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

## Section 3: Core Components in RAG

Every RAG pipeline has **3 phases**. Section 2 gave the overview; this section zooms into what happens inside each one.

| Phase | When it runs | Input → Output |
|---|---|---|
| 1. Document ingestion & preprocessing | Once, ahead of time (and again when data changes) | Raw documents → vectors in a vector DB |
| 2. Query processing | Every question | User question → relevant chunks + metadata |
| 3. Generation | Every question | Question + chunks → final answer |

### 3.1 Document ingestion & preprocessing

**In simple words:** get all your documents into the vector database in a form that's easy to search.

**Steps:**
1. **Load** data from many sources: PDFs, Word docs, CSVs, websites, databases, images
2. **Split** each document into smaller **chunks** with a text splitter (document splitter)
3. **Embed** each chunk: an **embedding model** turns text into a vector, a list of numbers like `[0.6, 0.5, 0.4, 0.1, 0.7, ...]`
4. **Store** the vectors (plus the original text and metadata) in a **vector database**

**Why split into chunks?**
- Every LLM has a **context window limit**. You can't paste a 1,000-page book into every prompt.
- Smaller chunks make retrieval **more precise**: you send the LLM only the few paragraphs that answer the question, not the whole document.
- Cheaper and faster: fewer tokens per call.

> My note: the trade-off is chunk size. Too small and a chunk loses its meaning (half a sentence); too big and it mixes topics, so similarity search gets fuzzy. Section 8 covers chunking strategies.

**Embedding models** (covered in Section 6):
- Paid: OpenAI embeddings
- Open source: Hugging Face models (e.g. sentence-transformers)

**Vector databases** (covered in Section 7): FAISS, Chroma DB, Pinecone, DataStax Astra DB.
A vector database stores vectors and can quickly find the ones **closest** to a given vector.

### 3.2 Query processing

**In simple words:** turn the question into a vector, then find the chunks whose vectors are closest to it.

**Steps:**
1. Take the user's question, e.g. *"What is RAG?"*
2. **Embed the question** with the **same embedding model** used during ingestion (different models = vectors in different "spaces" that can't be compared)
3. **Similarity search** in the vector DB to find the most relevant chunks (top-k)
4. Get back the **retrieved results**: chunk 1, chunk 2, chunk 3...
5. **Augment:** combine the original question + retrieved chunks + **metadata** (source, date, page) into one prompt

**How "closest" is measured:**

| Measure | Idea | Closer means |
|---|---|---|
| **Cosine similarity** | Angle between two vectors (direction, not length) | Higher score (max 1) |
| **Euclidean distance** | Straight-line distance between two points | Smaller distance |

> My note: cosine similarity is the most common default for text, because it compares *meaning direction* and ignores vector length. If vectors are normalized (length 1), cosine and Euclidean give the same ranking.

### 3.3 Generation

**In simple words:** the LLM reads the question plus the retrieved chunks and writes a human-sounding answer.

- Input: **original query + augmented context**
- LLM options: OpenAI, Llama via Groq (fast open-source models), Google Gemini, and others
- Output: a summarized, conversational answer, grounded in your documents

**Full flow in one line:**
`documents → chunks → embeddings → vector DB` ... then per question: `question → embedding → similarity search → top-k chunks + metadata → LLM → answer`

### 🎤 Interview questions (Section 3)

**Q: Walk me through the components of a RAG pipeline.**
Ingestion: load documents, split into chunks, embed each chunk, store in a vector DB. Query: embed the question with the same model, run similarity search, get the top-k chunks. Generation: put the question and chunks (with metadata) into the prompt and let the LLM answer from them.

**Q: Why do we chunk documents?**
LLMs have a context window limit, and smaller chunks make retrieval more precise and cheaper. Chunk size is a trade-off between keeping enough meaning and staying focused on one topic.

**Q: Why must the query use the same embedding model as the documents?**
Each model maps text into its own vector space. Vectors from two different models aren't comparable, so similarity search would return garbage.

**Q: Cosine similarity vs Euclidean distance?**
Cosine compares direction (meaning) and ignores length; Euclidean measures straight-line distance. For normalized vectors they rank results the same way. Cosine is the usual default for text.

**Q: Where does metadata help?**
It tells the LLM where a chunk came from (source, date, page), so answers are more accurate and can cite sources. It also allows filtering, e.g. only search 2024 documents.


## Section 5: Data Ingestion and Data Parsing Techniques

**In simple words:** before RAG can search anything, every source (text, PDF, Word, CSV, Excel, JSON, SQL) has to become the same thing: a list of LangChain `Document` objects, split into chunks. This section is about getting from "messy file" to "clean chunks with good metadata".

> Deeper notes, 2026 import fixes and production tools are in the [cheatsheet](cheatsheets/01-data-ingestion-and-parsing.md). Notebooks: `0-DataIngestParsing/1-6`.

### 5.1 The `Document` object

Every loader returns a list of these:

```python
from langchain_core.documents import Document

doc = Document(
    page_content="The text that gets embedded and searched.",
    metadata={"source": "example.txt", "page": 1, "author": "...", "date_created": "2024-01-01"},
)
```

| Field | What it holds | Why it matters |
|---|---|---|
| `page_content` | The text | This is what gets embedded |
| `metadata` | A dict: source, page, date, type... | Citing sources, filtering ("only 2024 docs"), debugging bad answers |

### 5.2 Text files and splitting

| Loader | Use |
|---|---|
| `TextLoader(path, encoding="utf-8")` | One `.txt` file → one Document |
| `DirectoryLoader(dir, glob="**/*.txt", loader_cls=TextLoader)` | A whole folder at once |

**Three splitters:**

| Splitter | How it splits | Good for | Watch out |
|---|---|---|---|
| `CharacterTextSplitter` | On one separator (e.g. `"\n"`), then by size | Text with clear delimiters | Can break mid-sentence; a piece longer than `chunk_size` stays too big |
| `RecursiveCharacterTextSplitter` | Tries separators in order (`"\n\n"`, `"\n"`, `" "`, `""`) until pieces fit | **The default choice** for most text | Size is in characters, not tokens |
| `TokenTextSplitter` | By model tokens | Matching a model's token limit exactly | Ignores sentence boundaries |

- `chunk_size`: max size of one chunk
- `chunk_overlap`: how much the end of one chunk repeats at the start of the next, so a sentence cut at the boundary still appears whole in one chunk (typically ~10-20% of `chunk_size`)

### 5.3 PDFs

| Loader | Notes |
|---|---|
| `PyPDFLoader` | Simple and reliable, **one Document per page** with page numbers in metadata |
| `PyMuPDFLoader` | Faster, more metadata (author, creation date...) |

**Why PDFs are hard:** text is stored as positioned glyphs, not paragraphs. Common problems: ligatures (`ﬁ` instead of `fi`), extra spaces and blank lines, headers/footers repeated on every page, tables flattened into a jumble, scanned pages with no text at all (need OCR).

**The course's fix (`SmartPDFProcessor`):** load per page → clean the text (collapse whitespace, fix ligatures like `ﬁ`) → skip near-empty pages (under 50 characters) → split with `RecursiveCharacterTextSplitter` → add metadata (page, total pages, character count, chunk method).

### 5.4 Word documents

| Loader | Output |
|---|---|
| `Docx2txtLoader` | Whole file as one Document of plain text |
| `UnstructuredWordDocumentLoader(mode="elements")` | One Document **per element** (Title, NarrativeText, ListItem...) with the element type in metadata, so structure is kept |

### 5.5 CSV and Excel (structured data)

| Approach | How | Trade-off |
|---|---|---|
| `CSVLoader` | **One row = one Document**, as `column: value` lines | Simple and good for record lookups, but loses table-level context |
| Custom (pandas) | One Document per row with labelled fields ("Name: Laptop, Price: $999.99...") plus rich metadata (row index, product, category, price) | More work, but the metadata lets you filter (e.g. only Electronics) |
| Excel with pandas | Read every sheet, one Document per sheet with `sheet_name` in metadata | Keeps which sheet a row came from |
| `UnstructuredExcelLoader(mode="elements")` | Sheets as elements, tables also as HTML in metadata | Less control over format |

### 5.6 JSON

- `JSONLoader(file_path, jq_schema=".employees[]", text_content=False)`: **`jq_schema` is a path** that picks which part of the JSON becomes Documents (here, one per employee). `text_content=False` keeps each employee as a full JSON object instead of requiring a plain string.
- `.jsonl` (JSON Lines): one record per line, so set `json_lines=True`.
- **Custom processing** for nested data: walk the structure and write one readable text block per entity (e.g. an employee with their skills and projects), with IDs and type in metadata. Embedding raw JSON with braces and quotes works poorly.

### 5.7 SQL databases

- `SQLDatabase.from_uri("sqlite:///company.db")` lets you inspect the DB: `get_usable_table_names()`, `get_table_info()` (schema DDL).
- **Custom SQL → Documents:** one Document per table (schema + sample rows), plus Documents for **relationships** from JOINs (e.g. an employee's name and role with the project they lead and its status). Rows become sentences so the embedding captures meaning.

> My note: for exact questions ("total budget by department") RAG over rows is the wrong tool. Text-to-SQL (the LLM writes a query) is better. Row-to-text RAG fits fuzzy questions like "who works on data projects?".

### 🎤 Interview questions (Section 5)

**Q: What does a loader return?**
A list of `Document` objects, each with `page_content` (the text to embed) and `metadata` (source, page and so on). Every source type ends up in this same shape.

**Q: Which text splitter would you use by default and why?**
`RecursiveCharacterTextSplitter`. It tries paragraph, then line, then word breaks, so chunks stay as natural as possible while respecting the size limit.

**Q: What is `chunk_overlap` for?**
So text cut at a chunk boundary still appears complete in at least one chunk. Too little loses context at the edges; too much duplicates content and costs more.

**Q: What can go wrong with PDF parsing?**
Ligatures and broken words, repeated headers and footers, flattened tables, multi-column order mixed up, and scanned pages with no text (need OCR). Clean the text before chunking and keep the page number in metadata.

**Q: How would you ingest a CSV for RAG?**
Turn each row into readable text with the column names, and keep row index, source and key fields in metadata for filtering. For exact aggregations, use SQL instead of RAG.

**Q: How do you load only part of a JSON file?**
`JSONLoader` with a `jq_schema` path such as `.employees[]`, and `json_lines=True` for `.jsonl`. For deeply nested data, write a custom function that flattens each entity into readable text.
