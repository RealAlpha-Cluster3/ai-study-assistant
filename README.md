# AI Study Assistant (RAG + Gemini)

A Retrieval-Augmented Generation (RAG) study assistant built in Google Colab using **LangChain**, **FAISS**, **HuggingFace Embeddings**, **Tesseract OCR**, **Google Gemini**, and **Gradio**. Upload digital or scanned PDF/TXT study notes, index them into a vector store, and ask questions with page-level source citations—or fall back to general LLM knowledge when a topic is outside the document.

---

## What It Does

- **Reads Digital & Scanned Notes:** Extracts text from regular `.pdf` and `.txt` files, and automatically runs **Tesseract OCR** (`pdf2image` + `pytesseract`) when a scanned or handwritten PDF is uploaded.
- **Semantic Search with Citations:** Splits text into overlapping chunks (`800` chars, `120` overlap), indexes them in **FAISS** with `all-MiniLM-L6-v2` embeddings, and cites exact source pages (`_Sources: pages X, Y_`).
- **Out-of-Document Fallback:** If a question is not covered in your uploaded document, it automatically answers using Gemini's general knowledge with a clear note.
- **Automatic Model Failover:** Detects all available Gemini models for your API key at runtime and switches automatically if a model hits a quota limit.
- **Web Interface:** Launches a **Gradio** chat UI with a public shareable link (`share=True`).

---

## Project Report (Evaluation on `GCNN.pdf` — 12 Pages)

Tested on 12 auto-generated study questions and 5 unrelated general-knowledge queries:

| Metric | RAG Pipeline | LLM-Only Baseline |
| :--- | :---: | :---: |
| **Indexing Time** | **12.30 s** | — |
| **Retrieval Hit@4** | **83.3%** | — |
| **Mean Reciprocal Rank (MRR)** | **0.833** | — |
| **Semantic Accuracy (LLM-Judge)** | **83.3%** | 33.3% |
| **Keyword Accuracy** | **41.7%** | 8.3% |
| **Out-of-Document Detection** | **100.0% (5/5)** | — |
| **Avg. Response Time** | **7.70 s** | 12.30 s |

---

## API Key Setup

1. Get a free API key from [Google AI Studio](https://aistudio.google.com/apikey).
2. When you run **Cell 2** in Google Colab, paste your key into the secure prompt (`Enter your Google Gemini API Key:`).

---

## Dependencies

- **System (Colab/Ubuntu):** `tesseract-ocr`, `poppler-utils`
- **Python:** `langchain`, `langchain-community`, `langchain-huggingface`, `langchain-google-genai`, `langchain-text-splitters`, `faiss-cpu`, `pypdf`, `gradio`, `sentence-transformers`, `pdf2image`, `pytesseract`, `google-genai`, `numpy`, `pandas`, `matplotlib`

---

## How to Run (Google Colab)

1. Open `AI_STUDY_ASSIST.ipynb` in [Google Colab](https://colab.research.google.com/).
2. Run **Cell 1** to install all system and Python dependencies.
3. Run **Cell 2** and enter your `GOOGLE_API_KEY` when prompted.
4. Run the `StudyAssistantEngine` and model discovery cells.
5. Run the **Gradio UI cell** (`app.launch(share=True)`) and open the interface or the generated `*.gradio.live` link.
6. Upload a `.pdf` or `.txt` file, click **Index Document**, and start asking questions. *(Optional: upload a PDF to `/content/` and run the last cell to reproduce the evaluation benchmark.)*
7. You can  Upload `GCNN.pdf` (included in this repository) or any `.pdf` / `.txt` study material, click **Index Document**, and start asking questions.
8. *(Optional — Reproduce Benchmark)* Upload `GCNN.pdf` into Google Colab's `/content/` folder and run the final evaluation cell to reproduce the exact metrics above.
