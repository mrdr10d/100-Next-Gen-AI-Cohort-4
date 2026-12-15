# Assignment 3: RAG, Machine Learning Knowledge Assistant

A Retrieval-Augmented Generation system over *Introduction to Machine Learning with Python* (Müller & Guido). It answers ML/DL questions using only passages retrieved from the book, with page citations.

**File:** `RAG_ML_Knowledge_Assistant.ipynb`

**Pipeline:** PDF load → text-quality analysis and cleaning → token-based chunking experiments → Gemini embeddings → FAISS vector store → top-k retrieval (k = 3, 5, 7 experiment) → grounded prompt → Gemini answer + sources → Q&A function, interactive loop and Gradio app.

**To run (Google Colab recommended)**
1. Upload the notebook to Colab and upload `intro-to-ml-book.pdf` to the session files. *(The book is not committed to this repository for copyright reasons.)*
2. Runtime → Run all. Enter a Gemini API key when prompted (free from Google AI Studio). The key is never written to the notebook.

**Highlights:** hit-rate experiment to choose chunk size and k; rate-limit-safe embedding batches; fixed refusal sentence for out-of-scope questions; automatic check that cited pages were actually retrieved.
