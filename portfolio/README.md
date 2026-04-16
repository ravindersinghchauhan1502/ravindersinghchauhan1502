<div align="center">
  <img src="../assets/profile-banner.svg" alt="Ravinder Singh Chauhan portfolio banner" width="100%" />
</div>

# AI Portfolio Showcase

This space is the deeper layer behind the public GitHub profile. The goal is to make project depth visible through architecture, workflow clarity, and outcome-focused storytelling rather than just a list of technologies.

## Brand Direction

- Futuristic, high-signal, AI-first
- Strong emphasis on systems thinking over generic portfolio language
- Designed for recruiters, engineering teams, and AI product builders who want to understand how projects actually work

## Featured Work

### TU Subjects RAG Agent

An academic AI assistant that answers course-specific questions using real lecture material, not broad unsupported model memory. It is built to show how retrieval, OCR, embeddings, vector search, and streaming generation work together inside a portfolio-grade product.

**Problem**

Students often need answers grounded in course slides and PDFs, but generic chatbots respond without course-specific context.

**Solution**

Build a subject-based RAG assistant that ingests university materials, retrieves the most relevant chunks for a chosen course, and responds with grounded answers in a chat interface.

**System Highlights**

- Course-aware retrieval flow instead of broad unscoped search
- PDF-to-image and OCR support for less machine-readable material
- pgvector-backed semantic search with Supabase
- Streaming answer generation for a polished assistant experience
- Full-stack implementation with modern TypeScript tooling

**Architecture**

```mermaid
flowchart LR
    A["Course PDFs / Slides"] --> B["Ingestion Pipeline"]
    B --> C["OCR + Chunking"]
    C --> D["OpenAI Embeddings"]
    D --> E["Supabase pgvector"]
    U["Student Query"] --> F["Next.js Chat UI"]
    F --> G["Retriever Tool"]
    G --> E
    E --> H["Relevant Chunks"]
    H --> I["OpenAI Response Generation"]
    I --> J["Streaming Grounded Answer"]
```

**Portfolio Value**

- Demonstrates practical RAG architecture
- Shows end-to-end product thinking, not just model calls
- Creates a strong story for AI engineering, applied ML, and full-stack GenAI roles

---

### DataForge - AI-Powered Data Science Pipeline

DataForge is designed as an interactive data science workflow where users do more than click "generate." They move through messy-data creation, cleaning, analysis, and evaluation in one AI-assisted pipeline.

**Problem**

Most learning projects stop at toy datasets or static notebooks, which hides the real challenge of working with noisy, incomplete, inconsistent data.

**Solution**

Generate realistic dirty datasets from natural-language scenarios, let users clean and analyze them, then provide AI-based scoring and written feedback on the resulting work.

**5-Step Experience**

1. Describe a scenario in natural language
2. Generate a realistic messy dataset with AI
3. Clean nulls, duplicates, and outliers
4. Analyze the dataset through EDA and summary outputs
5. Evaluate the final result with AI scoring and feedback

**Architecture**

```mermaid
flowchart LR
    A["User Scenario"] --> B["GPT-4 Dataset Generator"]
    B --> C["Messy Synthetic Dataset"]
    C --> D["Cleaning Pipeline"]
    D --> E["EDA + Charts + Statistics"]
    E --> F["Evaluation Prompt"]
    F --> G["AI Score + Written Feedback"]
```

**Portfolio Value**

- Bridges AI generation and classical data science workflow thinking
- Shows product design around learning, evaluation, and feedback loops
- Gives a very clear story for data science and AI product internships

## Suggested Next Additions

- Add screenshots or short GIF previews for both projects
- Add links to live demos or repositories once public
- Add an "Impact / Learnings" subsection under each project
- Add a short "Why this project matters" line for recruiter-speed scanning

## Reusable Assets

- Main profile banner: [../assets/profile-banner.svg](../assets/profile-banner.svg)
- This portfolio README is meant to support the username profile repo, not replace it
