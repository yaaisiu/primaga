# Primaga - Hybrid Personal Photo Gallery

Primaga is a secure, self-hosted system to manage personal photos with a unique **"Privacy-First Triage"** workflow.

## Project Vision
- **Privacy-First:** Photos are manually classified by the user before any AI processing occurs.
- **Hybrid Inference:** Public photos are processed by high-fidelity cloud VLMs, while private photos stay entirely on your local hardware using open VLMs (Qwen3-VL).
- **Secure Search:** Local semantic search using CLIP/SigLIP embeddings.

## Documentation
- [Project Design Document](docs/project-design-document.md)

## Tech Stack
- **Frontend:** React (Vite + Tailwind)
- **Backend:** FastAPI
- **Database:** PostgreSQL + pgvector
- **Local AI:** Qwen3-VL (Dockerized)
- **Cloud AI:** OpenAI GPT-4o/5
