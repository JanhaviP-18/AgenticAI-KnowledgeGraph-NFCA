# Agentic AI-Driven Knowledge Management for Archives 🧠

This project implements an **Agentic AI pipeline** that autonomously handles data extraction, entity recognition, and knowledge graph construction for the National Fairground and Circus Archive (NFCA).  
It integrates multi-agent frameworks such as **Microsoft AutoGen** and **LangChain** to coordinate AI agents for preprocessing, NLP enrichment, and semantic linking.

## 🧩 Agentic AI Framework

The project uses an agentic architecture where multiple AI agents collaborate:
- **Data Agent:** handles data ingestion, cleaning, and schema mapping.
- **NLP Agent:** extracts entities (people, places, events) using spaCy & DistilBERT.
- **Graph Agent:** builds and updates the Neo4j Knowledge Graph.
- **Evaluation Agent:** verifies enrichment accuracy through cross-agent consensus.

Implemented using:
- Microsoft AutoGen
- LangChain
- OpenAI API (for LLM-based enrichment)
