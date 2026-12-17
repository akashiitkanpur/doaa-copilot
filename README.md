# DOAA Copilot: an AI assistant for IIT Kanpur academics

**Akash Kumar · IIT Kanpur (2026)**

DOAA Copilot answers students' academic questions, such as deadlines, rules and procedures, from the
official pages and PDFs of the **Office of the Dean of Academic Affairs (DOAA), IIT Kanpur**. It is a
retrieval-augmented generation (RAG) system with a LangGraph agent on top, built over three versions.

All three versions are Google Colab notebooks with an explanation above every step.

| Notebook | Version | What it is |
|---|---|---|
| [`DOAA_RAG_Agent.ipynb`](DOAA_RAG_Agent.ipynb) | v1 | The original CS781 assignment: RAG from scratch and a LangGraph agent |
| [`DOAA_Copilot_v2.ipynb`](DOAA_Copilot_v2.ipynb) | v2 | A cleaner rewrite as a real assistant, with a fixed test set |
| [`DOAA_Copilot_v3.ipynb`](DOAA_Copilot_v3.ipynb) | v3 | Better PDF reading (tables, OCR), crawl checks and an LLM judge |

## How it works

1. **Crawl:** a breadth-first crawler collects DOAA web pages and PDFs. PDFs are read page by page,
   and each source is tagged with the year it mentions.
2. **Clean and chunk:** repeated sidebar and notice text and duplicate documents are removed, then
   every document is cut into overlapping chunks.
3. **Index:** each chunk is embedded with `BAAI/bge-base-en-v1.5` into a FAISS index, and a BM25
   keyword index is built alongside it.
4. **Search:** meaning search (FAISS) and keyword search (BM25) are combined with Reciprocal Rank
   Fusion. Acronyms such as CPI and SOTA are expanded, the LLM writes extra phrasings of the question,
   and a cross-encoder reranks the results.
5. **Agent (LangGraph):** *understand* → *use a tool* → *write the answer* → *check it against the
   sources* → *fix it once if needed*. Tools: DOAA document search and an SPI/CPI calculator. The agent
   remembers the conversation for follow-up questions.
6. **Answer:** with numbered, cited sources.

## Versions

- **v1:** RAG from scratch with Qwen 0.5B and hybrid search; a LangGraph agent with tools, memory and
  an MCP server. Its LLM judge agreed with human scores on only 1 of 15 answers.
- **v2:**
  - choice of LLM: Gemini, Groq or Claude through an API, or Qwen running locally
  - a proper crawler that reads PDFs page by page and records each source's year
  - acronym expansion before search
  - two new agent nodes, one that checks the answer against the sources and one that fixes it
  - a fixed 40-question test set saved to CSV for manual scoring (no LLM judge)
- **v3:**
  - PDF tables read row by row, and OCR for scanned pages
  - a check that key files were crawled
  - a Gemini judge that uses reference answers
  - a v3 vs v2 comparison

The last v3 index held about **874 documents and 23,305 chunks**.

## Running it

1. Open a notebook in Google Colab (a T4 GPU runtime is enough).
2. For an API model, add your key in Colab **Secrets** (for example `GEMINI_API_KEY`) and turn on
   notebook access. Keys are read with `userdata.get(...)` and are never stored in the notebook.
3. Optional: set `SAVE_TO_DRIVE = True` to keep the crawl and index on Google Drive between sessions.
4. Run the cells in order.

## Notes

The assistant answers only from DOAA's public documents, and it can still make mistakes. Always check
important dates and rules against the official DOAA website.
