# DocTalk — PDF Q&A Bot with Page Citations

An end-to-end Retrieval-Augmented Generation (RAG) chatbot that lets users upload a PDF document, ask questions, get grounded answers with source page citations, and interact through a Gradio web UI.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Sundas-hafeez/doc-talk-rag-project/blob/main/DocTalk_rag_bot_project.ipynb)

## Demo
![DocTalk Demo](Screenshot_20261215-155253.png)


## Features
- **PDF Text Extraction & Chunking:** Extracts text per page using `pypdf` and splits it into overlapping chunks while preserving page metadata.
- **Semantic Retrieval:** Generates embeddings with `sentence-transformers` (`all-MiniLM-L6-v2`) and ranks top matching chunks via cosine similarity.
- **Grounded Answers + Citations:** Uses Gemini (`gemini-3.5-flash-lite`) via `google-genai` to answer strictly from retrieved context and cite source page numbers.
- **Interactive UI:** Built with Gradio for file upload, question input, and instant answers.

## Tech Stack
- Python, Google Colab
- `pypdf`, `sentence-transformers`, `scikit-learn`, `numpy`
- `google-genai` (`gemini-3.5-flash-lite`)
- `gradio`

## Setup & Usage
1. Open the notebook in Google Colab and add `GEMINI_API_KEY` in **Colab Secrets** (with Notebook access enabled).
2.   Run all cells in `DocTalk_rag_bot_project.ipynb` (Runtime → Run all).
3. Launch the Gradio interface, upload a PDF (e.g., `generative_ai_notes.pdf`), and ask a question.
   
## Limitations
- Scanned PDFs (image-only) are not supported, since text is extracted with pypdf.
- The Gradio share link is temporary and expires after about a week.
- The PDF is re-processed on every question, so large PDFs will be slower.
- No chat history; each question is answered independently.

## Security Note
Never hardcode API keys in code or commit secrets to Git. Load keys via Colab Secrets (`userdata.get`) or environment variables (`os.environ.get`).
