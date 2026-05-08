# Relevance Scoring and Rerankers for Trustworthy AI & EU AI Act

A RAG (Retrieval-Augmented Generation) pipeline that answers questions about the EU AI Act and Trustworthy AI Ethics Guidelines, using Cohere reranking to improve retrieval quality.

## How to run

1. Clone the repo
2. Install dependencies:
   `pip install openai langchain langchain-openai langchain-community chromadb pypdf cohere python-dotenv tiktoken langchain-text-splitters pydub`
3. Install ffmpeg (required for audio chunking):
   `brew install ffmpeg`
4. Create a `.env` file in the project root
5. Add your source files to the project folder: `eu_ai_act.pdf`, `ai_hleg_ethics_guidelines_for_trustworthy_ai-en_*.pdf`, `The_Blueprint_For_Trustworthy_AI.m4a`
6. Open and run `relevance_scoring_rerankers.ipynb` top to bottom

## File map

| File | Description |
|------|-------------|
| `relevance_scoring_rerankers.ipynb` | Main notebook with full pipeline |
| `lab_summary.md` | Summary of when reranking helped and recommendations |
| `podcast_transcript.txt` | Auto-generated transcript from Whisper |
| `chroma_db/` | Local vector store (auto-generated) |
| `.env` | API keys (not committed) |

## Requirements

- Python 3.13.13
- OpenAI API key
- Cohere API key
- ffmpeg