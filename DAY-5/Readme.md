# Day 5 — ChronoCraft Watch Studio RAG Assistant

A Retrieval-Augmented Generation (RAG) question-answering assistant that extracts text from PDF documents (with OCR fallback), indexes embeddings in FAISS, and generates grounded answers with chunk citations via Groq[cite: 24].

## Pipeline Architecture
`PDF Input` → `PyMuPDF Text Extraction (+ Tesseract OCR fallback)` → `Overlapping Text Chunking (500 chars / 100 overlap)` → `SentenceTransformers Embeddings (all-MiniLM-L6-v2)` → `FAISS Inner-Product Index` → `Top-3 Retrieval` → `Groq LLM (openai/gpt-oss-20b)`[cite: 24]

## Features
- **Embedding Model Comparison:** Compares vector dimensions between `all-MiniLM-L6-v2` (384-dim) and `all-mpnet-base-v2` (768-dim)[cite: 24].
- **Hybrid PDF Extraction:** Uses `pymupdf` (`fitz`) for native text extraction and automatically falls back to `pytesseract` OCR for scanned pages[cite: 24].
- **Vector Search with FAISS:** Normalizes embeddings and performs fast similarity search using `faiss.IndexFlatIP`[cite: 24].
- **Grounded Responses & Anti-Hallucination:** Forces the LLM (`temperature=0`) to answer strictly from retrieved chunks, cite `[Chunk X]` labels, and reply `"The answer is not available in the PDF."` when information is missing[cite: 24].

## Prerequisites & Setup
1. Open the notebook in **Google Colab**[cite: 24].
2. Have a **Groq API Key** ready (entered securely via `getpass` at runtime)[cite: 24].
3. Install Python and system dependencies:
   ```bash
   pip -q install pymupdf sentence-transformers faiss-cpu openai numpy groq pytesseract pillow
   apt-get -qq install -y tesseract-ocr
   ```[cite: 24]

## Usage
1. Run **Section 1 & 2** to install packages and compare embedding models[cite: 24].
2. In **Section 3**, keep `USE_SAMPLE = True` to test with the built-in demonstration PDF, or set `USE_SAMPLE = False` to upload your own watch shop catalog/policy PDF[cite: 24].
3. Run **Sections 4–7** to chunk the text, build the FAISS index, enter your Groq API key, and run automated verification queries[cite: 24].
4. Run **Section 8** to launch the interactive Q&A loop (type `exit` to stop)[cite: 24].