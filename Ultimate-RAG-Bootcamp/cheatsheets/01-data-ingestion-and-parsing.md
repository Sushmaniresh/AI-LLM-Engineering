# Cheatsheet: Data Ingestion & Parsing for RAG (2026)

> Course basics (Section 5, Krish Naik) **plus** what production teams use now.
> Last updated: Dec 9, 2026.

---

## 1. The one idea

Every source becomes the same thing:

```python
Document(page_content="the text", metadata={"source": "...", "page": 3, ...})
```

After that, chunking, embedding and the vector DB don't care where the data came from.

**Pipeline:** `load → parse/clean → chunk → (add context + metadata) → embed → store → keep in sync`

**Rule of thumb:** bad parsing = bad chunks = bad retrieval = bad answers. Parsing quality is the #1 lever, before you touch embeddings or prompts.

---

## 2. Course loaders (what Section 5 teaches)

| Source | Course loader | What it gives you | Watch out |
|---|---|---|---|
| `.txt` | `TextLoader` | 1 file → 1 Document, metadata = `source` only | pass `encoding="utf-8"` |
| Folder | `DirectoryLoader(glob="**/*.txt", loader_cls=TextLoader)` | many files at once | Office lock files like `~$file.docx` break it |
| PDF | `PyPDFLoader` / `PyMuPDFLoader` | 1 Document **per page**, metadata has `page` | loses tables, layout, reading order; scanned PDFs = empty text |
| Word | `Docx2txtLoader` (plain text) / `UnstructuredWordDocumentLoader(mode="elements")` (titles, lists, tables as separate elements) | | `unstructured` is heavy (needs spaCy model) |
| CSV | `CSVLoader` | 1 Document **per row** | good for row lookups, bad for "totals across rows" questions |
| Excel | pandas → custom Documents / `UnstructuredExcelLoader` | per sheet or per element | needs `openpyxl` |
| JSON | `JSONLoader(jq_schema=".items[]")` | pick which part of the JSON becomes text | needs `jq`; flatten nested JSON yourself |
| SQL DB | `SQLDatabaseLoader` / custom query → Documents | rows or table summaries | turn rows into readable sentences, keep table/row IDs in metadata |

### ⚠️ 2026 import fixes (LangChain 1.x)

| Old (course videos, v0.3) | New |
|---|---|
| `from langchain.text_splitter import ...` | `from langchain_text_splitters import ...` |
| `from langchain.document_loaders import ...` | `from langchain_community.document_loaders import ...` |

**Big change:** `langchain-community` is being **sunset** (you'll see a DeprecationWarning). LangChain's docs say to avoid its PDF loaders for new work and use **partner packages** instead: `langchain-docling`, `langchain-pymupdf4llm`, `langchain-unstructured`. Simple loaders (txt, pypdf, docx2txt) are thin wrappers, so many teams just read the file directly and build `Document`s themselves.

---

## 3. What production uses for parsing now

**Shift since 2024:** from "extract raw text" to **layout-aware parsing → Markdown/JSON** that keeps headings, tables, reading order. Markdown is the common output because headings give natural chunk boundaries and LLMs read it well.

| Tool | Type | Best for | Trade-off |
|---|---|---|---|
| **Docling** (IBM, open source) | self-hosted, CPU ok | the default safe pick: layout, tables, reading order, OCR; exports Markdown / JSON | weaker on hard scanned pages |
| **MinerU** | self-hosted, wants GPU | scientific/technical PDFs, formulas, tables | check license before commercial use |
| **Marker** (Datalab) | self-hosted, fast on GPU | scanned/hard pages, PDF → Markdown | model weights restricted above a revenue/funding threshold |
| **PyMuPDF4LLM** | lightweight library | fast PDF → Markdown for born-digital PDFs | no heavy OCR / layout models |
| **Unstructured** | open source + API | widest format support and connectors (Word, Excel, email, HTML...) | parsing accuracy is not the best |
| **LlamaParse** (LlamaIndex) | managed API | messy docs when you can send data out | data goes to their cloud |
| Cloud OCR: **AWS Textract, Azure Document Intelligence, Google Document AI** | managed | forms, invoices, scans, enterprise compliance | cost per page, vendor lock-in |
| **Vision LLMs** (Gemini, Claude, GPT reading page images) | API | charts, complex layouts, "describe this table" | slower and pricier at scale; can hallucinate |

**How to choose (simple):**
1. Born-digital PDFs, no GPU, data must stay local → **Docling** or **PyMuPDF4LLM**
2. Scans / formulas, have a GPU, license fits → **MinerU** or **Marker**
3. Can send data out, need best quality fast → **LlamaParse** or a cloud OCR
4. Many file types and connectors → **Unstructured**
5. **Always run a bake-off on 20-50 of YOUR documents.** Vendor benchmarks are written by vendors.

**What "good parsing" checks for:** tables kept as tables (not word soup), multi-column reading order correct, running headers/footers and page numbers removed, tables spanning 2 pages kept together, images/charts captioned or flagged.

### Vision-based retrieval (ColPali family)
- Skip text extraction: embed **page images** directly and search them (late interaction, like ColBERT).
- Strong on clean, visual documents (slides, charts).
- **Costs more storage** (many vectors per page). A 2025 study found OCR pipelines generalize better to messy or unseen documents.
- Emerging middle ground: index page images **plus** generated text descriptions.

---

## 4. Chunking (what production does)

| Strategy | Idea | When |
|---|---|---|
| `RecursiveCharacterTextSplitter` | split on `\n\n` → `\n` → `.` → space until size fits | **default baseline** |
| **Structure-aware** (`MarkdownHeaderTextSplitter`, Docling `HybridChunker`) | split on headings/sections, keep tables whole, heading path goes into metadata | **first choice for real documents** |
| `TokenTextSplitter` | size in tokens, not characters | when you must match a model's token limits exactly |
| Semantic chunking | split where meaning changes (embedding similarity) | topic-mixed text; set a minimum size or you get tiny fragments |
| Parent-child (small-to-big) | search small chunks, send the bigger parent section to the LLM | precise search + enough context |

- **Chunk overlap** (e.g. 10-20%) keeps an idea from being cut in half at a boundary. You saw this in the course: the end of one chunk repeats at the start of the next.
- There is **no universal best size**. Start around 300-800 tokens and measure retrieval on your own questions.

### Contextual Retrieval (Anthropic, 2024; widely adopted)
- Problem: a chunk like "Revenue grew 3%" has lost *whose* revenue and *when*.
- Fix: an LLM writes a 50-100 token context for each chunk ("This is from ACME's Q2 2023 10-K, revenue section") and you **prepend it before embedding and before the BM25 index**.
- Anthropic's own eval: contextual embeddings cut top-20 retrieval failures 35%, contextual embeddings + contextual BM25 cut them 49%, and adding a reranker up to 67%.
- Cost: one LLM call per chunk at ingestion time. Prompt caching makes it much cheaper.

---

## 5. Metadata (cheap, high value)

Always store: `source`, `page`, `section/heading path`, `doc_type`, `date / version`, `chunk_id`, `content hash`.
Plus access info (`tenant`, `allowed_roles`) if different users can see different documents.

Used for: **filtering** ("only 2024 filings"), **citations**, **permissions**, **debugging** bad answers.

---

## 6. Keeping the index in sync (incremental ingestion)

Don't re-embed everything on every run.

- Hash each document/chunk; only re-embed what changed; delete chunks whose source was removed.
- LangChain has this built in: the **indexing API** + a **RecordManager** (stores hash, write time, source id).

```python
from langchain_core.indexing import index, InMemoryRecordManager

record_manager = InMemoryRecordManager(namespace="my_docs")  # use a SQL-backed one in prod
record_manager.create_schema()

index(docs, record_manager, vector_store,
      cleanup="incremental",      # or "full" / "scoped_full"
      source_id_key="source")     # which metadata field identifies the source
```
- `incremental`: skips unchanged docs, replaces changed ones for sources seen in this run.
- `full`: also deletes docs whose source no longer exists (pass the whole corpus).
- If you **change the embedding model**, re-embed into a **new** index (old and new vectors can't be compared).

---

## 7. Production checklist

- [ ] Parse to Markdown/JSON with a layout-aware parser; spot-check tables
- [ ] Clean: remove headers/footers, page numbers, boilerplate, broken hyphenation
- [ ] **Deduplicate** before indexing (exact hash + near-duplicates)
- [ ] **Redact PII** before embedding if needed
- [ ] Structure-aware chunks + overlap; consider contextual retrieval
- [ ] Rich metadata (source, page, section, date, permissions)
- [ ] Incremental sync with hashes; handle deletes
- [ ] Log parse failures (empty pages, OCR errors) instead of failing silently
- [ ] Evaluate retrieval (recall@k on a small question set) every time parsing or chunking changes

---

## 8. Interview questions

**Q: Why does parsing quality matter so much in RAG?**
Retrieval can only find what parsing produced. If tables become word soup or columns get mixed, the right chunk never exists, and no embedding model or prompt can fix that.

**Q: PyPDFLoader vs a layout-aware parser like Docling?**
PyPDF extracts raw text per page: fast, but loses tables, reading order and structure, and returns nothing for scans. Docling understands layout, keeps tables and headings, can OCR, and outputs Markdown that chunks cleanly by section.

**Q: How do you choose a chunk size?**
No universal answer. Start with structure-aware chunks of a few hundred tokens with some overlap, then measure recall on real questions and adjust.

**Q: What is contextual retrieval?**
Before embedding, an LLM adds a short description of where each chunk sits in its document, so chunks keep their meaning. It's applied to both the embeddings and the BM25 index. It costs one LLM call per chunk at ingestion.

**Q: How do you keep a vector store up to date?**
Hash documents, re-embed only changed ones, delete removed sources, and track it all in a record manager (LangChain's indexing API does this). Re-index from scratch only when the embedding model changes.

**Q: OCR-based vs vision-based (ColPali) retrieval?**
ColPali embeds page images directly, so it's great for visual, clean documents. But it needs much more storage, and OCR/text pipelines generalized better to messy documents in a 2025 study. Many teams use text parsing plus image descriptions.

---

## 9. Resources

**Official docs**
- [LangChain: document loader integrations](https://docs.langchain.com/oss/python/integrations/document_loaders) (see the sunset note and partner packages)
- [LangChain: Docling loader](https://docs.langchain.com/oss/python/integrations/document_loaders/docling) · [docling-langchain on GitHub](https://github.com/docling-project/docling-langchain) · [Docling RAG + LangChain example](https://docling-project.github.io/docling/examples/rag_langchain)
- [Docling: chunking concepts (HybridChunker)](https://docling-project.github.io/docling//concepts/chunking/)
- [LangChain indexing API reference](https://reference.langchain.com/python/langchain-core/indexing/api) · [How-to: keep a vector store in sync](https://python.langchain.com/docs/how_to/indexing)

**Must-read**
- [Anthropic: Contextual Retrieval](https://www.anthropic.com/engineering/contextual-retrieval) · [Claude cookbook: contextual embeddings](https://platform.claude.com/cookbook/capabilities-contextual-embeddings-guide)

**Parser comparisons (many are vendor-written, so verify on your own docs)**
- [Independent test: 7 PDF tools on page 300 of a manual](https://2muchcoffee.com/blog/pdf-parsing-for-rag/)
- [Best PDF parsers for RAG 2026: open source vs managed](https://devtoollab.com/blog/best-pdf-parsers-for-rag)
- [MinerU vs Docling vs Marker](https://builderai.tools/blog/pdf-parsing-for-rag-mineru-docling-marker-compared)
- [Best document parsers for RAG 2026 (agentscamp)](https://agentscamp.com/guides/comparisons/best-document-parsers-for-rag-2026)
- [LlamaIndex: best AI PDF parsers 2026](https://www.llamaindex.ai/insights/best-ai-pdf-parsers) (vendor)

**Chunking & pipelines**
- [Chunking strategies: trade-offs (Atlan)](https://atlan.com/know/chunking-strategies-rag/)
- [Best chunking strategies 2026 (fast.io)](https://fast.io/resources/best-chunking-strategies-for-rag/)
- [Unstructured: RAG pipeline best practices](https://unstructured.io/insights/rag-pipeline-best-practices-enterprise) (vendor)

**Vision-based retrieval**
- [Lost in OCR Translation? Vision vs OCR for document retrieval (arXiv 2025)](https://arxiv.org/abs/2505.05666)
- [VisionRAG: pyramid indexing (arXiv 2025)](https://arxiv.org/html/2511.21121v2)

---

## 10. Try it on my SEC filings project
- Parse one 10-K with **PyPDFLoader vs Docling**, compare a table page side by side.
- Chunk with `MarkdownHeaderTextSplitter` (Item 1, Item 7 MD&A, Item 8 financials as sections).
- Metadata: `ticker, company, fiscal_year, filing_type, item, page`.
- Add contextual retrieval later and measure recall@k before/after.
