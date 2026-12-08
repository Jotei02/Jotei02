# Himanshu Dhakad

Data Scientist at Dozee, working on contactless remote patient monitoring. B.Tech from IIT Bombay (2025).

I build ML for biomedical signals (BCG, ECG, PPG): self-supervised representation learning, clinical early-warning models, and the production services that run them. Outside work, I build local LLM and RAG systems and focus on careful evaluation.

## Featured projects

- **[ML Research Assistant](https://github.com/Jotei02/ml-research-assistant)**: a fully local agentic RAG system over arXiv papers, built with LangChain, Ollama and ChromaDB. It has a gold-set evaluation suite: Hit@5 went from 0.49 to 0.71, and 79.6% of answers are judged correct.
- **[Real-Time Human Activity Recognition](https://github.com/Jotei02/human-activity-recognition)**: a Dockerized streaming inference service built with FastAPI and ONNX Runtime. It was load-tested to 800 simulated users at 20.6 ms p99 latency, and ONNX gave a 4.7–19× speedup.

## At work

- **Early Warning Score:** a patient-deterioration model from under-mattress BCG, built with transformer embeddings and an LSTM. It runs as a live service that scores patients every hour.
- **Self-supervised BCG learning:** wav2vec2-style pretraining on 11.5M signal windows, plus an evaluation framework the team uses to select models.
- **Cuffless blood pressure research:** signal-timing features and CNN-LSTM models on synchronized ECG, BCG and PPG data.

## Tech

- **Languages:** Python, C++, SQL, Bash
- **ML:** PyTorch, scikit-learn, XGBoost, Hugging Face, time-series modeling, self-supervised learning
- **LLMs:** LangChain, LangGraph, Ollama, RAG, ChromaDB, pgvector, Whisper
- **Serving:** FastAPI, ONNX Runtime, Docker, SQLite, PostgreSQL, MLflow

## Contact

[LinkedIn](https://www.linkedin.com/in/himanshu-dhakad-760636244) · [himanshu.dhakad0210@gmail.com](mailto:himanshu.dhakad0210@gmail.com)
