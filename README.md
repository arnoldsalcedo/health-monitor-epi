# Health Monitor Epi 🩺

**Public Health Intelligence Monitor**

An AI-powered real-time intelligence dashboard designed for epidemiological tracking, outbreak detection, and public health alerts. This project is a specialized evolution of the [World Monitor](https://github.com/arnoldsalcedo/worldmonitor_epi) project, focused on infectious diseases, travel health risks, and global health emergency monitoring.

## 🎯 Objective

To provide healthcare professionals, travelers, and governmental organizations with actionable intelligence by monitoring:
- **Epidemiological outbreaks** (e.g., Measles, Yellow Fever, Malaria).
- **Emerging infectious diseases**.
- **Public health alerts** from official sources (WHO, CDC, ECDC, etc.).
- **News and social signals** regarding health-related disruptions.

## 🏗️ Architecture

The system is built on a high-performance, scalable stack:
- **Frontend**: TypeScript SPA (React/Vite) with dual-engine map rendering (DeckGL & Globe.gl).
- **Backend**: Edge Functions (Vercel) and Python-based workers for ML/Analysis.
- **Data Pipeline**: Real-time ingestion via seeders, processed by ML workers (embeddings, clustering), and cached in Redis (Upstash).
- **Intelligence Layer**: Uses LLMs for semantic analysis, news summarization, and automated outbreak classification.

## 🛠️ Tech Stack

- **Languages**: TypeScript, Python.
- **Mapping**: Deck.gl, Globe.gl, MapLibre.
- **Infrastructure**: Vercel (Edge), Railway (Relay/Workers), Upstash (Redis/Vector).
- **ML/NLP**: SpaCy (Local NER), Transformers (Embeddings/Summarization).
- **Desktop**: Tauri (macOS, Windows, Linux).

## 🚀 Getting Started

[See the original World Monitor documentation for general setup instructions.](https://github.com/arnoldsalcedo/worldmonitor_epi/blob/main/README.md)

*Note: This repository is a specialized fork and has different data ingestion requirements.*
