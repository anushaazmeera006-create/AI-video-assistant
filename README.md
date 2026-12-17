# AI Video Assistant

**Author:** Anusha Azmeera ([anushaazmeera006-create](https://github.com/anushaazmeera006-create))

An end-to-end AI Meeting & Video Intelligence application that transcribes YouTube videos or local audio/video files, generates structured summaries and insights, and lets you chat with the transcript via a local RAG pipeline.

## Features
- **Audio Ingestion:** Downloads audio from YouTube URLs (`yt-dlp`) or converts local audio/video files (`pydub` + `FFmpeg`) to 16 kHz mono WAV and splits them into 10-minute chunks.
- **Dual-Engine Transcription:**
  - **English:** Local OpenAI Whisper (`small` model by default).
  - **Hinglish → English:** Sarvam AI Speech-to-Text Translate API (`saaras:v2.5`) with automatic 25-second audio slicing.
- **LLM Analysis (Mistral AI + LangChain LCEL):**
  - Concise session title generation (≤ 8 words)
  - Map-reduce bullet-point summarization (3,000-char chunks, 200-char overlap)
  - Structured extraction of **Action Items**, **Key Decisions**, and **Open Questions**
- **RAG Q&A Chat:** Indexes transcript chunks (`chunk_size=500`, `chunk_overlap=50`) into a local **ChromaDB** vector store using `all-MiniLM-L6-v2` HuggingFace embeddings (`k=4` similarity search).
- **UI & CLI:** Interactive dark-themed **Streamlit** web UI (`app.py`) and interactive **CLI** (`main.py`).

## Setup & Run

1. **Create a virtual environment & install dependencies** (Python 3.12 recommended; FFmpeg required on `PATH`):
   ```bash
   python -m venv .venv
   .venv\Scripts\activate
   pip install -r Requirements.txt
   ```

2. **Configure `.env`** in the project root:
   ```env
   MISTRAL_API_KEY=your_mistral_api_key
   SARVAM_API_KEY=your_sarvam_api_key   # Required only for Hinglish transcription
   ```

3. **Run the Streamlit Web App:**
   ```bash
   streamlit run app.py
   ```
   Or run the CLI:
   ```bash
   python main.py
   ```
