# Real-time Misinformation Profiler
### B.Tech Final Year Project | 4 Credits

A topic-sensitive, explainable AI framework for detecting misinformation on social media in real-time.

## Tech Stack
- Frontend: Next.js, Tailwind CSS, Chart.js, Socket.io-client
- Streamer: Node.js, Express, Socket.io, snoowrap (Reddit API)
- AI Backend: Python, FastAPI, HuggingFace Transformers (DistilBERT, BART)
- Explainability: LIME / SHAP
- Database: MongoDB

## Project Structure
misinformation-profiler/
  frontend/        # Next.js dashboard
  streamer/        # Node.js Reddit ingestion layer
  ai_backend/      # Python FastAPI + Transformer models
  database/        # MongoDB schemas and queries
  docs/            # Architecture and API docs

## GPU Note
Optimized for NVIDIA RTX 2000 with CUDA. DistilBERT inference runs faster with GPU.
